# Nutrition: targets, meal logging, recommendations

The day's calorie target is Garmin's activity-adjusted goal: `get_nutrition_daily_food_log`
→ `dailyNutritionGoals.adjustedCalories` (athlete decision, positions.md). Its base
`calorieGoal` is written by us to match the coach-state phase. Garmin also scales protein
(`adjustedProtein`); ignore that and use the coach-state protein target. The Garmin plan's
`weightChangeType`, `weightChangeRate` and `targetWeightGoal` are stale metadata (the API
can't change them): never compute a deficit from them.
For a date range, `get_nutrition_summary_between_dates` carries the same per-day goals
(`goals`: base and adjusted calories/macros; since 2026-12-08): use its adjusted calories
as each day's target.

Targets (calories, protein, deficit phases) are decisions in coach-state: read
`constraints.yaml` (current deficit phase) and `search_positions("nutrition")` /
`search_positions("protein")`. The Garmin nutrition plan's own macro split is a single
scalar on a fixed ratio; use the coach-state protein target, not Garmin's.

## Fuel and electrolyte arithmetic (long runs, rides)
- Before any carb or sodium per-hour or inventory math, read the label facts from
  coach-state (`get_inventory` labels and per-flavor facts, or positions "Carb source"
  and the note it cites),
  never from a product name or the front of the bag. A front-of-bag figure is often per
  litre at the label's mix, not per serving.
- Write the basis next to every figure: per serving, per scoop, per bottle as mixed, or
  per litre. A label "serving" can be several scoops; count inventory in units as used
  (scoops, bottles as mixed, gels, chew packs), never label servings.
- No label facts on record: say the math can't be done yet and ask for the nutrition
  panel (a photo is fine); don't estimate from the name.

## Logging a meal
1. Identify each item and portion; estimate macros explicitly (show per-item numbers).
2. Before creating anything, look in **both** places: the athlete's custom foods
   (`get_custom_foods`) and the Garmin catalog (`search_foods`, which includes FatSecret
   items he already logs, e.g. sports-nutrition products). Reuse what exists so repeats stay
   consistent; restaurant items are custom foods with `brandName` = restaurant.
   Athletes use nicknames ("PF60") that don't match catalog names ("PF Carb & Electrolyte
   Drink Mix"): if both searches miss, check the last 1–2 weeks of
   `get_nutrition_daily_food_log` for the item already in use, and coach-state notes for a
   recorded label, before concluding it doesn't exist.
3. Log with intentional timestamps: Garmin buckets meals by time window (breakfast, lunch,
   dinner, snacks), so pick a time inside the intended meal's window.
4. Plain characters in names (`&`, not `&amp;`); pass every field explicitly on updates.
5. Read back the day (`get_nutrition_daily_food_log`) and give the running totals vs target.
- Logged rows copy the food's values at log time; `update_custom_food` changes future
  logs only. After correcting a custom food, `delete_food_log` + re-log every entry on the
  dates that should change, then read the day back (rediscovered several times, last
  2026-10-11).

## Recommending where or what to eat
1. **First pull the last ~2 weeks of food logs** (and custom foods): recent restaurants,
   rotation, what was eaten yesterday. Don't recommend last night's restaurant.
2. Ask distance and company if not obvious (solo vs family changes the answer).
3. Fit the remaining macros for the day (show the arithmetic), and the athlete's intent:
   "a treat while staying responsible" is a valid target, not something to talk down.
4. Verify menu facts (portion sizes, protein per dish) before comparing options.

## Energy balance
- Use run calories and Assioma kJ (≈ kcal) for rides; never Peloton-device or
  strength/stretch calories (inflated).
- Exclude partially logged days (low item counts) before averaging intake.
- Weight trend from Index-scale readings only (references/data.md).
