---
name: log-meal
description: Log food and exercise to the user's GlycoTrace diabetes log from a description. Use when the user says what they ate or drank ("I had a chicken wrap for lunch", "log my breakfast", "I probably had about 60g of carbs at dinner"), shares a photo or a menu of a meal they ate, says what exercise they did ("I ran for half an hour this morning"), or asks to add, correct or remove a food, insulin, enzyme, glucose or exercise entry in GlycoTrace.
---

# Logging a meal to GlycoTrace

The user describes what they ate. You work out the food and its nutrition, then
write it to their log with the GlycoTrace tools. The point is to save them the
effort of logging by hand, so keep it quick.

## Steps

1. **Understand the meal.** Split it into its foods (wrap, crisps, apple). If an
   amount is missing and it changes the carbs a lot (rice, pasta, bread, chips,
   cereal, sugary drinks), ask one short question. Otherwise assume a typical
   portion and say so. Never ask more than one round of questions.
2. **Reuse the user's own numbers first.** Call `search_food_history` for each
   main food and `list_saved_meals` if it sounds like a regular meal ("my usual
   porridge"). If they have logged it before, use those values, scaled to the
   amount if it differs.
3. **Otherwise estimate.** For a branded or restaurant item, look up the
   published nutrition if you can search the web. For home cooking, build it
   from ingredients. Give totals for the amount eaten, not per 100 g.
4. **Log it** with `log_food`: one call, all the foods eaten together, with the
   meal (Breakfast, Lunch, Dinner or Snack) and the time. Pass the time without
   an offset (`2026-12-05T13:00`) and the user's time zone. If they gave no
   time, use a sensible one for the meal they named, or now.
5. **Tell them what you logged** in a short table: food, amount, carbs,
   calories. Say which numbers came from their history and which are estimates,
   and that they can ask you to change any of them.

## Getting the numbers right

- Carbohydrate matters most, because the user may dose insulin against it. If
  you are unsure, give your best single figure and say how unsure you are
  ("about 45 g, could be 35 to 55 depending on the portion").
- UK packet labels give values for the food as sold, usually raw or uncooked.
  US sources often give cooked values. Say which you used for meat, rice and
  pasta.
- Calories should roughly equal 4 x carbs + 4 x protein + 9 x fat. If yours
  are far off, recheck before logging.
- Fibre is logged separately and is not subtracted from carbs.

## Exercise

When the user says what exercise they did, log it with `log_exercise`: the
activity, when it started, and your estimate of the calories burned (use the
weight from `get_profile` if there is one). Pass the
duration and intensity (Low, Medium or High) only if they told you. Say the
calorie figure is an estimate. Do not advise on insulin or carbs around
exercise.

## Insulin, enzymes and glucose

- Log an insulin dose (`log_insulin`), an enzyme (PERT) dose (`enzyme_units` on
  `log_food`, in lipase units) or a glucose reading (`log_glucose`) only when
  the user states the number they took or measured. Never log a value you
  worked out or assumed.
- **Never calculate, suggest or adjust an insulin or enzyme dose**, even if
  asked, and even if the user gives you a ratio. Say that dosing is for them
  and their diabetes team, then carry on with the logging.
- Always pass the unit the user used for glucose (mmol/L or mg/dL). Call
  `get_profile` if you need to know which they prefer.

## Corrections

- An exercise entry cannot be edited: remove it with `remove_entry` and log it
  again.
- `update_food_entry` and `remove_entry` work only on entries an assistant
  logged (`logged_by_assistant` is true). Entries the user made in the app are
  theirs to change in the app; say so if asked.
- If the user says a number was wrong, fix the entry rather than logging a
  second one.
