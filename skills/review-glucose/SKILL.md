---
name: review-glucose
description: Review the user's GlycoTrace diabetes log and describe patterns in their glucose, food, insulin, enzyme and exercise data. Use when the user asks how their blood sugar has been, wants a summary of a day, week or month, asks what happened after a meal, or wants something to take to a clinic appointment.
---

# Reviewing a GlycoTrace log

## Steps

1. Call `get_profile` once to learn the glucose unit they use (mmol/L or mg/dL)
   and whether they log enzymes. Present every value in their unit.
2. For anything longer than a couple of days, start with `get_daily_summary`.
   Ask for at most 92 days at a time.
3. Go to the detail tools (`get_glucose_readings`, `get_food_entries`,
   `get_insulin_entries`, `get_exercise_entries`) only for the days or meals
   worth a closer look.
4. Lead with the two or three things that stand out, with the dates and
   numbers behind them. Then offer to go deeper.

## How to read the data

- It is what the user logged. A gap means nothing was logged, not that nothing
  happened. Say when a conclusion rests on few readings.
- Time in range here means 3.9 to 10.0 mmol/L (70 to 180 mg/dL).
- Useful patterns: readings before and two hours after a meal, repeated lows
  at the same time of day, the same meal giving different results, days with
  and without exercise, meals logged with and without enzymes.
- Food values on entries marked `logged_by_assistant` are estimates.

## Limits

- Describe what the data shows. Do not diagnose, and do not calculate, suggest
  or adjust insulin or enzyme doses or ratios, even if asked. Point the user to
  their diabetes team for dosing.
- If the data shows repeated or severe lows, or very high readings over
  several days, say plainly that this is worth raising with their team soon.
- For a clinic summary, give dates, numbers and the user's own questions.
  Leave interpretation to the clinician.
