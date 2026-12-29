# Redundant Connection

## Problem Description

In this problem, a tree is an undirected graph that is connected and has no cycles. You are given a graph that started as a tree with `n` nodes labeled `1` to `n`, with one additional edge added, creating exactly one cycle. Given `edges` (an array of `n` edges, where `edges[i] = [a_i, b_i]`), find the edge that, if removed, would make the graph a tree again. If there are multiple answers, return the one that occurs **last** in the input.

**Constraints:**
- n == edges.length
- 3 <= n <= 1000
- edges[i].length == 2
- 1 <= a_i < b_i <= n
- a_i != b_i
- No repeated edges
- The given graph is connected

---

## Examples

### Example 1:
```
Input: edges = [[1,2],[1,3],[2,3]]
Output: [2,3]
Explanation: The cycle is 1-2-3-1. Edge [2,3] is the last edge listed that completes the cycle.
```

### Example 2:
```
Input: edges = [[1,2],[2,3],[3,4],[1,4],[1,5]]
Output: [1,4]
Explanation: Edges 1-2, 2-3, 3-4, 1-4 form a cycle; [1,4] is the last edge in the input that creates it.
```

---

## Approach/Intuition

- Process edges **in order**, using Union-Find. For each edge `(u, v)`:
  - If `u` and `v` are already in the same set (same root), adding this edge would create a cycle — this is the **redundant** edge (since we process in input order, the first such edge we find, processing left to right, is guaranteed to be the *last* one needed to complete the cycle, satisfying the "return the one that occurs last" requirement).
  - Otherwise, union their sets (this edge is a legitimate tree edge).
- Return the first edge encountered that connects two already-unified nodes.

**Key Insight:** Since exactly one edge creates the single cycle, and we're told to return the one occurring last in the input if there are multiple valid answers, simply processing edges in their given order and returning the first edge that connects an already-connected pair automatically satisfies this "last occurring" requirement — no need for any special tie-breaking logic.

---

## Algorithm Steps

1. Initialize a Union-Find structure with `n + 1` elements (1-indexed).
2. For each edge `(u, v)` in `edges`, in order:
   - If `find(u) == find(v)`, this edge is redundant — return it immediately.
   - Otherwise, union `u` and `v`.
3. (Unreachable in valid input, since a redundant edge is guaranteed to exist.)

---

## Java Solution

```java
class Solution {
    private int[] parent;

    public int[] findRedundantConnection(int[][] edges) {
        int n = edges.length;
        parent = new int[n + 1]; // nodes are 1-indexed
        for (int i = 0; i <= n; i++) {
            parent[i] = i;
        }

        for (int[] edge : edges) {
            int u = edge[0], v = edge[1];
            int rootU = find(u);
            int rootV = find(v);

            if (rootU == rootV) {
                // This edge connects two already-connected nodes => creates the cycle
                return edge;
            }

            parent[rootU] = rootV; // union
        }

        return new int[0]; // unreachable given problem guarantees
    }

    private int find(int x) {
        if (parent[x] != x) {
            parent[x] = find(parent[x]); // path compression
        }
        return parent[x];
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n * α(n))
- n edges processed, each requiring near-constant-time union/find operations (amortized, thanks to path compression).

**Space Complexity:** O(n)
- The `parent[]` array.

---

## Additional Notes

- **Edge Cases:**
  - The redundant edge is the very first one that closes a small cycle early in the list.
  - Multiple edges *could* be removed to break the cycle in a general cyclic graph, but this problem guarantees exactly one cycle from exactly one extra edge, simplifying the search.
  - Self-loops are excluded per constraints (`a_i != b_i`).
- **Common Mistakes:**
  - Using DFS/BFS cycle detection and returning an arbitrary edge from the cycle instead of specifically the last one in input order — Union-Find's incremental processing naturally gives the correct edge without extra bookkeeping.
  - Forgetting to path-compress in `find`, which is fine for correctness but slower for large inputs.
  - Off-by-one with 1-indexed node labels (`parent` array should be sized `n + 1`, not `n`).
- **Alternative Approaches:**
  - **DFS-based cycle detection:** Build the graph incrementally and, for each new edge, check via DFS if the two endpoints are already connected before adding it — functionally similar to Union-Find but with higher per-query cost (O(V) per check instead of near O(1)).
