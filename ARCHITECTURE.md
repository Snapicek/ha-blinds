# Architecture

Technical reference for contributors and integrators.

## Layer overview

```
config_flow.py     — Setup UI, options UI, input validation
coordinator.py     — Runtime controller per config entry
logic.py           — Pure decision engine (no HA dependency)
sensor.py          — Read-only status sensors
switch.py          — Feature toggle switches
button.py          — Manual action buttons
```

Data flows in one direction: `coordinator` reads HA state, calls `logic`, then writes back to HA.

## coordinator.py

One `HaBlindsController` instance per config entry. Responsibilities:

- Registers a time interval callback (`tick_minutes`)
- Reads `sun.sun`, cover, lux sensor, optional temperature sensor
- Computes `sunrise_time` and `sunset_time` with offsets (see below)
- Tracks runtime state: `paused_until`, `privacy_entered_at`, `high_lux_since`
- Calls `logic.DecisionEngine.evaluate()`
- Applies `max_step_per_tick` to cap movement per tick
- Sends `cover.set_cover_position` with a unique `Context` per command
- Detects manual cover movements via `async_track_state_change_event`

### Sunrise/sunset time computation

`sun.sun` always exposes the **next** upcoming event. After actual sunset, `next_setting` flips to tomorrow's value; after actual sunrise, `next_rising` flips to tomorrow's.

`_get_sunset_time()` detects post-sunset state by checking `next_setting > next_rising` (if tomorrow's sunset is after tomorrow's sunrise, we are in nighttime). When post-sunset, it subtracts one day to recover today's actual sunset before applying the offset.

`_get_sunrise_time()` uses the same pattern: `next_setting < next_rising` means daytime. During daytime, if a sleep-in offset is configured and the window hasn't expired yet, it returns `today_sunrise + offset` so the engine keeps the pre-sunrise gate active.

### Manual override detection

The cover state change listener fires on every position change. A change is considered manual if:

1. The event context does not match any context stored in `_last_command_context_ids` (set each tick before issuing commands), **and**
2. The new position is not within ±2% of `last_target` — fallback for devices (e.g. Sonoff/Zigbee) that do not propagate HA service call context through device state updates

When a manual move is detected, `async_pause()` is called and the pause timer is reset regardless of whether a pause was already active.

### Step movement

```python
step = max_step_per_tick
if target > current:
    commanded = min(target, current + step)
else:
    commanded = max(target, current - step)
```

With `max_step_per_tick = 20` and `tick_minutes = 5`, moving from 0% to 75% takes 4 ticks (20 minutes).

`movement_threshold` suppresses small moves, except when finishing a full close: if
the target is fully closed (`min_position`), any remaining gap of 2% or more is still
moved. Otherwise the last step could leave the blinds slightly open all night.

### Reversal backlash

Tilt blinds on a time-based cover (e.g. ESPHome `time_based`) lose travel when the
motor changes direction: the first part of the run only tilts the slats, but the
cover still counts it as movement. `reversal_backlash_percent` (default 0 = off)
compensates:

- `_RuntimeState.last_direction` remembers the last move (+1 up, -1 down) and
  `backlash_offset` holds `real - reported` position.
- `_real_position()` turns the reported position into the real one before it is
  passed to `logic.py`. Reported 0 or 100 is an endstop and clears the offset.
- `_command_position()` turns the real step target into the command: on a
  reversal it adds the backlash in the move direction, and it subtracts the
  current offset. The command never goes below `min_position` (unless the target
  does); when that clamp leaves the blind short, the offset keeps tracking it and
  no command is sent while the floor is already reached.
- A detected manual move clears the offset and sets the direction from the move.
- State is runtime-only; a restart starts from offset 0, direction unknown.

Example, backlash 10, last move up, real = reported = 60, target 40: command 30,
real 40, offset 10. Next target 20: command 10.

## logic.py

`DecisionEngine.evaluate()` is a pure function: same inputs always produce the same output. No HA imports, fully unit-testable.

### Decision priority (highest → lowest)

```
1. paused
2. too_early              — now < earliest_open_hour:earliest_open_minute
3. dusk_closing           — sunset - dusk_window <= now < sunset AND lux < dusk_lux_threshold
4. sunset_closing         — now >= actual_sunset + sunset_offset (fallback ceiling, ignores lux)
5. pre_sunrise_closing    — now < actual_sunrise + sunrise_offset AND hour < 12
6. privacy_hour           — sunset-relative window, two phases (see below)
7. night_close            — elevation < 0
                            UNLESS in sunset offset window (elevation < 0 but not yet sunset_time)
8. [sun_at_window = True]
   direct_sun_high_lux    — lux >= close_threshold, debounced; stays active through dips
                            until lux_release_minutes has passed
9. [sun_at_window = True AND lux < lux_low_threshold]
   sun_blocked_by_obstacle — open to seasonal daytime_open_position (sun behind building/clouds)
10. [sun_at_window = True AND lux >= lux_low_threshold (or lux unavailable)]
   a. peak_heat_hours     — summer + heat hours + enable_heat_protection
   b. sun_elevation_tracking — elevation-based slat position, capped at daytime_open_position
   c. high_lux_released   — tracking off, high lux protection on, lux < close_threshold and
                            high_lux_since cleared: open to seasonal daytime_open_position
   d. sun_tracking_disabled  — tracking off, hold position
11. [sun_at_window = False]
   daytime_open           — open to daytime_open_position_summer or _winter, by season
```

Rules 3–6 form the **night/offset window**. `dusk_closing` closes early when it's actually
getting dark (lux-driven) — useful for windows shaded early by a neighboring building, where
direct sun disappears well before the astronomical sunset. `sunset_closing` remains a fallback
ceiling: if the lux sensor is missing or stays bright past sunset, it closes anyway. The guards
on rules 4 and 6 ensure `pre_sunrise_closing` and `night_close` do not fire prematurely during
the sunset offset window (between actual sunset and `sunset + offset`).

`privacy_hour` has two phases, both keyed off `sunset_time` (not a fixed clock hour):

- `sunset_time - privacy_lead_minutes <= now < sunset_time` → flip to `privacy_position` (default 100%): light passes through, but nobody can see in.
- `now >= sunset_time` → close fully to `night_close_position` (default 0%), same as every other closing rule.

`privacy_duration_minutes` is hysteresis only — it keeps the rule engaged if `sunset_time` briefly becomes unavailable (e.g. a `sun.sun` glitch), not a fixed "expire after N hours" timer. Because `sunset_time` self-corrects across midnight (see below), the rule naturally stays engaged all night without it.

### Sun-at-window geometry

```
left  = (window_azimuth - window_view_left)  % 360
right = (window_azimuth + window_view_right) % 360
```

For a window at azimuth 240° with ±60° view: left = 180°, right = 300°. The sun is at the window when azimuth is within this arc **and** elevation > 0°.

### Elevation → position mapping

Applied only when sun is at the window:

| Elevation | Target position |
|---|---|
| < 10° | min_position — very low sun, direct glare |
| 10–25° | min(50%, daytime_open_position) — low angle, partial block |
| ≥ 25° | daytime_open_position (60% summer / 70% winter) — overhead, open, never exceeds the daytime ceiling |

### Winter vs summer

Winter months: November, December, January, February, March (`now.month in (11, 12, 1, 2, 3)`).

Heat protection uses separate thresholds for winter/summer. `privacy_hour` is sunset-relative and season-agnostic — no separate winter/summer setting is needed since `sunset_time` already accounts for the season.

### High lux debounce

`high_lux_since` is set by the coordinator the first time lux exceeds `lux_close_*`. The engine only closes when `now - high_lux_since >= debounce_minutes`. This prevents rapid oscillation on transient lux spikes.

When lux drops below `lux_close_*`, it is not cleared immediately — a noisy illuminance sensor (direct sun flickering through railings/branches/leaves) can dip for a single tick while still genuinely glaring through the window. The coordinator tracks `low_lux_since` the same way and only clears `high_lux_since` once lux has stayed below threshold continuously for `lux_release_minutes`. A brief single-tick dip is absorbed; a sustained drop still releases the close normally: elevation tracking resumes, or with tracking disabled the blinds reopen to the daytime position (`high_lux_released`). The high-lux rule is checked before the low-lux gate, so even a dip below `lux_low_threshold` does not reopen the blinds during the release time.

## State tracking

`_RuntimeState` in coordinator:

| Field | Purpose |
|---|---|
| `paused_until` | Datetime until automation is paused; persisted to `.storage` across restarts |
| `privacy_entered_at` | When privacy hour was first triggered (used for duration window) |
| `high_lux_since` | When lux first exceeded close threshold (debounce timer) |
| `low_lux_since` | When lux first dropped back below close threshold (release-grace timer for `high_lux_since`) |
| `last_reason` | Most recent decision reason string |
| `last_target` | Most recent commanded position |
| `sun_at_window` | Boolean exposed to sensors |
| `error_count` | Consecutive evaluation failures |

`paused_until` is the only field persisted to HA storage (via `Store`). All others reset on reload.

## Testing

Unit tests live in `tests/test_logic.py` and cover `logic.py` only — no HA mocks needed.

Run:

```bash
python3 -m pytest tests/ -v
# or
python3 tools/run_logic_tests.py
```

Tests pass `DecisionInputs` directly to `DecisionEngine.evaluate()` and assert on `reason` and `target_position`. When adding a new rule:

1. Add the rule to `evaluate()` in the correct priority position
2. Add a test that verifies the rule fires when expected
3. Add a test that verifies it does **not** fire when a higher-priority rule applies

## Adding a new rule

1. Add any new config fields to `DecisionConfig` in `logic.py` and `DEFAULTS` in `const.py`
2. Add the field to `_decision_config()` in `coordinator.py`
3. If the rule needs time-tracking state (like `high_lux_since`), add a field to `_RuntimeState` and update it in `_async_evaluate()`
4. Insert the rule at the correct priority position in `evaluate()`
5. Add it to the options UI in `config_flow.py` if user-configurable
6. Add a switch entity in `switch.py` if it needs a toggle
7. Write unit tests

## Config entry layout

| Storage | Keys |
|---|---|
| `entry.data` | `cover_entity`, `cover_entities`, `lux_sensor`, `temp_sensor`, `window_azimuth`, `window_view_left`, `window_view_right` |
| `entry.options` | All behavioral options (thresholds, timing, feature toggles) |

`entry.data` holds stable identifiers (entities, window geometry). `entry.options` holds everything the user tunes after setup. This separation allows the options flow to reconfigure behavior without touching entity linkage.
