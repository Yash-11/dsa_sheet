# Bridges in Graph (Tarjan's Algorithm)

## Problem Description

Given an undirected connected graph with `n` vertices and a list of edges, find all **bridges** — edges that, if removed, would increase the number of connected components (i.e., disconnect the graph).

**Constraints:**
- 1 <= n <= 10^5
- 0 <= edges.length <= 10^5
- The graph has no self-loops or duplicate edges

---

## Examples

### Example 1:
```
Input: n = 5, edges = [[0,1],[1,2],[2,0],[1,3],[3,4]]
Output: [[1,3],[3,4]]
Explanation: Removing [1,3] or [3,4] disconnects the graph. The triangle 0-1-2 has no bridges (removing any of its edges still leaves a path via the other two).
```

### Example 2:
```
Input: n = 4, edges = [[0,1],[1,2],[2,3]]
Output: [[0,1],[1,2],[2,3]]
Explanation: A simple chain — every edge is a bridge, since removing any one splits the chain into two pieces.
```

---

## Approach/Intuition

- A **bridge** is an edge whose removal disconnects part of the graph. The key insight: an edge `(u, v)` (where `v` is a DFS-tree child of `u`) is a bridge if and only if there's **no back edge** from `v`'s subtree to `u` or any ancestor of `u` — meaning `v`'s subtree has no alternate way to reach back up past this edge.
- Run a single DFS, tracking for each node its `discoveryTime[]` (when it was first visited) and `lowLink[]` (the smallest discovery time reachable from that node's subtree, including via one back edge).
- For each tree edge `(u, v)`: after fully exploring `v`'s subtree, if `lowLink[v] > discoveryTime[u]`, it means `v`'s subtree cannot reach `u` or any ancestor of `u` except through this specific edge — so `(u, v)` is a bridge.

**Key Insight:** `lowLink[v]` captures "the earliest-discovered node reachable from v's subtree, using at most one back edge." If this value is *strictly greater* than `u`'s own discovery time, the subtree rooted at `v` is entirely dependent on the edge `(u,v)` to stay connected to the rest of the graph — removing it would isolate that subtree.

---

## Algorithm Steps

1. Build an adjacency list from the edges.
2. Initialize `discoveryTime[]` and `lowLink[]` arrays (both `-1`/unvisited initially), a global `timer`, and an empty bridges list.
3. For each unvisited vertex, run `dfs(vertex, parent = -1)`:
   - Set `discoveryTime[vertex] = lowLink[vertex] = timer++`.
   - For each neighbor:
     - If it's the edge back to the immediate parent (and only used once, to handle multi-edges correctly if applicable), skip it.
     - If unvisited, recurse (`dfs(neighbor, vertex)`), then update `lowLink[vertex] = min(lowLink[vertex], lowLink[neighbor])`. If `lowLink[neighbor] > discoveryTime[vertex]`, record `(vertex, neighbor)` as a bridge.
     - If already visited (a back edge, not the parent), update `lowLink[vertex] = min(lowLink[vertex], discoveryTime[neighbor])`.
4. Return the list of bridges found.

---

## Java Solution

```java
class Solution {
    private List<List<Integer>> adj;
    private int[] discoveryTime, lowLink;
    private boolean[] visited;
    private int timer = 0;
    private List<int[]> bridges;

    public List<int[]> findBridges(int n, int[][] edges) {
        adj = new ArrayList<>();
        for (int i = 0; i < n; i++) {
            adj.add(new ArrayList<>());
        }
        for (int[] edge : edges) {
            adj.get(edge[0]).add(edge[1]);
            adj.get(edge[1]).add(edge[0]);
        }

        discoveryTime = new int[n];
        lowLink = new int[n];
        visited = new boolean[n];
        bridges = new ArrayList<>();

        for (int i = 0; i < n; i++) {
            if (!visited[i]) {
                dfs(i, -1);
            }
        }

        return bridges;
    }

    private void dfs(int u, int parent) {
        visited[u] = true;
        discoveryTime[u] = lowLink[u] = timer++;

        for (int v : adj.get(u)) {
            if (v == parent) {
                continue; // skip the edge back to the immediate parent
            }

            if (!visited[v]) {
                dfs(v, u);
                lowLink[u] = Math.min(lowLink[u], lowLink[v]);

                // No back edge from v's subtree reaches u or higher => bridge
                if (lowLink[v] > discoveryTime[u]) {
                    bridges.add(new int[]{u, v});
                }
            } else {
                // Back edge: update low-link using the neighbor's discovery time
                lowLink[u] = Math.min(lowLink[u], discoveryTime[v]);
            }
        }
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(V + E)
- A single DFS pass over the graph, visiting every vertex and edge a constant number of times.

**Space Complexity:** O(V + E)
- Adjacency list O(V + E); `discoveryTime[]`, `lowLink[]`, `visited[]` arrays and recursion stack are O(V).

---

## Additional Notes

- **Edge Cases:**
  - Disconnected graph (loop over all vertices as potential DFS starts, though this problem states the graph is connected).
  - Tree structure (every edge is a bridge, since there are no cycles to provide alternate paths).
  - Graph with a cycle covering all edges (no bridges at all, e.g., a single large cycle).
  - Multiple edges between the same pair of vertices (should NOT be treated as a bridge, since removing one still leaves the other — requires tracking edge identity, not just the parent vertex, if multi-edges are allowed).
- **Common Mistakes:**
  - Only checking `v == parent` to skip the parent edge — this incorrectly skips a legitimate back edge if there are multiple edges between the same two vertices (a common trap; typically handled by tracking edge indices instead of just the parent vertex, when multi-edges are possible).
  - Confusing `lowLink[v] > discoveryTime[u]` (bridge condition) with `lowLink[v] >= discoveryTime[u]` (which is instead the condition for finding **articulation points**, a related but different problem).
  - Forgetting to update `lowLink[u]` using `discoveryTime[v]` (not `lowLink[v]`) when encountering a back edge — using `lowLink[v]` there would be incorrect since `v` hasn't been fully processed yet in that case.
- **Alternative Approaches:**
  - **Removing each edge one at a time and checking connectivity:** O(E * (V + E)) — correct but far too slow for large graphs compared to the O(V + E) single-DFS Tarjan's approach.
