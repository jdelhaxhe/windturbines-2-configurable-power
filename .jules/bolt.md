## 2024-06-01 - Factorio Surface Iteration Anti-Pattern
**Learning:** Iterating over `game.surfaces` in `on_nth_tick` is highly inefficient in Factorio, especially with mods like Space Exploration that add hundreds of surfaces. Calculations should be done lazily on demand for the specific surface associated with the processed entity.
**Action:** Replace proactive iteration over all surfaces with lazy evaluation/caching scoped only to the surfaces currently being accessed.
