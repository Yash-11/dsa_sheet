# Bipartite Graph Check

## Problem Description

Given an undirected graph with `n` vertices represented as an adjacency list `graph`, determine if the graph is **bipartite** — i.e., can its vertices be split into two disjoint sets such that every edge connects a vertex in one set to a vertex in the other (no edge connects two vertices within the same set).

**Constraints:**
- graph.length == n
- 1 <= n <= 100
- 0 <= graph[u].length < n
- graph[u] does not contain u, and has no duplicate values
- The graph is undirected: if v is in graph[u], then u is in graph[v]

---

## Examples

### Example 1:
```
Input: graph = [[1,2,3],[0,2],[0,1,3],[0,2]]
Output: false
Explanation: Vertices 0, 1, and 2 form a triangle (edges 0-1, 1-2, 2-0) — an odd-length cycle, which makes 2-coloring (and therefore bipartiteness) impossible.
```

### Example 2:
```
Input: graph = [[1,3],[0,2],[1,3],[0,2]]
Output: true
Explanation: Set A = {0, 2}, Set B = {1, 3}. Every edge connects a vertex in A to one in B.
```

---

## Approach/Intuition

- A graph is bipartite **if and only if it contains no odd-length cycle**. The standard way to check this is via **2-coloring**: try to color every vertex with one of two colors such that no edge connects two same-colored vertices.
- Use BFS or DFS starting from each unvisited vertex (to handle disconnected components): assign the starting vertex a color, then for each neighbor, assign the **opposite** color. If a neighbor is already colored and matches the current vertex's color, the graph is **not** bipartite.
- If coloring succeeds for the entire graph (all components), the graph is bipartite.

**Key Insight:** Attempting a greedy 2-coloring via BFS/DFS is both a constructive proof of bipartiteness (if it succeeds) and a natural detector of odd cycles (it fails exactly when a conflict arises, which happens precisely when an odd cycle forces two same-colored vertices to be adjacent).

---

## Algorithm Steps

1. Create a `color[]` array initialized to `0` (uncolored) for all vertices; colors will be `1` or `-1`.
2. For each unvisited (uncolored) vertex, start a BFS/DFS:
   - Assign the starting vertex color `1`.
   - For each neighbor of the current vertex:
     - If uncolored, assign it the opposite color and continue exploring from it.
     - If already colored the **same** as the current vertex, return `false` immediately (conflict found).
3. If no conflicts are found after processing all components, return `true`.

---

## Java Solution

```java
class Solution {
    public boolean isBipartite(int[][] graph) {
        int n = graph.length;
        int[] color = new int[n]; // 0 = uncolored, 1 or -1 = the two colors

        for (int i = 0; i < n; i++) {
            if (color[i] == 0) {
                if (!bfsColor(graph, color, i)) {
                    return false;
                }
            }
        }

        return true;
    }

    private boolean bfsColor(int[][] graph, int[] color, int start) {
        Queue<Integer> queue = new LinkedList<>();
        queue.offer(start);
        color[start] = 1;

        while (!queue.isEmpty()) {
            int node = queue.poll();

            for (int neighbor : graph[node]) {
                if (color[neighbor] == 0) {
                    // Assign the opposite color and continue exploring
                    color[neighbor] = -color[node];
                    queue.offer(neighbor);
                } else if (color[neighbor] == color[node]) {
                    // Same color as an adjacent vertex => conflict, not bipartite
                    return false;
                }
            }
        }

        return true;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(V + E)
- Each vertex is colored and enqueued once; each edge is examined a constant number of times across BFS traversal of all components.

**Space Complexity:** O(V)
- The `color[]` array and BFS queue.

---

## Additional Notes

- **Edge Cases:**
  - Disconnected graph (must check every component separately, since bipartiteness is a per-component property in principle, though the whole graph is only bipartite if *all* components are).
  - Graph with no edges at all (trivially bipartite — every vertex can go in either set).
  - Single vertex with no edges (trivially bipartite).
  - Odd cycle (e.g., a triangle: 0-1, 1-2, 2-0) — correctly detected as not bipartite.
  - Even cycle (e.g., a 4-cycle) — correctly detected as bipartite.
- **Common Mistakes:**
  - Only checking connectivity from vertex 0 and missing other disconnected components that might contain an odd cycle.
  - Using a single boolean instead of two distinct color values, making it harder to correctly propagate "opposite" coloring.
  - Not handling the "already colored" case correctly — must compare colors, not just check if a neighbor has been visited.
- **Alternative Approaches:**
  - **DFS-based 2-coloring:** Functionally identical to the BFS approach, just using recursion instead of a queue — same time/space complexity, a matter of preference.
  - **Union-Find:** For each vertex, union all its neighbors together (since they must all be the *same* color as each other, being on the opposite side from the vertex) — if a vertex ever ends up unioned with one of its own neighbors, the graph isn't bipartite. A less common but valid technique.
