---
title: Dijkstras's Algorithm
tags: []
created: 2026-12-28T07:26:10Z
updated: 2026-12-28T07:26:44Z
---

Finds the shortest distance from one source vertex to every other vertex in a weighted graph. **All edge weights must be non-negative.**
 
## Core idea
 
Greedy: always expand the closest vertex that hasn't been settled yet. With no negative weights, no later detour can improve on that distance, so it is final.
 
## Data structures
 
| Structure | Purpose |
|---|---|
| Adjacency list | Neighbors and edge weights for each vertex |
| `dist[]` | Best distance found so far |
| Min-heap | `(distance, vertex)` pairs, closest first |
 
## Steps
 
1. Set `dist[src] = 0` and all other distances to infinity. Push `(0, src)` onto the heap.
2. Pop the pair `(d, u)` with the smallest distance.
3. If `d > dist[u]`, the entry is outdated: skip it.
4. Relax each edge `u → v` of weight `w`: if `dist[u] + w < dist[v]`, update `dist[v]` and push the new pair.
5. Repeat from step 2 until the heap is empty.
 
## Example
 
Undirected graph, source `0`:
 
| Edge | 0–1 | 0–2 | 1–2 | 1–4 | 2–3 | 3–4 |
|---|---|---|---|---|---|---|
| Weight | 4 | 8 | 3 | 6 | 2 | 10 |
 
| Popped | Action | `dist` for vertices 0 to 4 |
|---|---|---|
| (0, 0) | Set 1 to 4 and 2 to 8 | `[0, 4, 8, ∞, ∞]` |
| (4, 1) | Improve 2 to 7, set 4 to 10 | `[0, 4, 7, ∞, 10]` |
| (7, 2) | Set 3 to 9 | `[0, 4, 7, 9, 10]` |
| (8, 2) | Outdated, skip | unchanged |
| (9, 3) | No improvement | unchanged |
| (10, 4) | No improvement | unchanged |
 
Result: `[0, 4, 7, 9, 10]`
 
## Python
 
```python
import heapq
 
 
def dijkstra(graph, src):
    """graph[u] is a list of (neighbor, weight) pairs."""
    dist = [float("inf")] * len(graph)
    dist[src] = 0
    heap = [(0, src)]
 
    while heap:
        d, u = heapq.heappop(heap)
        if d > dist[u]:
            continue  # outdated entry
        for v, w in graph[u]:
            candidate = d + w
            if candidate < dist[v]:
                dist[v] = candidate
                heapq.heappush(heap, (candidate, v))
 
    return dist
 
 
graph = [
    [(1, 4), (2, 8)],
    [(0, 4), (2, 3), (4, 6)],
    [(0, 8), (1, 3), (3, 2)],
    [(2, 2), (4, 10)],
    [(1, 6), (3, 10)],
]
print(dijkstra(graph, 0))  # [0, 4, 7, 9, 10]
```
 
## Complexity
 
For `V` vertices and `E` edges, using a binary heap:
 
- **Time:** O((V + E) log V)
- **Space:** O(V + E)
 
## Pitfalls
 
- **Negative weights:** a negative edge could shorten the path to a vertex already treated as final, so results may be wrong. Use Bellman–Ford instead.
- **Duplicate heap entries:** a vertex can be in the heap several times. The check in step 3 handles this.
- **Unreachable vertices:** their distance stays infinite.
- **Distances only:** to recover the actual paths, also store each vertex's predecessor whenever its distance improves.
 
## Source
 
- [GeeksforGeeks: Dijkstra's Algorithm](https://www.geeksforgeeks.org/dsa/dijkstras-shortest-path-algorithm-greedy-algo-7/)
