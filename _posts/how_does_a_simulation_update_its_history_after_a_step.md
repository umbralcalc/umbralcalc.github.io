---
title: "How does a simulation update its history after a step?"
images:
  - https://pub-afdb1348ec964ca5b530aa758c0bdc56.r2.dev/assets/umbralcalculations/update-time-history.svg
cites:
- "[[how_does_a_simulation_calculate_its_next_values]]"

---

# How does a simulation update its history after a step?
<div style="height:0.75em;"></div>

The simplest answer is to do this for all partitions at once, so that every partition stays in step with the simulation's clock.

Having calculated the next values of each state partition and the next timestep, we should perform operations over the cumulative timesteps history and each state partition history to update their structures with this new data.

This is an important procedure to perform all at once to ensure that the all of the state partitions in the simulation are synchronised against its virtual clock.

<center><img src="https://pub-afdb1348ec964ca5b530aa758c0bdc56.r2.dev/assets/umbralcalculations/update-time-history.svg" /></center>

<center><img src="https://pub-afdb1348ec964ca5b530aa758c0bdc56.r2.dev/assets/umbralcalculations/update-state-partition-history.svg" /></center>

## References and further reading

::: {#refs}
:::
