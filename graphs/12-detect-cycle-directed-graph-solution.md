# Detect Cycle in Directed Graph (DFS)

## Problem Description

Given a directed graph with `V` vertices and a list of directed edges, determine whether the graph contains a cycle.

**Constraints:**
- 1 <= V <= 10^5
- 0 <= edges.length <= 10^5
- The graph may be disconnected

---

## Examples

### Example 1:
```
Input: V = 4, edges = [[0,1],[1,2],[2,3],[3,1]]
Output: true
Explanation: 1 -> 2 -> 3 -> 1 forms a cycle.
```

### Example 2:
```
Input: V = 4, edges = [[0,1],[0,2],[1,3],[2,3]]
Output: false
Explanation: This is a DAG (Directed Acyclic Graph) — no cycle exists, even though vertex 3 has two incoming paths.
```

---

## Approach/Intuition

- Unlike undirected graphs, in a **directed** graph we can't simply check "is this neighbor already visited" — a node can be legitimately reached via two different paths without a cycle (see Example 2, where 3 is reached from both 1 and 2).
- Instead, track which nodes are in the **current DFS recursion path** (the "recursion stack" or "path" set). A cycle exists if and only if we encounter an edge to a node that is currently on this active path — that means we can walk from that node back to itself.
- Use two markers: `visited` (ever explored, across all DFS calls) to avoid redundant work, and `inRecursionStack` (currently on the active path) to detect back edges specifically.

**Key Insight:** A cycle in a directed graph corresponds exactly to a "back edge" — an edge pointing to an ancestor in the current DFS path. Checking global `visited` status alone is insufficient because a node can be visited via a non-cyclic cross edge; only membership in the *current* recursion stack indicates a true cycle.

---

## Algorithm Steps

1. Build an adjacency list from the directed edges.
2. Create `visited[]` and `inStack[]` boolean arrays, both size V.
3. For each unvisited vertex, run `dfs(vertex)`:
   - Mark `visited[vertex] = true` and `inStack[vertex] = true`.
   - For each neighbor:
     - If not visited, recurse; if the recursion returns `true` (cycle found), propagate `true`.
     - If visited **and** `inStack[neighbor]` is true, a cycle is found — return `true`.
   - Before returning from this call, set `inStack[vertex] = false` (backtrack: this node is no longer on the active path).
4. If any component's DFS finds a cycle, return `true`; otherwise return `false` after checking all vertices.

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
            adj.get(edge[0]).add(edge[1]); // directed: only one direction
        }

        boolean[] visited = new boolean[V];
        boolean[] inStack = new boolean[V];

        for (int i = 0; i < V; i++) {
            if (!visited[i]) {
                if (dfs(i, adj, visited, inStack)) {
                    return true;
                }
            }
        }

        return false;
    }

    private boolean dfs(int node, List<List<Integer>> adj, boolean[] visited, boolean[] inStack) {
        visited[node] = true;
        inStack[node] = true;

        for (int neighbor : adj.get(node)) {
            if (!visited[neighbor]) {
                if (dfs(neighbor, adj, visited, inStack)) {
                    return true;
                }
            } else if (inStack[neighbor]) {
                // Neighbor is on the current DFS path => back edge => cycle
                return true;
            }
        }

        inStack[node] = false; // Backtrack: leaving this node's path
        return false;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(V + E)
- Every vertex and edge is examined a constant number of times across all DFS calls.

**Space Complexity:** O(V)
- The `visited`, `inStack` arrays, and recursion stack depth are all O(V) (adjacency list storage is O(V + E)).

---

## Additional Notes

- **Edge Cases:**
  - Disconnected graph (must iterate over all vertices as DFS starting points).
  - Self-loop (an edge from a vertex to itself) — immediately detected as a cycle since the neighbor would be `inStack`.
  - DAG with a node having multiple incoming edges but no actual cycle (must not be flagged, which is exactly why `visited`-alone is insufficient).
- **Common Mistakes:**
  - Using only a `visited` array (as in undirected cycle detection) without tracking the recursion stack — this incorrectly flags DAGs with shared descendants as having cycles.
  - Forgetting to reset `inStack[node] = false` when backtracking, which would cause false positives for later DFS branches.
  - Not handling disconnected components (only starting DFS from vertex 0).
- **Alternative Approaches:**
  - **Kahn's Algorithm (BFS-based topological sort):** Repeatedly remove nodes with in-degree 0. If, at the end, not all nodes were removed, the graph has a cycle (the remaining nodes form one or more cycles). This is often preferred when a topological order is also needed.
  - **Coloring approach:** Equivalent to the `visited`/`inStack` technique, using three colors (white = unvisited, gray = in progress, black = fully processed) instead of two boolean arrays.
