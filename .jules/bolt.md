## 2026-06-05 - [O(N) Iteration Over Game Surfaces Anti-Pattern]
**Learning:** In Factorio modding, a proactive O(N) iteration over all `game.surfaces` (such as in `on_nth_tick`) is a performance anti-pattern. Instead of pre-calculating state for every surface on the off chance it's needed, it's significantly faster to calculate and cache game state lazily on-demand for specific surfaces associated with the processed entity.
**Action:** Always prefer lazy state calculation and caching for entity-specific logic rather than global loops, particularly in frequent ticker events.
