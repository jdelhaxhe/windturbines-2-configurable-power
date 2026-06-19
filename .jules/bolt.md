## 2026-06-19 - O(N) game.surfaces iteration anti-pattern
**Learning:** Proactive O(N) iteration over all `game.surfaces` in a frequent tick handler (like `on_nth_tick`) is a performance anti-pattern in Factorio modding, as many surfaces may not contain the relevant entities and querying them wastes CPU cycles.
**Action:** Calculate and cache game state lazily on-demand only for specific surfaces associated with the processed entities during each tick.
