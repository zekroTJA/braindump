---
title: Rust Example
tags: []
created: 2026-12-28T09:28:18Z
updated: 2026-12-28T09:32:21Z
---

[[A* Search Algortihm]] example in [[Rust]].
```rust
use std::cmp::Reverse;
use std::collections::{BinaryHeap, HashMap};
 
type Pos = (usize, usize);
 
fn manhattan(a: Pos, b: Pos) -> usize {
    a.0.abs_diff(b.0) + a.1.abs_diff(b.1)
}
 
/// `true` = free cell, `false` = blocked cell
fn a_star(grid: &[Vec<bool>], start: Pos, goal: Pos) -> Option<usize> {
    let is_free = |p: Pos| {
        grid.get(p.0).and_then(|row| row.get(p.1)).copied().unwrap_or(false)
    };
    if !is_free(start) || !is_free(goal) {
        return None;
    }
 
    let mut best_g = HashMap::from([(start, 0)]);
    // BinaryHeap is a max-heap; Reverse makes it pop the lowest f first.
    let mut open = BinaryHeap::from([Reverse((manhattan(start, goal), 0, start))]);
 
    while let Some(Reverse((_, g, node))) = open.pop() {
        if node == goal {
            return Some(g);
        }
        if g > best_g[&node] {
            continue; // outdated duplicate entry
        }
 
        let (r, c) = node;
        // At 0, wrapping_sub gives usize::MAX, which is_free rejects as out of bounds.
        let neighbours = [
            (r.wrapping_sub(1), c),
            (r + 1, c),
            (r, c.wrapping_sub(1)),
            (r, c + 1),
        ];
        for next in neighbours {
            let g_new = g + 1;
            if is_free(next) && best_g.get(&next).map_or(true, |&old| g_new < old) {
                best_g.insert(next, g_new);
                open.push(Reverse((g_new + manhattan(next, goal), g_new, next)));
            }
        }
    }
    None
}
 
fn main() {
    let grid = vec![
        vec![true, true, true],
        vec![false, false, true],
        vec![true, true, true],
    ];
    println!("{:?}", a_star(&grid, (0, 0), (2, 0))); // Some(6)
}
```
