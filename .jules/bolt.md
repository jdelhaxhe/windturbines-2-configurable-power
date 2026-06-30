## 2024-06-30 - [Factorio Lazy State Evaluation]
**Learning:** [In Factorio mods, proactive O(N) iteration over `game.surfaces` every few ticks is a significant performance anti-pattern because heavy modpacks like Space Exploration can introduce hundreds of surfaces, wasting CPU on unpopulated ones.]
**Action:** [Always cache and evaluate state like wind properties lazily, querying `game.surfaces` only for the specific surface associated with the currently processed entity.]
