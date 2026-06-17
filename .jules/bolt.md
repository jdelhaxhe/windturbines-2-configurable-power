## 2024-05-19 - Factorio Surface Iteration Anti-Pattern
**Learning:** In Factorio modding, proactively iterating over all `game.surfaces` every tick (or few ticks) is a major performance bottleneck, especially in large mods with many surfaces.
**Action:** Always refactor proactive global surface iterations into lazy, on-demand calculations for specific surfaces associated with entities currently being processed. Cache the results for the duration of the tick to avoid duplicate calculations.
