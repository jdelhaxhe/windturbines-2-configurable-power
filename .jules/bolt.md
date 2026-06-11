## 2024-05-24 - Proactive surface iteration overhead
**Learning:** Iterating over all `game.surfaces` in `on_nth_tick` is an O(N) performance anti-pattern in Factorio mods, especially problematic with mods like Space Exploration that create hundreds of surfaces.
**Action:** Calculate and cache game state lazily on-demand for specific surfaces associated with the processed entity instead of pre-calculating for all surfaces.
