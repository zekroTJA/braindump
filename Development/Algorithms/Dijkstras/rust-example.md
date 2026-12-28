---
title: Rust Example
tags: []
created: 2026-12-28T07:57:57Z
updated: 2026-12-28T07:58:43Z
---

[[Dijkstras's Algorithm]] example in [[Rust]]
```rust
use std::cmp::Reverse;
use std::collections::BinaryHeap;

/// graph[u] is a list of (neighbor, weight) pairs.
/// Unreachable vertices are returned as None.
fn dijkstra(graph: &[Vec<(usize, u32)>], src: usize) -> Vec<Option<u32>> {
    let mut dist = vec![None; graph.len()];
    dist[src] = Some(0);

    // BinaryHeap is a max-heap; Reverse turns it into a min-heap.
    let mut heap = BinaryHeap::from([Reverse((0, src))]);

    while let Some(Reverse((d, u))) = heap.pop() {
        if dist[u].is_some_and(|best| d > best) {
            continue; // outdated entry
        }
        for &(v, w) in &graph[u] {
            let candidate = d + w;
            if dist[v].is_none_or(|best| candidate < best) {
                dist[v] = Some(candidate);
                heap.push(Reverse((candidate, v)));
            }
        }
    }

    dist
}
```
