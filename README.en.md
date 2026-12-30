# StateLogic-Bench

[Leaderboard](https://slbbench.com/?lang=en) · [Method](METHOD.md#method) · [Examples](EXAMPLES.md#examples) · [Blog](https://slbbench.com/?lang=en#/blog) · [Changelog](https://slbbench.com/?lang=en#/changelog) · [Report an issue](https://github.com/gulagala001/slbbench/issues/new?template=correction.md) · [中文](README.md)

## Overview

1. StateLogic-Bench (SLB) is an independently maintained benchmark for how coding agents handle changes in software state.
2. The benchmark covers three stages. Mechanism Design tests how agents derive rules from requirements. Product Implementation tests how they turn a partial design into a working feature. Project Evolution tests how they understand and modify existing code.
3. Tasks draw on open-source projects, engineering requests and established software. Version 1.0 has 30 tasks across design (11), implementation (9) and evolution (10). Active prompts, hidden tests and reference answers remain private.

---

## Evaluation method

1. Each setup specifies a model, an agent and a reasoning setting. SLB scores one valid submission per setup per task. The time limit is 90 minutes per task. The 44 turns include 14 two-turn tasks that split the time between analysis and implementation.
2. SLB runs the submitted software and replays user actions. Checks cover routine workflows, changes in event order, concurrent operations and recovery from failures. AI graders assess code comprehension and causal explanations using anonymized submissions and execution evidence.
3. Tasks carry equal weight within a stage. Each evolution task awards 10% for understanding, 60% for the improvement and 30% for the lower of the two scores.
4. The default overall score is the arithmetic mean of the three stage scores. Time, token usage and estimated cost are separate metrics.
5. Unresolved checks count as failures at the lower bound and passes at the upper bound. An unscored task keeps its weight and contributes a range of 0–100. The leaderboard ranks by midpoint, with equal midpoints tied. Overlapping ranges leave the order uncertain.
6. For models with multiple comparable setups, the default view selects the one with the highest overall midpoint. That setup represents the model across all stages.

---

### Task outline

```
Mechanism Design · 11 tasks
  Concurrency    Which requests can take effect when users act on the same resource?
  Permissions    What happens to ongoing work when a user revokes access?
  Recovery       What happens if a request succeeds but its reply is lost and the user tries again?

Product Implementation · 9 tasks
  Consistency    Does a change in one feature reach the other views?
  Ordering       Do features still work correctly when used in different sequences?
  Interruption   Can users resume unfinished work after restarting the application?

Project Evolution · 10 tasks
  Behavior       Under what conditions does the reported problem occur?
  Diagnosis      Which code changes the outcome of a later operation?
  Compatibility  Do existing workflows still work after the fix?
```

---

## Updates

* Leaderboard updates follow each verified batch of model and agent results.
* Records are grouped by date and edition. Corrections preserve the original scores, reasons and scope.
