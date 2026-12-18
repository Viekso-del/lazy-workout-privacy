---
layout: default
title: How Parity decides
---

# How Parity decides

Last updated: 18 December 2026

Parity has no AI in it. Your workout comes from a short list of fixed rules, written below. Give it the same history, settings and date and it gives you the same workout. There is no randomness, no model and no server involved. This page covers how workouts and targets are chosen. The energy (calorie) figures are separate: they are rough estimates, they use your body weight if you have shared it, and they are not measurements. This page describes how the current version is designed to work. Rules can change in later versions, and the app can contain mistakes.

**Parity is not a doctor and not a coach.** Its workouts and targets are automatic suggestions, not medical or professional training advice. You are responsible for how you train: listen to your body and stop if something hurts. [Read the full health and safety notice](./#health-and-safety).

## Your first session
The first session is a test: three all-out sets, one each of push-up, pull-up and squat, about 6 minutes. Your starting target for each is about 65 percent of what you managed, so that three sets should be possible.

Warm up first. Stop any set early if your form breaks or something hurts. A target is a starting point, not a requirement.

If you cannot do a pull-up, the test asks for a dead hang. 15 seconds or more starts you on negative pull-ups. Less starts you on the hang itself.

The other exercises start from those three numbers. For the first three times each one shows up, the app is still calibrating it, and the target follows 65 percent of your best max set.

## What a workout is
About 30 minutes, six exercises, three sets each:
1. Push
2. Pull
3. Legs: squat or lunge, whichever you did longest ago
4. A second push or pull, alternating between sessions
5. Glutes
6. Core: whichever of sit-up, leg raise, plank, superman or burpee you did longest ago

Inside each family the app picks the version you did longest ago. The rules treat versions on the same level as equally hard. The planner is designed so that push and pull stay within one exercise of each other over any four workouts, and every family shows up at least once in any six.

Short is the first three exercises, two sets each, about 10 minutes, with the same targets.

## The sets
Sets one and two are the target. The last set is a max set: do at least the target. The number on screen starts at the target, so the lazy path is one tap on Done. Plus and minus change what you log. Stop a set when your form breaks or something hurts, even if you have not reached the number.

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
The app decides, not a calendar. After a normal workout the next one is due in 2 days. After one you marked hard, or one with two or more exercises with a missed set, in 3 days. After a Short workout, the next day. The plan is designed so that the gap is never more than 3 days and there are never more than 4 workouts in a rolling 7 days. If you train before it is due, the gap after that is at least 3 days. A day you rest on plan counts as done.

## How long it says it will take
Today shows an estimate. It starts from a formula (a few seconds a rep, the planned rest) and then adjusts to how you actually train. If the estimate runs past about 33 minutes, the planner drops a third set, core first, until it fits.

The clock starts at your first set, not when you open the app. It stops at your last Done, not at the slide. A pause of 10 minutes or more is subtracted.

## What it does not do
- No AI, no machine learning model, no online lookup.
- No random choices.
- No account, no data sent anywhere.

The rules are covered by automated tests, including the push and pull balance, the six workout coverage, how every target moves, and the due dates. Tests reduce mistakes but cannot rule them out.

Questions or something that looks wrong: [open an issue](https://github.com/Viekso-del/lazy-workout-privacy/issues). The same history, settings and date give the same answer, so it can be reproduced and looked into.

## Not medical advice
Parity is a training log, not a medical service, doctor or coach. Its targets, rest times, estimates and charts are automatic and approximate, and they may be wrong for you. They are not medical, health, nutrition or professional training advice. The calorie target is a number you set, and the app does not say what you should eat. Check with a doctor before you start if you have a health condition, an injury or are unsure. Stop if something hurts, and listen to your body. You are responsible for how you train. Read the [full health and safety notice](./#health-and-safety).
