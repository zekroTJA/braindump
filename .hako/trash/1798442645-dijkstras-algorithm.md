---
title: Dijkstras Algorithm
tags: []
created: 2026-12-28T07:23:38Z
updated: 2026-12-28T07:23:38Z
---

- [ ] Shortest path in weighted undirected graphs without negative edges.
- [ ] Uses a priority queue to always process the node with the smallest current distance first.
- [ ] Initialize distances to infinity, source to 0.
- [ ] Skip outdated entries if popped distance > recorded distance.
- [ ] Update neighbor distances if a shorter path is found via current node.
- [ ] Time Complexity: O((V+E)*logV).
- [ ] Fails with negative weights because once a node is finalized, it assumes no shorter path exists, which is invalid if negative edges exist.
