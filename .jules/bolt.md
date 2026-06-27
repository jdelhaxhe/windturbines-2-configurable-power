## 2024-05-24 - Avoid O(N) iteration over game.surfaces in on_nth_tick
**Learning:** Found a performance bottleneck where iterating over all `game.surfaces` inside a frequently called function like `on_nth_tick` can be very inefficient, especially if most surfaces are not relevant to the current entities being processed.
**Action:** Implemented lazy evaluation/caching instead. Calculate surface properties on-demand within the processing loop and cache them per tick to avoid redundant calculations and unnecessary full iteration over `game.surfaces`.
