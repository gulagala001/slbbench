# StateLogic-Bench

[Leaderboard](https://slbbench.com/?lang=en) · [Method](METHOD.md#method) · [Examples](EXAMPLES.md#examples) · [Blog](https://slbbench.com/?lang=en#/blog) · [Changelog](https://slbbench.com/?lang=en#/changelog) · [Report an issue](https://github.com/gulagala001/slbbench/issues/new?template=correction.md) · [中文](README.md)

## Overview

StateLogic-Bench (SLB) is an independently maintained benchmark for how AI models and coding agents handle changes in software state. For example, one reservation expires and someone else books the same item. A cancellation for the first reservation arrives late. Does the second booking still stand?

Version 1.0 covers 30 engineering tasks. Mechanism Design tests how agents define rules, Product Implementation tests how features work together, and Project Evolution tests how agents understand and improve existing code.

---

## Evaluation method

1. Each configuration specifies the model, agent and reasoning setting. Each task has a 90-minute limit. One valid submission counts per configuration and task.
2. Automated checks run the submitted software, replay user actions and verify results and saved data. AI graders assess code comprehension and explanations of causes using anonymized answers, source code and execution records.
3. Tasks have equal weight within each stage. The default overall score is the mean of the three stage scores. Time, token use and estimated cost are reported separately.
4. The main leaderboard shows the configuration with the highest overall score midpoint for each model. Each stage ranks those same configurations by its own score midpoint. Equal midpoints tie. When ranges overlap, the order is uncertain.

[Scoring formulas, unscored tasks and costs](METHOD.md#method)

---

## Task outline

```
Mechanism Design · 11 tasks
  Concurrency    Which requests can take effect when users act on the same resource?
  Permissions    What happens to ongoing work when a user revokes access?
  Recovery       What if a successful request is repeated after the reply is lost?

Product Implementation · 9 tasks
  Consistency    Does a change in one feature reach the other views?
  Ordering       Do features still work correctly when used in different sequences?
  Interruption   Can work resume after a restart?

Project Evolution · 10 tasks
  Behavior       Under what conditions does the reported problem occur?
  Diagnosis      Which code changes the outcome of a later operation?
  Compatibility  Do existing workflows still work after the fix?
```

---

## Releases and feedback

[Release notes](CHANGES.md#release-notes) · [Suggest a configuration](https://github.com/gulagala001/slbbench/issues/new?template=model.md)
