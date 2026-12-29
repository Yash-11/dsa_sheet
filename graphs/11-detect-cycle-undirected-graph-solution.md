# Detect Cycle in Undirected Graph (BFS / DFS)

## Problem Description

Given an undirected graph with `V` vertices and a list of edges, determine whether the graph contains a cycle.

**Constraints:**
- 1 <= V <= 10^5
- 0 <= edges.length <= 10^5
- The graph may be disconnected (multiple components)

---

## Examples

### Example 1:
```
Input: V = 5, edges = [[0,1],[1,2],[2,3],[3,4],[4,0]]
Output: true
Explanation: The edges form a cycle: 0-1-2-3-4-0.
```

### Example 2:
```
Input: V = 4, edges = [[0,1],[1,2],[2,3]]
Output: false
Explanation: The edges form a simple path/tree with no cycle.
```

---

## Approach/Intuition

**DFS Approach:**
- In an undirected graph, a cycle exists if, during DFS, we reach a vertex that is already visited **and is not the immediate parent** we just came from (since the edge back to the parent is not a "real" cycle — it's just the edge we used to arrive).
- Track the parent of each DFS call; if we find a visited neighbor that isn't the parent, a cycle exists.

**BFS Approach:**
- Similarly, track the parent of each node when enqueuing. If BFS encounters an already-visited neighbor that isn't the parent of the current node, a cycle exists.

**Key Insight:** The "don't count the parent edge" rule is essential for undirected graphs — without it, every single edge would appear to form a trivial 2-node cycle (going back the way you came), which is not a real cycle.

---

## Algorithm Steps

**DFS:**
1. Build an adjacency list from the edge list.
2. For each unvisited vertex, run `dfs(vertex, parent = -1)`:
   - Mark vertex visited.
   - For each neighbor: if unvisited, recurse with `parent = vertex`; if visited and `neighbor != parent`, a cycle is found — return `true`.
3. If any component's DFS finds a cycle, return `true`; otherwise, after checking all components, return `false`.

**BFS:**
1. Build the adjacency list.
2. For each unvisited vertex, run BFS, tracking each node's parent.
3. When dequeuing a node and examining its neighbors: if a neighbor is visited and isn't the current node's parent, a cycle is found.

---

## Java Solution

```java
class Solution {
    public boolean hasCycle(int V, int[][] edges) {
        List<List<Integer>> adj = new ArrayList<>();
        for (int i = 0; i < V; i++) {
            adj.add(new ArrayList<>());
        }
        for (int[] edge : edges) {
            adj.get(edge[0]).add(edge[1]);
            adj.get(edge[1]).add(edge[0]); // undirected
        }

        boolean[] visited = new boolean[V];

        // Handle disconnected components
        for (int i = 0; i < V; i++) {
            if (!visited[i]) {
                if (dfs(i, -1, adj, visited)) {
                    return true;
                }
            }
        }

        return false;
    }

    private boolean dfs(int node, int parent, List<List<Integer>> adj, boolean[] visited) {
        visited[node] = true;

        for (int neighbor : adj.get(node)) {
            if (!visited[neighbor]) {
                if (dfs(neighbor, node, adj, visited)) {
                    return true;
                }
            } else if (neighbor != parent) {
                // Visited neighbor that isn't where we came from => cycle
                return true;
            }
        }

        return false;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(V + E)
- Every vertex and edge is visited a constant number of times across all DFS calls combined.

**Space Complexity:** O(V + E)
- Adjacency list storage is O(V + E); the `visited` array and recursion stack are O(V).

---

## Additional Notes

- **Edge Cases:**
  - Disconnected graph (must check every component, not just one DFS call from vertex 0).
  - Self-loop (an edge from a vertex to itself) — typically treated as a trivial cycle, though rare in standard problem constraints.
  - Graph with no edges (no cycle possible).
  - Multiple separate cycles across different components.
- **Common Mistakes:**
  - Forgetting to exclude the parent when checking for a "visited" neighbor, which incorrectly flags every edge as a cycle.
  - Not looping over all vertices to handle disconnected components — only checking from vertex 0 misses cycles in other components.
  - Using directed-graph cycle detection logic (recursion stack based) on an undirected graph, which is a different technique.
- **Alternative Approaches:**
  - **Union-Find (Disjoint Set Union):** For each edge `(u, v)`, if `u` and `v` are already in the same set (same root), adding this edge creates a cycle. Otherwise, union them. This is often the simplest and most efficient approach for undirected cycle detection, especially when processing edges is more natural than adjacency-list traversal.
