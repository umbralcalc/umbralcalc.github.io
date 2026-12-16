---
title: "How does a simulation calculate its next values?"
images:
  - https://pub-afdb1348ec964ca5b530aa758c0bdc56.r2.dev/assets/umbralcalculations/state-partition-histories.svg
cites:
- "[[what_is_a_state_partition_in_a_simulation]]"
- "[[what_decides_when_a_simulations_next_timestep_happens]]"
nocite: |
  @durbinkoopman2012
---

# How does a simulation calculate its next values?
<div style="height:0.75em;"></div>

It uses a calculation chosen for that partition, which reads the simulation's histories and the partition's own parameters and then returns its next values.

To see what that calculation has to read, it helps to have an overall simulation data view: a 'state partition histories' structure, which is a collection of each state partition history that exists within the simulation.

<center><img src="https://pub-afdb1348ec964ca5b530aa758c0bdc56.r2.dev/assets/umbralcalculations/state-partition-histories.svg" width=600/></center>

How do we determine the 'next values' of each state partition in time?

This is where we should maintain full flexibility in choice of calculation so that our simulation is able to represent many different real-world systems.

Each of these calculations for a given partition specifies how the state partition histories and cumulative timesteps history data are used to determine the next values of the state partition.

In order to support even more flexibility in configuration, the calculation should also take in a set of parameters which are specific to that partition.

<center><img src="https://pub-afdb1348ec964ca5b530aa758c0bdc56.r2.dev/assets/umbralcalculations/partition-iteration.svg" /></center>

## References and further reading

::: {#refs}
:::
