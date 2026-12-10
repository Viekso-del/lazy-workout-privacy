---
layout: default
title: How Parity decides
---

# How Parity decides

Last updated: 4 December 2026

Parity has no AI in it. Your workout comes from a short list of fixed rules, written below. Give it the same history and it gives you the same workout. There is no randomness, no model and no server involved. This page is the whole list.

## Your first session
The first session is a test: three all-out sets, one each of push-up, pull-up and squat, about 6 minutes. Your starting target for each is about 65 percent of what you managed, so that three sets are possible.

If you cannot do a pull-up, the test asks for a dead hang. 15 seconds or more starts you on negative pull-ups. Less starts you on the hang itself.

The other exercises start from those three numbers. For the first three times each one shows up, the app is still learning it, and the target follows 65 percent of your best max set.

## What a workout is
About 30 minutes, six exercises, three sets each:
1. Push
2. Pull
3. Legs: squat or lunge, whichever you did longest ago
4. A second push or pull, alternating between sessions
5. Glutes
6. Core: whichever of sit-up, leg raise, plank, superman or burpee you did longest ago

Inside each family the app picks the version you did longest ago. Versions on the same level change which muscles work harder, not how hard the exercise is. Push and pull stay within one exercise of each other over any four workouts, and every family shows up at least once in any six.

Short is the first three exercises, two sets each, about 10 minutes, with the same targets.

## The sets
Sets one and two are the target. The last set is a max set: do at least the target. The number on screen starts at the target, so the lazy path is one tap on Done. Plus and minus change what you log.

## How targets move

| What happened | What happens next time |
|---|---|
| You hit the target on every set | Up by one rep, or 5 seconds for a hold |
| Your max set beat the target by 3 or more | Up by two |
| You missed a set | The target holds |
| You missed three times in a row | Down by two |
| You marked a workout hard twice in a row | Down about 10 percent, once |
| You hit the top target for an exercise twice | You move to the next harder version |
| There is no harder version left | A fourth set, then a fifth. Reps stay. |
| You were away 14 days or more | Targets at 80 percent for the next session, and a re-test is offered |

A set counts as hit when it reaches the number that was shown.

## When the next workout is due
The app decides, not a calendar. After a normal workout the next one is due in 2 days. After one you marked hard, or one with two or more exercises with a missed set, in 3 days. After a Short workout, the next day. It is never more than 3 days, and the plan never has more than 4 workouts in a rolling 7 days. If you train before it is due, the gap after that is at least 3 days. A day you rest on plan counts as done.

## How long it says it will take
Today shows an estimate. It starts from a formula (a few seconds a rep, the planned rest) and then learns how you actually train. If the estimate runs past about 33 minutes, the planner drops a third set, core first, until it fits.

The clock starts at your first set, not when you open the app. It stops at your last Done, not at the slide. A pause of 10 minutes or more is subtracted.

## When it reminds you
Reminders follow the due date, at the time you chose. Never on a day you already trained, a day you tapped Rest today, or while a workout is in progress. At most two a day, and they stop after three ignored days until you open the app.

Within those rules, reminders learn on your phone. For each one the app notes the line it sent, the time, and whether a workout followed that day. It mostly sends the lines that worked best for you, and about one time in five tries another, so it keeps up when your habits change. Older results count less. With Smart timing on, it also tries the reminder up to an hour earlier or later, and half an hour before the time you usually start, and keeps the times that lead to a workout. This is simple counting, kept in the app's own files, and nothing is sent anywhere.

## What it does not do
- No AI, no machine learning model, no online lookup.
- No random choices in your plan. The only variety is in which reminder line or time goes out, as above.
- No account, no data sent anywhere.

The rules are covered by automated tests, including the guarantees above: the push and pull balance, the six workout coverage, how every target moves, and the due dates.

Questions or something that looks wrong: [open an issue](https://github.com/Viekso-del/lazy-workout-privacy/issues). The same history always gives the same answer, so it can be reproduced and fixed.

## Not medical advice
Parity is a training log, not a medical service. Its targets are a guess from the numbers you enter. Stop if something hurts, and check with a doctor before you start if you have a health condition, an injury or are unsure. The calorie target is a number you set. The app does not say what you should eat.
