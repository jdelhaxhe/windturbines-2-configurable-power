## 2026-06-28 - Factorio Surface Iteration
**Learning:** In Factorio modding, proactively iterating over all `game.surfaces` in a high-frequency tick handler (`on_nth_tick`) is a performance anti-pattern, especially with mods like Space Exploration that add hundreds of surfaces.
**Action:** Lazily calculate and cache surface-specific state only for surfaces where entities actually exist and are being processed during the current tick.
