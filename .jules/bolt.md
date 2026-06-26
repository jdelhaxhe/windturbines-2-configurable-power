## 2024-06-26 - [Factorio O(N) Game Surface Iteration]
**Learning:** Iterating over all `game.surfaces` proactively every few ticks (e.g., in `on_nth_tick`) is a performance anti-pattern in Factorio mods, especially for large saves like Space Exploration which may have hundreds of surfaces.
**Action:** Always compute surface-dependent state lazily on-demand for the specific surface of the entity currently being processed.
