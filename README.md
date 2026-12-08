# GlycoTrace for Claude

Tell Claude what you ate and it logs it to [GlycoTrace](https://glycotrace.co.uk),
the diabetes logbook for people with Type 1, Type 2 and Type 3c diabetes. Tell
it what exercise you did and it logs that too. Ask
how your week went and it reads your glucose, food, insulin, enzyme and
exercise logs back to you.

> "I had a chicken and avocado wrap and a packet of crisps for lunch, about one."
>
> Claude works out the carbs and calories, checks whether you have logged the
> same food before, and adds it to your log.

## What is in the plugin

| Part | What it does |
|---|---|
| GlycoTrace connector | Signs in to your GlycoTrace account and gives Claude the tools below |
| `log-meal` skill | How to turn a description of a meal into a log entry |
| `review-glucose` skill | How to summarise your log and describe patterns |

## What Claude can and cannot do

It can read your glucose readings, food, insulin, enzyme and exercise logs,
saved meals, your weight, and your units and goals.

It can add food you tell it you ate, exercise you tell it you did, insulin and
enzyme doses you tell it you took, and glucose readings you give it. Entries
it adds appear in the Android app and the web app like any other. Behind the
scenes each one is recorded as added by an assistant, which is how Claude
knows which entries it may correct or remove: only those.

It cannot change or delete anything you logged yourself, and it cannot reach
anything else in your account. That limit is enforced by GlycoTrace's
database, not just by the plugin.

It will not calculate or suggest insulin or enzyme doses. Food numbers it logs
are estimates. Nothing it says is medical advice; talk to your diabetes team
about dosing.

## Install

You need a GlycoTrace account ([Android app](https://play.google.com/store/apps/details?id=com.glucosefreaks.glycotrace)
or [web app](https://app.glycotrace.co.uk)).

**Claude (web, desktop):** Settings, then Plugins, then Add marketplace, and
enter `https://github.com/Leonw98/glycotrace-plugin`. Install GlycoTrace, then connect it under
Connectors and sign in.

**Claude Code:**

```
/plugin marketplace add Leonw98/glycotrace-plugin
/plugin install glycotrace@lwdatalabs
```

## Your data

Using this sends the parts of your GlycoTrace log that Claude asks for to
Anthropic, as part of your conversation, at your request. GlycoTrace does not
send anything to Claude unless you connect it, and you can disconnect it at
any time in Claude's settings. See the
[GlycoTrace privacy policy](https://glycotrace.co.uk/privacy_policy).

## Support

leon@lwdatalabs.co.uk

GlycoTrace is a logbook. It is not a medical device.

Made by [LW Data Labs LTD](https://lwdatalabs.co.uk).
