# Finished prompt (example)

```
Goal: Users can sign in with Google and see Home quickly. Both fail today.

Context: Expo app in this repo. (1) After Google sign-in the app returns to the
login screen. (2) Home takes about 5 s to show at start.

Do, in this order:
1. Find the cause of the sign-in loop and fix it. Say what the cause was.
2. Measure Home start time, fix the largest delays, measure again.

Don't: add features, redesign screens, or deploy.

Rules: Ask before adding a library. Never print or commit secrets.

Output: One small commit per fix, plus a short report: cause, change,
before and after times.

Done when:
- Google sign-in lands on Home, with a test for the fixed cause.
- Home shows in under 2 s on a mid-range Android phone. If you have no phone,
  say so and give me the steps to measure it.

If stuck: If the cause is in Google or backend settings you cannot see, stop
and tell me exactly what to check.
```
