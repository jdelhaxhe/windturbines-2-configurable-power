## 2024-03-24 - Avoid proactive O(N) surface iteration
**Learning:** Proactive O(N) iteration over all `game.surfaces` (such as in `on_nth_tick`) is a performance anti-pattern in Factorio modding.
**Action:** Calculate and cache game state lazily on-demand for specific surfaces associated with the processed entity, rather than pre-calculating for all surfaces.