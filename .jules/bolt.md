## 2024-05-24 - Factorio Surface Iteration Anti-Pattern
**Learning:** Iterating over all `game.surfaces` proactively every N ticks (e.g., in `on_nth_tick`) is a performance anti-pattern in Factorio mods, especially when only a small subset of surfaces might actually contain the entities being processed in that specific tick.
**Action:** Calculate and cache game state (like `wind_orientation` and `wind_speed`) lazily on-demand for specific surfaces associated with the processed entities during the tick, rather than for all surfaces upfront.
