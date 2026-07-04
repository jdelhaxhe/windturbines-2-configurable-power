## 2024-05-24 - [Avoid Proactive O(N) game.surfaces Iteration]
**Learning:** In Factorio modding, proactively iterating over all `game.surfaces` on frequent ticks (like `on_nth_tick`) is a performance anti-pattern. Many surfaces may not contain relevant entities, leading to wasted calculations.
**Action:** Calculate and cache game state lazily on-demand for the specific surfaces associated with the processed entity during the iteration.
