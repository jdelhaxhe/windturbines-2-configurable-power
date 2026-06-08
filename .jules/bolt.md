## 2026-06-08 - [Avoid O(N) iteration over game.surfaces in on_nth_tick]
**Learning:** [In Factorio modding, proactive O(N) iteration over all `game.surfaces` (such as in `on_nth_tick`) is a performance anti-pattern. This is because games can have many surfaces, and iterating over all of them can scale poorly, especially on tick events.]
**Action:** [Calculate and cache game state lazily on-demand for specific surfaces associated with the processed entity.]
