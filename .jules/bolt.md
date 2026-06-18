## 2024-05-18 - Factorio Mod Proactive game.surfaces Iteration
**Learning:** In Factorio modding, a proactive O(N) iteration over all `game.surfaces` (such as in `on_nth_tick`) is a performance anti-pattern. Evaluating state for surfaces without relevant entities creates unnecessary load, especially on larger saves.
**Action:** Calculate and cache game state lazily on-demand for specific surfaces associated with the processed entity, avoiding loops over all global states whenever possible.
