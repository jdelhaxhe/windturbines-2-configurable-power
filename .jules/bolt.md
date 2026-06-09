## 2026-06-09 - Avoid Proactive game.surfaces Iteration
**Learning:** In Factorio modding, a proactive O(N) iteration over all `game.surfaces` (such as in `on_nth_tick`) is a performance anti-pattern. Often, game state is only needed for the surfaces actually associated with processed entities.
**Action:** Calculate and cache game state lazily on-demand for specific surfaces associated with the processed entity, rather than eagerly evaluating it for all surfaces.
