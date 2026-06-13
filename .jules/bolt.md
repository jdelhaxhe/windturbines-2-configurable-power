
## 2026-06-13 - [O(N) Iteration Over game.surfaces Anti-Pattern]
**Learning:** Proactive O(N) iteration over all `game.surfaces` (such as in `on_nth_tick`) is a severe performance anti-pattern in Factorio modding, especially in games with many surfaces (like Space Exploration). It's much faster to calculate and cache these game state properties lazily on-demand for only the specific surfaces associated with the actively processed entities.
**Action:** When updating entity states on regular intervals, identify properties that depend on the surface. Instead of looping over all surfaces to pre-cache these properties, use lazy evaluation to compute and cache them for the specific surface of each processed entity.
