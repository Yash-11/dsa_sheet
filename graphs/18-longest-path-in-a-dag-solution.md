# Longest Path in a DAG

## Problem Description

Given a Directed Acyclic Graph (DAG) with `V` vertices and weighted directed edges, find the length of the longest path starting from a given source vertex (or the overall longest path in the graph, depending on the variant) to every other reachable vertex.

**Constraints:**
- 1 <= V <= 10^5
- 0 <= edges.length <= 10^5
- Edge weights can be positive, negative, or zero
- The graph is guaranteed to be a DAG (no cycle)

---

## Examples

### Example 1:
```
Input: V = 4, edges = [[0,1,5],[0,2,3],[1,3,6],[2,3,7]], source = 0
Output: distances = [0, 5, 3, 11]
Explanation: dist[3] compares path 0->1->3 (5+6=11) vs 0->2->3 (3+7=10) and keeps the larger, 11.
```

### Example 2:
```
Input: V = 4, edges = [[0,1,1],[0,2,2],[1,3,3],[2,3,1]], source = 0
Output: distances = [0, 1, 2, 4]
Explanation: Longest path to vertex 3 is 0->1->3 with total weight 1+3=4, beating 0->2->3 (2+1=3).
```

---

## Approach/Intuition

- The longest path problem is NP-hard in general graphs (due to potential cycles), but becomes tractable — solvable in **linear time** — specifically because the graph is a **DAG**.
- Compute a **topological order** of the graph first. Since every edge in a topological order goes from an earlier vertex to a later one, we can process vertices in this order and relax distances exactly once per vertex, guaranteeing all predecessors are already finalized before we compute a vertex's value.
- Initialize `dist[source] = 0` and all other distances to `-infinity` (since we want the longest path and unreachable vertices have no valid path). Process vertices in topological order: for each vertex `u`, for each edge `u -> v` with weight `w`, relax `dist[v] = max(dist[v], dist[u] + w)`.

**Key Insight:** Topological order guarantees that by the time we process vertex `u`, `dist[u]` is already final (no vertex processed later can improve it, since all of `u`'s predecessors — via edges into `u` — come before `u` in topological order and have already been relaxed). This is what makes single-pass relaxation correct, avoiding the need for repeated relaxation (unlike Bellman-Ford).

---

## Algorithm Steps

1. Build a weighted adjacency list from the edges.
2. Compute a topological order of all vertices (via DFS post-order + reversal, or Kahn's algorithm).
3. Initialize `dist[]` array: `dist[source] = 0`, all others `= -infinity`.
4. Process vertices in topological order:
   - For each vertex `u` (skip if `dist[u]` is still `-infinity`, meaning unreachable):
     - For each edge `u -> v` with weight `w`: if `dist[u] + w > dist[v]`, update `dist[v] = dist[u] + w`.
5. Return `dist[]` (vertices still at `-infinity` are unreachable from `source`).

---

## Java Solution

```java
class Solution {
    public int[] longestPath(int V, int[][] edges, int source) {
        List<List<int[]>> adj = new ArrayList<>(); // adj.get(u) = list of [v, weight]
        for (int i = 0; i < V; i++) {
            adj.add(new ArrayList<>());
        }
        for (int[] edge : edges) {
            adj.get(edge[0]).add(new int[]{edge[1], edge[2]});
        }

        // Step 1: topological sort via DFS
        boolean[] visited = new boolean[V];
        Deque<Integer> stack = new ArrayDeque<>();
        for (int i = 0; i < V; i++) {
            if (!visited[i]) {
                topoDFS(i, adj, visited, stack);
            }
        }

        // Step 2: initialize distances
        int[] dist = new int[V];
        Arrays.fill(dist, Integer.MIN_VALUE);
        dist[source] = 0;

        // Step 3: relax edges in topological order
        while (!stack.isEmpty()) {
            int u = stack.pop();

            if (dist[u] == Integer.MIN_VALUE) {
                continue; // unreachable from source
            }

            for (int[] edge : adj.get(u)) {
                int v = edge[0], weight = edge[1];
                if (dist[u] + weight > dist[v]) {
                    dist[v] = dist[u] + weight;
                }
            }
        }

        return dist;
    }

    private void topoDFS(int node, List<List<int[]>> adj, boolean[] visited, Deque<Integer> stack) {
        visited[node] = true;

        for (int[] edge : adj.get(node)) {
            int neighbor = edge[0];
            if (!visited[neighbor]) {
                topoDFS(neighbor, adj, visited, stack);
            }
        }

        stack.push(node);
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(V + E)
- Topological sort takes O(V + E); relaxing each edge exactly once during the single pass also takes O(E), for a total of O(V + E).

**Space Complexity:** O(V + E)
- Adjacency list storage O(V + E); `dist[]`, `visited[]`, and the topological stack are all O(V).

---

## Additional Notes

- **Edge Cases:**
  - Vertices unreachable from `source` (their `dist` remains `-infinity`/`Integer.MIN_VALUE`).
  - Negative edge weights (handled correctly since DAG relaxation doesn't rely on non-negativity like Dijkstra does).
  - Source vertex has no outgoing edges (its own distance is 0; nothing else gets updated from it).
  - Disconnected DAG components not reachable from `source`.
- **Common Mistakes:**
  - Using `min` instead of `max` during relaxation — this would compute the *shortest* path instead of the *longest* (a common copy-paste error when adapting DAG shortest-path code).
  - Not skipping vertices with `dist[u] == -infinity` before relaxing their outgoing edges, which could cause integer overflow or incorrect updates.
  - Attempting to run Dijkstra's algorithm for longest path — Dijkstra doesn't work for negative weights or for maximizing distance in general.
- **Alternative Approaches:**
  - **Negate edge weights and run DAG shortest-path relaxation:** Flip the sign of all weights, find the shortest path (using the same topological relaxation with `min`), then negate the result — mathematically equivalent to solving longest path directly with `max`.
