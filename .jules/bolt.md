## 2024-06-24 - Avoid O(N) proactive iteration over all game.surfaces
**Learning:** In Factorio modding, proactive O(N) iteration over all `game.surfaces` (such as in `on_nth_tick`) is a performance anti-pattern. Calculating game state for all surfaces even when most may not have related entities wastes CPU cycles.
**Action:** Calculate and cache game state lazily on-demand for specific surfaces associated with the processed entity, rather than eagerly evaluating for all surfaces.
