## 2026-07-03 - Factorio O(N) Surface Iteration Anti-Pattern
**Learning:** Iterating over all `game.surfaces` proactively (e.g., in `on_nth_tick`) is a significant performance anti-pattern in Factorio mods, especially for large saves or overhaul mods like Space Exploration which create many surfaces.
**Action:** Calculate and cache game state lazily on-demand for specific surfaces associated with the processed entity instead of calculating it for all surfaces ahead of time.
