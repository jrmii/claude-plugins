# Data discipline: recurring traps

The authoritative, dated list is coach-state `data-defects.md` (`get_file`). Check it
before trusting a metric you haven't used recently. Summary of the traps that recur:

## Power: two scales, never compared
- Garmin/Assioma (pedals) and Peloton (bike) read differently, intensity-dependent; each
  has its own FTP (coach-state `athlete.yaml` → `power`). Compare Assioma power only with
  Assioma FTP and zones, Peloton with Peloton. No conversion coefficient.
- Peloton class zone/target figures (`why_scale: peloton_class_targets`) are prescriptions
  on the Peloton scale, not measurements, and never comparable to Garmin zone time.

## Peloton device types (`workouts_list` / workout detail)
- `home_tread` = Tread, `home_bike_v1` = Bike (gen 1), `t21n8m2` = Guide (camera; strength,
  display name "Guide"), `garmin_connect` = synced in from Garmin (not a Peloton record).

## Garmin vs Peloton for the same session
- HR: the same strap broadcasts to both; Garmin is canonical.
- Tread: belt speed and incline exist only in Peloton (the watch estimates pace from
  stride and has no grade signal). Belt distance is closer to truth than the stride model;
  the watch copy is calibrated to it.
- Running power: Garmin running power and Peloton Tread output are different scales
  (as with bike power): never compare or combine them.
- Peloton HR zones are its own %max model: never use them; use Garmin zones.
- `workouts_performance` splits are pace-normalised (don't sum them); sample times are
  `seconds_since_pedaling_start`.

## Calories
- Inflated (never use for energy balance or "eating back"): calories **recorded by a
  Peloton device** (Peloton's own figure for a Bike or Tread session, ~1.8–2×) and Garmin
  **strength/stretch** calories (~1.5–2×).
- Credible: **run calories recorded by the watch**, including runs done on the Tread (the
  watch's figure, not Peloton's). It's the recording device that matters, not where the
  run happened.

## Weight and body composition
- Source of truth: Garmin Index scale via Garmin Connect. Never Apple Health.
- Exclude MANUAL weigh-ins equal to the nutrition plan's starting weight, or identical to an
  Index reading within 3 days (artifacts). Body fat/muscle only from INDEX_SCALE rows.
- Post-run Index readings are unusable for body composition.

## Activities
- Activity lists: unfiltered and paginated. Sub-type filters (e.g. `indoor_cycling`) error
  or miss data; a filtered query is not a census.
- Duplicates (watch + synced copy) can exist; device_manufacturer (from `get_activity`)
  tells them apart: keep the GARMIN copy.
- Peloton stretch classes arrive as `strength_training` (since Aug 2026; `mobility`
  before): don't count ≤15-min "Stretch" entries as strength sessions.
- The watch truncates activity names created from workouts at 32 characters (Connect
  itself takes long names; rename afterwards, references/garmin-writes.md).
- Activity temperature: if coach-state records an external temperature sensor (e.g. a
  Garmin Tempe, data-defects.md), activity temps come from it, not the wrist sensor; read
  where it was mounted before calling them ambient. The weather card in `get_activity` and
  `get_activity_weather` is a nearby station (often an airport), not the athlete's sensor
  or route: quote it as "station <id>", and treat saturated readings (100% RH, dew point
  equal to air temperature) as station conditions that may overstate the run's.
- Treadmill runs: "Save & Calibrate" on the watch corrects the total distance only; lap
  distances and paces stay the uncalibrated accelerometer estimate. Use Peloton belt data
  for pace within a Tread run.
- Late uploads happen: a day isn't complete until the device's last upload is after it.

## Readiness inputs
- Wake readiness = the `AFTER_WAKEUP_RESET` entry of `get_training_readiness`.
- HRV: single nights are noisy; use status + weekly average (`get_hrv_trend`). The number in
  a feedback code (`HRV_BALANCED_8`) is a message code, not a count of nights: count the
  streak from the daily statuses.
- A low sleep score with a known logistics cause (late pickup, travel) is not a recovery
  signal: check notes.

## Time on feet (walking outside recorded activities)
Garmin activities miss walking days: a theme-park day after a long run is real load and
explains a low readiness (2026-11-07: ~11.4 mi on foot outside the 18; readiness 28 and
40.6 h recovery the next morning; the athlete had to point it out).
- When: at session start the day after a long run, a race or any big day, and when
  readiness or recovery time looks out of line with the recorded training.
- How: `get_daily_steps` for the previous 1-2 days (total steps and distance) minus the
  steps and distance of that day's recorded activities (`get_activities_by_date`). Show
  the subtraction; call the result an estimate (the day total is step-based).
- Read: more than ~15k steps outside recorded activities is a big on-feet day. Treat it as
  load when reading readiness and setting the next 1-3 days (rule 8), and name it as the
  likely cause of a low readiness rather than the training alone.

## FIT-only data (`get_activity_fit_messages`)
The curated endpoints (`get_activity`, splits, HR zones) don't carry everything the devices
record. Before saying a signal is "not available", check the FIT file.

Since garmin_mcp 8358db9 (live on roac 2026-12-08) the undocumented Garmin fields come back
under alias names. `field_aliases` in each response gives every renamed field's raw name
(`unknown_N`), confidence (`fit_sdk`, `confirmed`, `likely`, `candidate`), evidence and the
firmware it was checked on. **`unconfirmed_firmware: true`** means the file came from
firmware the mapping wasn't checked on. Garmin can move a field, so before relying on that
alias, check it against something independent (e.g. `body_battery` first/last against the
activity's Body Battery impact, `strap_heart_rate` against `heart_rate`). A 2026-12-08
recheck found all device-confirmed aliases hold on two later firmware builds (upstream
PR #537 adds them; until it deploys, the flag on those builds is expected). Candidates keep
their `unknown_N` name and carry `candidate_name`. `fields=` takes alias or raw names.

- `record` messages, 1 Hz. `heart_rate` is the merged HR: the strap, falling back to wrist
  when the strap drops. Mapped 2026-10-30 to 11-01 on the athlete's watch and strap
  (models and firmware are in coach-state data-defects). "Confirmed" = equal to Connect's
  per-second activity-details series or settled by controlled recordings (strap only,
  both, wrist only).

  | Field (`record`) | Raw | Meaning | Confidence |
  |---|---|---|---|
  | `strap_heart_rate` | 144 | strap-only HR: equals `heart_rate` while the strap is on, stops when it drops, absent with no strap | confirmed |
  | `wrist_heart_rate` | 136 | wrist optical HR: equals `heart_rate` with no strap, absent with wrist HR off | confirmed |
  | `enhanced_respiration_rate` | 108 | breathing rate, br/min (already scaled); strap only | FIT SDK |
  | `body_battery` | 143 | Body Battery (use the session's begin/end for the activity impact: the last record can be 1 above the session end) | confirmed |
  | `potential_stamina` | 137 | potential stamina % | confirmed |
  | `available_stamina` | 138 | available stamina % (drops below potential on hard efforts) | confirmed |
  | `performance_condition` | 90 | performance condition | confirmed |
  | `grade_adjusted_speed` | 140 | grade-adjusted speed | confirmed |
  | `step_speed_loss` | 146 | step speed loss | confirmed |
  | `step_speed_loss_percent` | 147 | step speed loss % | confirmed |

  Units: take them from the response's `units` block, not from older notes. Values
  written down before 2026-12-08 used the raw scaling (e.g. breathing rate × 100,
  grade-adjusted speed raw/1000 m/s) and may not compare directly.
- `session`: `begin_body_battery` / `end_body_battery` (215/216),
  `begin_potential_stamina` / `end_potential_stamina` (205/206), `min_available_stamina`
  (207), all confirmed; from the FIT SDK: `training_load_peak` (168),
  `enhanced_avg_respiration_rate` / `enhanced_max_respiration_rate` (169/170), avg
  grade-adjusted speed, workout feel / RPE, metabolic calories.
- `unknown_140` (Firstbeat metrics, one per activity; the message keeps its raw name):
  `training_load` (37, equals Connect's activity training load), `aerobic_training_effect`
  (4), `anaerobic_training_effect` (20), `final_performance_condition` (17), all
  confirmed. `aerobic_training_load` (3) and `anaerobic_training_load` (38) are likely: 3
  equals 37 unless the run has anaerobic load, so never read it as total load. `unknown_7`
  is a VO2max candidate only (~0.3 below Connect's precise value): quote Connect's.
- `device_info`: `battery_level` (32, FIT SDK).
- Still unknown: `record` 100/101 (a second lat/long ~2 m off), 107, 134, 135, 145;
  message types 22, 79, 113, 141, 147, 233, 288, 325-329, 394, 432, 499, 517, 534.

A step in breathing rate at a steady stage is a ventilatory-threshold marker. Flat
breathing rate while HR climbs at a steady pace points to heat drift, not rising
intensity.

- **Sensor check: `output_format="device_summary"`** (post-session, any run with a strap or
  external sensor). It gives one row per serial, source (BLE / ANT+) and sensor type, with
  product, firmware, `connects` / `reconnects`, `present_at_end`, battery first/last, and
  `first_seen` / `last_seen` as `*_gmt` (UTC) and `*_local` (at `watch_utc_offset`). Its
  `heart_rate` block is the strap test. Coverage: `strap_heart_rate_samples` /
  `heart_rate_samples` (and `strap_first_elapsed_s` / `strap_last_elapsed_s`) says how much
  of the run the strap recorded; 0 means wrist HR only. `strap_matches_heart_rate` says how
  often the recorded HR equals the strap value: near 100% means the recorded HR is the
  strap's. **Mismatches with the strap still reporting are wrist fallback**: the watch
  switches the recorded HR to the wrist sensor for a stretch (checked 2026-12-08 over 29
  activities: every heart_rate ≠ strap sample equalled wrist_heart_rate, 1 exception in
  ~85,700). Usually short and early (first 0–6 min, wrist 12–29 bpm above strap), but it
  can run 20+ min mid-run with the wrist 40 bpm off. The recorded HR, which Connect's
  charts are built from, follows the wrist for that stretch; the file can't say which
  sensor was right.
  So before reading HR from a run (drift, cap compliance, zone time), pull
  `heart_rate` / `strap_heart_rate` / `wrist_heart_rate` columnar, find the stretches
  where heart_rate ≠ strap, and name them; don't quote HR for that stretch as measured
  effort. A clean run has
  0 reconnects per sensor. Rows aren't merged: one strap can show under two serials or on
  both radios (the `notes` say so), and its second serial isn't stable between runs, so
  don't identify the strap by serial. A temperature sensor (e.g. Tempe, ANT+ env_sensor)
  shows here too: its `first_seen_local` tells you when it joined, so you know when
  activity temperatures start coming from it.
- Timestamps: an unlabeled FIT timestamp is UTC; `local_timestamp` is watch-local.
- Size and format: verbose records cost several KB each. For a record stream pass
  `fields=[...]` with `output_format="columnar"` (one array per field; a whole run fits in
  one page) and `every_n` to downsample (every_n=60 on a 1 Hz run = one sample a minute).
  `compact` = {name: value}. A response stays under ~1,000,000 characters; a page that
  would pass that ends early with `pagination.truncated_by_size` and `next_offset`:
  follow it before treating the stream as complete.
- Running dynamics in `record` (ground contact time, ground contact balance % left,
  vertical ratio) need a strap or pod. Compare left/right balance only within one surface
  (treadmill vs outdoor differ).

## Broken or tricky tool fields
- `get_vo2max_trend` (since 2026-12-08) takes `sport=auto|running|cycling|both`, max 90
  days. `auto` returns running whenever the range has any running value, cycling
  otherwise: read the response's `sport` before quoting. Days without a recompute carry
  the last value forward (`carried_forward: true`), so `latest_vo2_max` can be weeks old:
  date it from the last entry without that flag. Before 2026-12-08 the tool could return
  the cycling series unlabeled; don't trust older quotes without a sport.
- Garmin's auto-detected lactate threshold from a treadmill run uses the watch's speed
  estimate, not belt speed: check the pace against the belt before adopting it.
- `get_lactate_threshold` speed: fixed on roac; values read before the fix were 1/raw and
  are not comparable. Check a new reading against the Connect app before updating
  `athlete.yaml`.
- `get_stats_range`: 28-day cap; today is partial; `bmr_calories` is RMR.
- Peloton `workouts_list`: interleaves Garmin-synced runs (`device_type garmin_connect`);
  `device_time_created_at` is local wall time; splits are pace-normalised.
- Completed scheduled workouts disappear from `get_scheduled_workouts`.
- **HealthEx: an empty or thin result isn't an absence.** Its records can be stale or
  partly synced, and the authorization can expire (2026-10-26: expired auth, partial
  sync). Before saying there's no lab, visit or medication, call `check_records_status`
  and name its result; if it reports expired authorization or a sync in progress, say the
  records can't be checked yet (the athlete re-authorizes) rather than reporting nothing
  found.

### garmin_mcp 30324f7 (live on roac 2026-10-13)
Don't compare values read before 2026-10-13 with values read after.
- `get_morning_training_readiness` returns the full readiness record (score, level, HRV,
  sleep, recovery); recovery time that has reached zero reads 0 h.
- `get_weekly_intensity_minutes` `total_minutes` = moderate + 2 × vigorous (Garmin's goal
  count), higher than before for the same week; raw moderate/vigorous still reported.
- `get_lactate_threshold` with a date range includes HR history; passing only one of
  start/end date is an error.
- Training status / load trend / load balance name the source device.
- Laps with impossible distance (e.g. 42,949,672 m, a wrapped 32-bit counter on treadmill
  laps) come back with no distance and `distance_invalid: true` in `get_activity_splits` and
  `get_activity_fit_data`: leave them out of distance and pace calculations.

### garmin_mcp 8358db9 (live on roac 2026-12-08)
- FIT aliases, `device_summary`, columnar/`every_n` (FIT-only data above); `sport` on
  `get_vo2max_trend` (above).
- `get_nutrition_summary_between_dates` returns a per-day `goals` object with base and
  adjusted calories/macros. The day's target is the adjusted figure
  (references/nutrition.md), so a range read no longer needs one food-log call per day.
- `set_blood_pressure` takes `timestamp` (references/garmin-writes.md, always with offset).
- New tools: `create_swim_workout`, `push_workout_to_device`, `reschedule_workout`,
  `validate_workout_structure`. Read each tool's description before first use.
  `validate_workout_structure` currently raises a false `SEGMENT_POOL_LENGTH` warning on
  every workout (upstream fix pending): ignore that one warning.

## Units and time
- Everything shown to the athlete is in their unit (`athlete.yaml` →
  `preferences.distance_unit`), including Garmin/Peloton data (convert metres/km; show the
  conversion once). Races keep conventional names (5K, Half), never "a 3.1 mi race".
- `date:` = athlete-local civil date; instants = ISO 8601 with the local offset; compare
  instants as instants.

## Evidence hygiene
- Every number gets an as-of date and its source (tool + date range).
- Don't infer a trend from two endpoints: pull the interval.
- **Ask about excursions; don't smooth them.** A spike, dip or outlier in a series is
  never folded into a min–max range or an average without comment. Check coach-state
  (notes, constraints: travel, illness, events) and past conversations for its cause and
  cite it; if none is found, name the excursion with its date and size and ask (rule 9).
- Separate heat from fitness before attributing an HR or pace change (outdoor heat inflates
  HR markedly in the warm months; see positions).
