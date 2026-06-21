## 2024-05-24 - Factorio Surface Iteration Performance Trap
**Learning:** In Factorio modding, proactively iterating over `game.surfaces` (such as in an `on_nth_tick` handler) is an O(N) performance anti-pattern, particularly impactful when dealing with mods like Space Exploration which can generate hundreds of surfaces.
**Action:** Always fetch surface-specific state lazily or on-demand rather than trying to bulk-compute states for surfaces that might not even contain the entities being processed.
