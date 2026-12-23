---
name: incremental-implementation
description: Builds features and fixes in small, reviewable steps, stopping for the user's review after each one. Use this whenever you implement a multi-part feature, a bug fix with several parts (test, fix, notes), or any change that would otherwise produce one large diff, even if the user doesn't ask for steps.
---

Implement only the current step, run its tests, then stop and report before starting the next.

- Propose the step breakdown first (e.g. entities, then one controller/service slice at a time). Suggest further splits when they make review easier.
- When reporting, say what changed, give the test result, and name the next step.
