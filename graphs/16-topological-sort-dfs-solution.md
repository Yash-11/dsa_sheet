# Topological Sort (DFS)

## Problem Description

Given a Directed Acyclic Graph (DAG) with `V` vertices and a list of directed edges, return a valid topological ordering of its vertices using a DFS-based approach — an ordering such that for every directed edge `u -> v`, `u` comes before `v` in the ordering.

**Constraints:**
- 1 <= V <= 10^5
- 0 <= edges.length <= 10^5
- The graph is guaranteed to be a DAG (no cycle)

---

## Examples

### Example 1:
```
Input: V = 6, edges = [[5,2],[5,0],[4,0],[4,1],[2,3],[3,1]]
Output: [5,4,2,3,1,0] (one valid ordering among several)
Explanation: Every edge u->v has u appearing before v in the output.
```

### Example 2:
```
Input: V = 3, edges = [[0,1],[1,2]]
Output: [0,1,2]
Explanation: A simple chain has exactly one valid topological order.
```

---

## Approach/Intuition

- The DFS-based approach relies on a key property: if we run DFS from a node and only mark it "finished" **after** all of its descendants have been fully explored, then finishing order is the **reverse** of a valid topological order.
- Intuitively: a node can only be marked finished once everything reachable from it (all its "must come after" dependents) has already been finished and pushed. So the last node to finish is a node with no outgoing dependencies (safe to be last), and the first to finish should end up last in the topological order.
- Push each node onto a stack right after finishing its DFS (post-order). At the end, popping the stack from top to bottom gives a valid topological order.

**Key Insight:** DFS post-order (the order in which recursive calls *return*, not the order they're first visited) naturally produces the reverse of a topological order — a subtle but standard graph theory result: in a DAG, for every edge `u -> v`, `finishTime(u) > finishTime(v)`.

---

## Algorithm Steps

1. Build an adjacency list from the edges.
2. Create a `visited[]` boolean array and a `Deque<Integer>` (used as a stack) for the result.
3. For each unvisited vertex, call `dfs(vertex)`:
   - Mark it visited.
   - Recurse into all unvisited neighbors.
   - After all neighbors are processed (post-order), push the vertex onto the stack.
4. After processing all vertices, pop the stack repeatedly to build the final topological order (stack top = first in the order).

---

## Java Solution

```java
class Solution {
    public int[] topologicalSort(int V, int[][] edges) {
        List<List<Integer>> adj = new ArrayList<>();
        for (int i = 0; i < V; i++) {
            adj.add(new ArrayList<>());
        }
        for (int[] edge : edges) {
            adj.get(edge[0]).add(edge[1]);
        }

        boolean[] visited = new boolean[V];
        Deque<Integer> stack = new ArrayDeque<>();

        for (int i = 0; i < V; i++) {
            if (!visited[i]) {
                dfs(i, adj, visited, stack);
            }
        }

        int[] result = new int[V];
        int index = 0;
        while (!stack.isEmpty()) {
            result[index++] = stack.pop();
        }

        return result;
    }

    private void dfs(int node, List<List<Integer>> adj, boolean[] visited, Deque<Integer> stack) {
        visited[node] = true;

        for (int neighbor : adj.get(node)) {
            if (!visited[neighbor]) {
                dfs(neighbor, adj, visited, stack);
            }
        }

        // Post-order: push only after all descendants are fully processed
        stack.push(node);
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(V + E)
- Every vertex and edge is visited a constant number of times across all DFS calls.

**Space Complexity:** O(V + E)
- Adjacency list O(V + E); the `visited` array, stack, and recursion depth are all O(V).

---

## Additional Notes

- **Edge Cases:**
  - Disconnected DAG components (loop over all vertices as potential DFS starting points).
  - Graph with no edges (any order is valid; DFS just visits each isolated node).
  - Single vertex, no edges.
- **Common Mistakes:**
  - Pushing a node onto the stack **before** recursing into its neighbors instead of after (pre-order instead of post-order) — this produces an incorrect order.
  - Forgetting that this technique assumes the graph is already a DAG; running it on a cyclic graph produces a meaningless/invalid "order" without detecting the cycle (use `inStack` cycle detection first if the input isn't guaranteed acyclic).
  - Not handling disconnected components by iterating over all vertices.
- **Alternative Approaches:**
  - **Kahn's Algorithm (BFS-based):** Repeatedly process in-degree-0 nodes — often preferred because it naturally detects cycles as a side effect (if not all nodes get processed) without needing a separate `inStack` check.
