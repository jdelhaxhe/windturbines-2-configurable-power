## 2024-05-14 - Lazy Evaluation of Surfaces
**Learning:** In Factorio modding, proactive O(N) iteration over all game.surfaces (such as in on_nth_tick) is a performance anti-pattern. Calculate and cache game state lazily on-demand for specific surfaces associated with the processed entity.
**Action:** Apply lazy evaluation to O(N) loops when possible.
