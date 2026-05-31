## 2024-05-31 - Factorio Mod Optimization
**Learning:** `table_size` can be slow, standard lua `next()` iteration with a global state tracker is slightly weird. Factorio modding loop in `script.on_nth_tick(2, function(event) ... end)` might iterate too slowly if table is big, or recalculate values every tick.
**Action:** Let us see if we can optimize the `on_nth_tick` or avoid caching values excessively.
