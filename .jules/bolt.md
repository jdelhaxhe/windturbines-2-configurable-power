## 2024-06-03 - Lazy Game Surface Iteration in Factorio
**Learning:** In Factorio modding, proactively iterating over all `game.surfaces` on frequent ticks (e.g., `on_nth_tick(2)`) is an O(N) performance anti-pattern because the number of surfaces can be large, and many surfaces may not even contain the entities being managed.
**Action:** Lazily calculate and cache surface-specific game state (like wind speed and orientation) on-demand only for the surfaces that contain the entities currently being processed in the given tick loop.
