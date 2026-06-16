## 2024-05-15 - [Anti-Pattern] O(N) iteration over game.surfaces in Factorio mods
**Learning:** Proactive O(N) iteration over all `game.surfaces` (such as in `on_nth_tick`) is a performance anti-pattern. Most surfaces may not have active entities associated with them.
**Action:** Calculate and cache game state lazily on-demand for specific surfaces associated with the processed entity instead of eager loading all.
