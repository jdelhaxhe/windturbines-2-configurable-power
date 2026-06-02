## 2026-06-02 - Factorio O(N) Iteration Anti-Pattern
**Learning:** Iterating proactively over all `game.surfaces` inside frequent ticks (like `on_nth_tick(2)`) causes severe performance bottlenecks in save games with many surfaces (e.g. Space Exploration).
**Action:** Compute game state lazily (on-demand) only for the specific surfaces associated with entities currently being processed in the tick, rather than calculating it upfront for all available surfaces.
