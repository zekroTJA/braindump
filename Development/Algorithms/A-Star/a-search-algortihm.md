---
title: A* Search Algortihm
tags: []
created: 2026-12-28T09:26:25Z
updated: 2026-12-28T09:31:55Z
---

A* ("A star") finds a lowest-cost path from **one start node to one goal node** in a weighted graph or grid. It works like Dijkstra's algorithm, but uses an estimate of the remaining distance to steer the search towards the goal. Typical uses are game pathfinding and route planning.

## Core idea

A* always expands the open node with the lowest `f`:

```
f(n) = g(n) + h(n)
```

| Term | Meaning |
|---|---|
| `g(n)` | Known cost of the best path found so far from the start to `n` |
| `h(n)` | Heuristic: estimated cost from `n` to the goal |
| `f(n)` | Estimated total cost of a path through `n` |

It keeps two collections:

- **Open list:** discovered nodes waiting to be expanded, usually a min-heap ordered by `f`
- **Closed list:** nodes already expanded, usually a hash set or boolean array

## Algorithm

1. Put the start node on the open list with `g = 0`.
2. Remove the node `q` with the lowest `f` from the open list.
3. If `q` is the goal, follow the parent links back to the start and return the path.
4. Move `q` to the closed list.
5. For each traversable neighbour of `q`:
   - Compute `g_new = g(q) + cost(q, neighbour)`.
   - If the neighbour already has an equal or lower `g`, skip it.
   - Otherwise set its parent to `q`, store `g_new`, and add it to the open list with `f = g_new + h`.
6. Repeat from step 2. If the open list runs empty, no path exists.

> **Pitfall:** Test for the goal when a node is *removed* from the open list, not when it is first generated. Some implementations, including the C++ and C# versions in the reference, stop at generation, which can return a suboptimal path.

## Heuristics

### Common choices for grids

With `dx = |x - goal_x|` and `dy = |y - goal_y|`, and a straight step costing 1:

| Heuristic | Formula | Use when movement is |
|---|---|---|
| Manhattan | `dx + dy` | 4-directional |
| Diagonal (octile) | `(dx + dy) + (√2 - 2) * min(dx, dy)` | 8-directional, diagonal step costs √2 |
| Euclidean | `√(dx² + dy²)` | In any direction |

An exact `h` is possible by precomputing all pairwise distances, but this is usually too expensive. Without obstacles, the matching distance formula is already exact.

### What makes a heuristic good

- **Admissible:** never overestimates the true remaining cost. This guarantees an optimal path, provided closed nodes can be reopened when a cheaper route to them appears.
- **Consistent:** `h(n) ≤ cost(n, m) + h(m)` for every edge, with `h(goal) = 0`. This implies admissibility and means no node needs expanding twice.

| Heuristic value | Effect |
|---|---|
| `h = 0` | Same as Dijkstra |
| `h` below the true cost | Optimal; the closer to the true cost, the fewer nodes expanded |
| `h` equal to the true cost | Only nodes on optimal paths are expanded |
| `h` sometimes above the true cost | Often faster, but optimality is no longer guaranteed |

## Python implementation

Finds a path on an 8-directional grid where `1` is free and `0` is blocked. Diagonal moves between two blocked cells are allowed.

```python
import heapq
from math import sqrt

def octile(a, b):
    dx, dy = abs(a[0] - b[0]), abs(a[1] - b[1])
    return (dx + dy) + (sqrt(2) - 2) * min(dx, dy)

def a_star(grid, start, goal):
    rows, cols = len(grid), len(grid[0])
    if not grid[start[0]][start[1]] or not grid[goal[0]][goal[1]]:
        return None

    g = {start: 0}
    parent = {start: None}
    closed = set()
    open_heap = [(octile(start, goal), start)]

    while open_heap:
        _, node = heapq.heappop(open_heap)
        if node == goal:
            path = []
            while node is not None:
                path.append(node)
                node = parent[node]
            return path[::-1]
        if node in closed:  # outdated duplicate entry
            continue
        closed.add(node)

        for dr in (-1, 0, 1):
            for dc in (-1, 0, 1):
                nxt = (node[0] + dr, node[1] + dc)
                if nxt in closed:  # also skips node itself
                    continue
                if not (0 <= nxt[0] < rows and 0 <= nxt[1] < cols):
                    continue
                if not grid[nxt[0]][nxt[1]]:
                    continue
                g_new = g[node] + (sqrt(2) if dr and dc else 1)
                if g_new < g.get(nxt, float("inf")):
                    g[nxt] = g_new
                    parent[nxt] = node
                    heapq.heappush(open_heap, (g_new + octile(nxt, goal), nxt))
    return None
```

Never reopening closed nodes is safe here because the octile heuristic is consistent.

## Complexity

For an explicit graph with `V` nodes and `E` edges, a consistent heuristic and a binary heap:

- **Time:** `O((V + E) log V)` in the worst case. The reference gives `O(E)`, which leaves out the heap operations.
- **Space:** `O(V + E)` with duplicate heap entries, as in the code above, or `O(V)` with one entry per node.

A good heuristic reduces the nodes expanded in practice, but does not improve the general worst case.

## Limitations

- Path quality and speed depend heavily on the heuristic.
- Memory is often the bottleneck, since all discovered nodes are stored.
- Edge costs must be non-negative.
- It targets a single goal; other algorithms suit multi-destination problems better.

## When to use which algorithm

| Problem | Algorithm |
|---|---|
| One source, one destination, useful heuristic available | **A\*** |
| One source, all destinations, unweighted | BFS |
| One source, all destinations, non-negative weights | Dijkstra |
| One source, all destinations, negative weights | Bellman-Ford |
| All pairs | Floyd-Warshall or Johnson's |

## Key takeaways

- A* is Dijkstra plus a goal-directed estimate: `f = g + h`.
- An admissible heuristic is what makes the result optimal.
- Match the heuristic to the allowed movement: Manhattan for 4 directions, octile for 8, Euclidean for any.

## Reference

- [A* Search Algorithm, GeeksforGeeks](https://www.geeksforgeeks.org/dsa/a-search-algorithm/), supplemented with general background on heuristic properties, complexity and memory use
