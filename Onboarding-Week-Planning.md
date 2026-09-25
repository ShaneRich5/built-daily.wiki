# Plan your first week, before you ever see an empty app

A walkthrough of Built Daily's onboarding week-planning flow, captured directly from the running app with Playwright — ten screenshots, one continuous pass, no staged states.

- Issue: [#35](https://github.com/ShaneRich5/built-daily/issues/35)
- Pull request: [#36](https://github.com/ShaneRich5/built-daily/pull/36)
- Test account: `shane.richards121+test@gmail.com`
- Viewport: 390 × 844

## User story

- **As** a new Built Daily user finishing sign-up
- **I want** to set a weekly goal and plan a few workouts before I land on the home screen
- **So that** my first week is already scheduled instead of me facing an empty planner with nothing telling me what to do next

### Acceptance criteria

- [x] A signed-in user who hasn't finished onboarding is guided to weekly goal → days → starter template, in that order.
- [x] Every step can be skipped without blocking access to the rest of the app.
- [x] Finishing (or skipping) marks onboarding complete — the flow never asks again.
- [x] The goal and scheduled days use the same write paths as the planner and progress screens, so nothing about them is special-cased.

---

## 1. Signing in drops you straight into onboarding

The test account has never finished onboarding, so visiting any page redirects to `/onboarding` automatically — no empty home screen first.

**Step 1 of 3 — weekly goal.** Six options, `2` through `7`×/week, matching the same targets used on the Progress page. Consistency framing up front: "pick something you can actually keep up." `OnboardingGate` does the redirecting — it watches `users/{uid}.onboardingCompletedAt` and only exempts `/onboarding` and `/login`.

| Before choosing | 3× a week selected |
| --- | --- |
| ![Onboarding step 1, no option selected](images/onboarding/onboarding-01-step1-goal.png) | ![Onboarding step 1 with 3x a week selected](images/onboarding/onboarding-02-step1-goal-selected.png) |

## 2. Days are capped to what's actually left this week

Today is Friday, September 25 — only two days remain in the Sunday-start week, so the picker offers exactly those two, even though the goal was set to three.

**Step 2 of 3 — which days.** "Pick up to 2 days" — the cap is `min(weeklyGoal, remainingDays.length)`, not the raw goal. Leaving every day unpicked is explicitly fine: the copy says so, and Finish still works from here.

| Nothing picked yet | Both days picked |
| --- | --- |
| ![Onboarding step 2, nothing selected](images/onboarding/onboarding-03-step2-days-empty.png) | ![Onboarding step 2 with both days selected](images/onboarding/onboarding-04-step2-days-selected.png) |

## 3. One starter template per day, defaulted for you

Every selected day defaults to Full body so Finish is always one tap away — but each day can be changed independently, reusing the exact five starters the planner's own schedule form offers.

**Step 3 of 3 — templates.** Today and Saturday both start on Full body. Switching Saturday to Upper body shows the per-day choice is independent, not a single global pick. Finish writes one `scheduledWorkouts` entry per day via `addScheduledWorkout` — the same function the planner's "Add to calendar" button calls.

| Both default to Full body | Saturday switched to Upper body |
| --- | --- |
| ![Onboarding step 3, both defaulted to Full body](images/onboarding/onboarding-05-step3-templates-default.png) | ![Onboarding step 3 with Saturday switched to Upper body](images/onboarding/onboarding-06-step3-templates-picked.png) |

## 4. Finish lands you on a home screen that already has a plan

No confirmation dialog, no extra tap — Finish saves everything and routes straight to `/`. This is a real, unstaged screenshot of the account immediately after.

![Home screen immediately after finishing onboarding](images/onboarding/onboarding-07-home-after-finish.png)

## 5. The planner shows real entries, not a special onboarding preview

Because onboarding writes through `addScheduledWorkout`, the planner's calendar and Browse list treat these exactly like anything scheduled by hand — reschedule, remove, and Start all work immediately.

Fri 25 and Sat 26 both carry the "Scheduled session" marker on the week calendar. The Browse list below groups them under **Today** and **Tomorrow**, each showing the exercise count and a working `Start` link straight into the workout screen.

![Planner week calendar with Friday and Saturday marked as scheduled](images/onboarding/onboarding-08-planner-calendar.png)

![Planner browse list showing Full body today and Upper body tomorrow](images/onboarding/onboarding-09-planner-browse-list.png)

## 6. The weekly goal landed too, not just the days

Progress reads the same `settings/progress` document the planner and group signals already use — onboarding didn't invent a parallel place to store the goal.

"3 workouts this week" confirms `setWeeklyGoal(3)` was called and picked up everywhere else in the app that reads it, including group consistency signals.

![Progress page showing a fresh week with a 3 workout weekly goal](images/onboarding/onboarding-10-progress-weekly-goal.png)

---

Captured live against `localhost:3000` on the `feat/onboarding-week-planning` branch. Test data (both scheduled entries) was removed from the account after this pass.

*A [Claude-generated interactive version](https://claude.ai/artifact/N5vbmvJpbcs47KEemLXTrT) of this walkthrough also exists, privately.*
