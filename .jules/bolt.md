## 2024-05-24 - Unnecessary game.surfaces iteration in on_nth_tick
**Learning:** In Factorio mods, `script.on_nth_tick` runs globally even if there are no instances of the mod's entities. Iterating through `game.surfaces` when the mod's global state (`global.turbines`) is empty is a wasted computation and a performance anti-pattern.
**Action:** Always check if there are entities to process (e.g. `if not next(global.turbines) then return end`) before doing expensive operations or iterations in global update loops like `on_nth_tick`.
