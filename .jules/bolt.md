## 2024-06-29 - O(N) Iteration Over Game Surfaces
**Learning:** In Factorio modding, proactively iterating over all `game.surfaces` (such as in an `on_nth_tick` handler) is an O(N) performance anti-pattern. This is especially problematic if there are many inactive surfaces.
**Action:** Use lazy evaluation instead. Calculate and cache game state on-demand specifically for the surfaces associated with the entities currently being processed.
