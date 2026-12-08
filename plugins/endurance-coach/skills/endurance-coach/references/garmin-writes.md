# Garmin writes: pointer workouts and side-effect checks

Programming writes (workouts, schedule changes and swaps that implement the plan) need no
go-ahead: the coach makes them and reports what changed (SKILL.md rule 8, athlete decision
2026-10-26). Anything else (deleting recorded activities, nutrition settings, body data)
happens only when the athlete asks in the current conversation. Every write is followed by
a read-back.

## Workout naming

- Prefix `EC W<week> <Day> - `, e.g. `EC W42 Mon - Peloton: 20 min Strength for Runners (Wilpers)`.
- **Front-load the meaning.** Garmin Connect stores long workout and activity names; the
  limit is the **watch's**: the workout copy it receives carries the name cut to 32
  characters (FIT `wkt_name`), and Connect names the recorded activity from that (outdoor
  runs get a location prefix in front, e.g. "<County> - " + 32). So the first 32
  characters must identify the session. Whether Connect or the watch does the cut is
  unresolved; the effect is the same.
- `OPTIONAL` goes right after the day when the session is optional.

## After a watch-recorded session from a scheduled workout

Rename the activity to the full workout name: `set_activity_name(activity_id, <full
name>)`, then read back with `get_activity`. Keep a location prefix if Connect added one.
The rename is service-side only: the original FIT still holds the cut name, so raw-FIT
consumers (Strava, FIT tools) keep seeing the short one. Rename only the watch recording,
never a Peloton-synced copy (those already carry the class title).

## Peloton pointer workouts

A pointer is a Garmin workout of the matching sport (cycling / strength_training /
running) with one timed step of the class length, whose description tells the athlete
which class to take. Starting it on the watch records the session.

Description format (plain text; Garmin doesn't render links, the athlete copies it):

```
[OPTIONAL - ...] PELOTON <class title>, <instructor> (aired <Mon D YYYY>): <URL> | WEIGHTS: <movement weight; ...> | <when / context> | Start this on the watch to record it.
```

URL: `https://members.onepeloton.com/classes/<cycling|strength|running|...>?modal=classDetailsModal&classId=<ride_id>`

Prerequisite: Peloton→Garmin sync must be **off** for that discipline, otherwise the class
arrives twice (Peloton copy + watch recording). Check coach-state `data-defects.md` for the
current sync settings before creating a pointer in a new discipline.

Upload shape (strength example; cycling = sportTypeId 2 "cycling", running = 1 "running"):

```json
{"workoutName": "...", "description": "...",
 "sportType": {"sportTypeId": 5, "sportTypeKey": "strength_training"},
 "estimatedDurationInSecs": 1200,
 "workoutSegments": [{"segmentOrder": 1,
   "sportType": {"sportTypeId": 5, "sportTypeKey": "strength_training"},
   "workoutSteps": [{"type": "ExecutableStepDTO", "stepOrder": 1,
     "stepType": {"stepTypeId": 3, "stepTypeKey": "interval"},
     "endCondition": {"conditionTypeId": 2, "conditionTypeKey": "time"},
     "endConditionValue": 1200}]}]}
```

Structured run workouts: repeat groups use `RepeatGroupDTO` with an `iterations` end
condition (`conditionTypeId` 7); HR targets per the `upload_workout` docstring. Read back
the repeat count after upload.

## Replacing a workout (there is no update call)

1. `get_workout_by_id(old)` — keep the wording you aren't changing.
2. `upload_workout(new)` → `get_workout_by_id(new)`: description intact?
3. `schedule_workout(new, date)` → `get_scheduled_workouts(date, date)`: new entry present.
4. `unschedule_workout(old scheduled_workout_id)` (calendar-entry id, not workout id),
   then `delete_workout(old)`. Deletes take two calls (garmin_mcp 30324f7, live 2026-10-13): the
   first returns `status: needs_confirmation` with a preview. Check the preview is the old
   workout, then call again with `confirm=true`.
5. Read back the whole affected range: exactly one entry per planned session, no
   duplicates.
6. Record new workout_id / scheduled_id and what it replaced: in Claude Code, the week
   file's `garmin.workouts` (`replaces:`); from chat, `record_scheduled(..., replaces=<old
   workout_id>)` (coach-state-mcp v0.1.16), so reads stop showing the old workout, plus
   an `add_note` for the reason. Before v0.1.16, or if the call is refused, the note
   alone (W47: 3 of 7 week-file IDs went stale that way).

## Timestamps on measurement writes

Any time without a zone is UTC. Every timestamped write (`set_blood_pressure`,
`add_weigh_in_with_timestamps`, `add_hydration_data`) sends an offset-aware ISO 8601
instant in the athlete's zone at the time of the measurement, e.g.
`2026-11-02T18:36:00-05:00`: never a bare wall time, never an omitted timestamp (the
server stamps the write time in its own zone, UTC on a container). For
`add_weigh_in_with_timestamps`, derive local and GMT from that one instant. Read back and
check both the local and GMT fields. `set_blood_pressure` takes `timestamp`
(YYYY-MM-DDTHH:MM[:SS] plus offset; live 2026-12-08). A tool with no timestamp argument
(`add_weigh_in` until upstream #533 is deployed) stamps the write time: don't use it for a
past measurement.

## Side effects to check after any Garmin write

- Nutrition-settings writes have created a MANUAL weigh-in equal to the plan's starting
  weight: read body composition for the day afterwards; tell the athlete; delete only
  with their OK.
- New pointer disciplines: check for a Peloton-synced duplicate after the first session.
- Generally: re-read the adjacent data the write could touch, not just the object written.
- The first call after ~1 h idle may fail with an opaque "Error occurred during tool
  execution": read back before retrying a write, so a retry can't create a duplicate.
- Never HTML-escape names (`&` stays `&`).

## Changes in garmin_mcp 30324f7 (live on roac 2026-10-13)

- `delete_activity` permanently deletes a recorded activity and stays enabled on the hosted
  connector (athlete's decision, 2026-10-13). Use it only when the athlete explicitly asks to
  delete that specific activity; show him the first call's preview and call again with
  `confirm=true` only after he has seen it.
- `schedule_week` reports errors per entry: read back every day, not only the failed ones.
  Invalid dates are rejected.
- `upsert_and_log` returns JSON errors with `write_committed`. If it's `"unknown"` (including
  Garmin 5xx), read the day's food log before retrying.
- `update_custom_food` finds the food by its ID and refuses the update if it can't read the
  existing record, unless `serving_unit` and `number_of_units` are both passed. Passing both
  is a full replace that clears every brand/nutrient field left out: never pass them just to
  get past the refusal. Read the food back with `get_custom_foods` and tell the athlete.
