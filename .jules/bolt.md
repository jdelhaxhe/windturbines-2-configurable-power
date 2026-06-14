## 2024-05-24 - Avoid O(N) game.surfaces iteration
**Learning:** In Factorio modding, proactive O(N) iteration over all `game.surfaces` (such as in `on_nth_tick`) is a performance anti-pattern.
**Action:** Calculate and cache game state lazily on-demand for specific surfaces associated with the processed entity instead of iterating over all surfaces unconditionally.
