## 2024-05-18 - Factorio Surface Iteration Bottleneck
**Learning:** In Factorio modding, proactive O(N) iteration over all `game.surfaces` (such as in an `on_nth_tick` handler) is a performance anti-pattern. This iterates over surfaces that may have absolutely no relevance to the entities being processed, wasting CPU cycles unnecessarily calculating game state.
**Action:** Always calculate and cache game state (like wind speed or orientation) lazily on-demand for the specific surface associated with the processed entity, rather than pre-calculating for all surfaces globally.
