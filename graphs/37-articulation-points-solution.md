# Articulation Points

## Problem Description

Given an undirected connected graph with `n` vertices and a list of edges, find all **articulation points** (also called cut vertices) — vertices that, if removed (along with all their incident edges), would increase the number of connected components.

**Constraints:**
- 1 <= n <= 10^5
- 0 <= edges.length <= 10^5
- The graph has no self-loops or duplicate edges

---

## Examples

### Example 1:
```
Input: n = 5, edges = [[0,1],[1,2],[2,0],[1,3],[3,4]]
Output: [1, 3]
Explanation: Removing vertex 1 disconnects {0,2} from {3,4}. Removing vertex 3 disconnects {4} from the rest.
```

### Example 2:
```
Input: n = 4, edges = [[0,1],[1,2],[2,3]]
Output: [1, 2]
Explanation: In a chain, every internal vertex is an articulation point (removing it splits the chain), but endpoints are not.
```

---

## Approach/Intuition

- This uses the same DFS + `discoveryTime`/`lowLink` machinery as **Bridges (Tarjan's Algorithm)**, but with a subtly different condition, and a special case for the DFS root.
- For a **non-root** vertex `u`: it's an articulation point if it has at least one DFS-tree child `v` such that `lowLink[v] >= discoveryTime[u]` (note: `>=`, not strictly `>` as with bridges) — meaning `v`'s subtree cannot reach back to `u`'s ancestors *or even to u's own discovery time level* without going through `u`.
- For the **root** of the DFS tree: it's an articulation point if and only if it has **two or more children** in the DFS tree (since removing the root would then separate those child subtrees from each other, as they'd have no other connection).

**Key Insight:** The condition differs from bridges by using `>=` instead of `>`, because a vertex `u` is critical even if `v`'s subtree can reach exactly back to `u` (but no further) — in that case, `u` is still required to hold that subtree together with the rest of the graph, even though the specific edge `(u,v)` might not itself be a bridge. The root's special case exists because a root has no "ancestor" to fall back on — its only means of connecting subtrees is through itself directly.

---

## Algorithm Steps

1. Build an adjacency list from the edges.
2. Initialize `discoveryTime[]`, `lowLink[]`, `visited[]` arrays, a `timer`, and a `Set<Integer>` for articulation points (using a set to avoid duplicates, since a vertex could satisfy the condition via multiple children).
3. For each unvisited vertex (as DFS root), run `dfs(vertex, parent = -1)`:
   - Set `discoveryTime[vertex] = lowLink[vertex] = timer++`.
   - Track `childCount = 0` for this DFS call.
   - For each neighbor:
     - If it's the parent, skip.
     - If unvisited: increment `childCount`, recurse, update `lowLink[vertex] = min(lowLink[vertex], lowLink[neighbor])`.
       - If `parent != -1` and `lowLink[neighbor] >= discoveryTime[vertex]`, mark `vertex` as an articulation point.
     - If visited (back edge): update `lowLink[vertex] = min(lowLink[vertex], discoveryTime[neighbor])`.
   - After processing all neighbors: if `parent == -1` (this is the DFS root) and `childCount >= 2`, mark `vertex` as an articulation point.
4. Return the set of articulation points.

---

## Java Solution

```java
class Solution {
    private List<List<Integer>> adj;
    private int[] discoveryTime, lowLink;
    private boolean[] visited;
    private int timer = 0;
    private Set<Integer> articulationPoints;

    public Set<Integer> findArticulationPoints(int n, int[][] edges) {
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
        articulationPoints = new HashSet<>();

        for (int i = 0; i < n; i++) {
            if (!visited[i]) {
                dfs(i, -1);
            }
        }

        return articulationPoints;
    }

    private void dfs(int u, int parent) {
        visited[u] = true;
        discoveryTime[u] = lowLink[u] = timer++;
        int childCount = 0;

        for (int v : adj.get(u)) {
            if (v == parent) {
                continue;
            }

            if (!visited[v]) {
                childCount++;
                dfs(v, u);
                lowLink[u] = Math.min(lowLink[u], lowLink[v]);

                // Non-root articulation point condition (note >=, unlike bridges)
                if (parent != -1 && lowLink[v] >= discoveryTime[u]) {
                    articulationPoints.add(u);
                }
            } else {
                lowLink[u] = Math.min(lowLink[u], discoveryTime[v]);
            }
        }

        // Root articulation point condition: two or more DFS-tree children
        if (parent == -1 && childCount >= 2) {
            articulationPoints.add(u);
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
  - DFS root with exactly one child (not an articulation point, since removing it wouldn't disconnect anything — the single subtree remains whole).
  - Disconnected graph (loop over all vertices as potential DFS roots, applying the root-specific rule independently to each component's root).
  - Graph that is a single cycle (no articulation points, since every vertex has an alternate path around the cycle).
  - Isolated vertex with no edges (trivially not an articulation point).
- **Common Mistakes:**
  - Using strict `>` instead of `>=` (the bridges condition) instead of the articulation-points condition — a very common mix-up between these two closely related algorithms.
  - Forgetting the special root-handling rule (root needs >= 2 children, not the general low-link condition, since it has no parent/ancestor to check against).
  - Not using a `Set` for the result, potentially adding the same articulation point multiple times if it qualifies via more than one child.
- **Alternative Approaches:**
  - **Removing each vertex one at a time and checking connectivity:** O(V * (V + E)) — correct but far too slow for large graphs compared to the O(V + E) single-DFS Tarjan's-style approach.
