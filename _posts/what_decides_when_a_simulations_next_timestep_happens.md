---
title: "What decides when a simulation's next timestep happens?"
images:
  - https://pub-afdb1348ec964ca5b530aa758c0bdc56.r2.dev/assets/umbralcalculations/timeline.svg
cites:
- "[[how_does_a_simulation_keep_track_of_time]]"
nocite: |
  @lawkelton2014
---

# What decides when a simulation's next timestep happens?
<div style="height:0.75em;"></div>

This basically depends on the simulation type. 

Let's call the operation which does this 'advance time'.

New states of the simulation may happen at different times, so something has to determine where those times fall along the simulation timeline.

When simulating systems in the real world, it can be desireable in some situations to be able to structure the times along the timeline at regular intervals.

In other situations it can be desirable to have an unstructured or randomly-drawn set of times along the timeline.

<center><img src="https://pub-afdb1348ec964ca5b530aa758c0bdc56.r2.dev/assets/umbralcalculations/timeline.svg" /></center>

In order to allow this flexibility in choice between situations, let's specify an 'advance time' calculation which takes in the current cumulative timesteps history and outputs the next timestep following the latest time found in the history (at index 0).

<center><img src="https://pub-afdb1348ec964ca5b530aa758c0bdc56.r2.dev/assets/umbralcalculations/advance-time.svg" /></center>

## References and further reading

::: {#refs}
:::
