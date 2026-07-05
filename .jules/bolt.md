## 2024-05-18 - Factorio Mod Proactive Iteration
**Learning:** Iterating over all `game.surfaces` proactively every N ticks (e.g., `script.on_nth_tick(2)`) is a major performance bottleneck in Factorio mods, especially for large games or mods like Space Exploration that create hundreds of surfaces.
**Action:** Replace proactive `game.surfaces` loops with lazy, on-demand evaluation inside the actual entity processing loop, caching the results per tick using the surface name as a key.
