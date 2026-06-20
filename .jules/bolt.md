## 2024-05-24 - Factorio Surface Iteration Anti-Pattern
**Learning:** Proactive O(N) iteration over all `game.surfaces` (e.g., in `on_nth_tick`) is a performance anti-pattern in Factorio modding.
**Action:** Calculate and cache game state lazily on-demand for specific surfaces associated with the processed entity instead of iterating over all surfaces globally.
