## 2026-07-08 - Proactive Game State Iteration in Factorio
**Learning:** Iterating over all `game.surfaces` in high-frequency event handlers (like `on_nth_tick(2)`) is a performance anti-pattern. Many surfaces in Factorio might not contain any relevant entities for the mod, making the calculation redundant.
**Action:** Use lazy evaluation pattern for surface-level properties (like wind speed/orientation) by calculating and caching them on-demand only for the surfaces that house active entities being processed in the current tick.
