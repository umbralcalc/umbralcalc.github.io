---
title: "Can I backtest the actions a simulation recommends?"
draft: true
cites:
- "[[how_can_a_simulation_tell_luck_from_skill]]"
nocite: |
  @angristpischke2009, @imbensrubin2015, @openaction2outcome
---

# Can I backtest the actions a simulation recommends?
<div style="height:0.75em;"></div>

Backtesting action-taking and tracing those actions to a causal outcome with historical data is a very difficult challenge.

The number of possible unique datasets which could typically be created by the same real-world system is usually much more varied when action-taking is taken into account.

<center><img src="https://pub-afdb1348ec964ca5b530aa758c0bdc56.r2.dev/assets/umbralcalculations/action-outcome-data.svg" width="600"/></center>

This means that unless: the number of possible relationships is small; the dataset is relatively large; and the system doesn't fundamentally change over time, the dataset you have to backtest with is not likely to be very representative of the action-to-outcome relationships of the real world system.

...now talk about quasi-experiments all kinds and the [openaction2outcome project](#ref-openaction2outcome)

## References and further reading

::: {#refs}
:::
