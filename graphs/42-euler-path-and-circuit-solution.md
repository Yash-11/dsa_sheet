# Euler Path and Circuit

## Problem Description

Given an undirected graph with `n` vertices and a list of edges, determine whether the graph has an **Euler Path** (a path that visits every edge exactly once) or an **Euler Circuit** (an Euler Path that starts and ends at the same vertex). If one exists, construct it.

**Constraints:**
- 1 <= n <= 1000
- 0 <= edges.length <= 10^5
- The graph may contain multiple edges between the same pair of vertices (multigraph)

---

## Examples

### Example 1:
```
Input: n = 4, edges = [[0,1],[1,2],[2,3],[3,0]]
Output: Euler Circuit exists: 0 -> 1 -> 2 -> 3 -> 0
Explanation: Every vertex has degree 2 (even), and the graph is connected, so an Euler Circuit exists and visits all 4 edges exactly once, returning to the start.
```

### Example 2:
```
Input: n = 3, edges = [[0,1],[1,2]]
Output: Euler Path exists: 0 -> 1 -> 2 (not a circuit, since 0 and 2 have odd degree)
Explanation: Exactly two vertices (0 and 2) have odd degree (1 each), which is the exact condition for an Euler Path (not circuit) to exist.
```

---

## Approach/Intuition

- **Existence conditions (undirected graph):**
  - **Euler Circuit** exists if and only if the graph is connected (ignoring isolated vertices with no edges) **and every vertex has an even degree**.
  - **Euler Path** (but not necessarily a circuit) exists if and only if the graph is connected and **exactly 0 or 2 vertices have odd degree**. If 0 vertices have odd degree, it's actually an Euler Circuit (a special case of an Euler Path). If exactly 2 have odd degree, the path must start at one of them and end at the other.
  - If more than 2 vertices have odd degree, **no** Euler Path exists.
- **Construction — Hierholzer's Algorithm:** Once existence is confirmed, build the actual path/circuit efficiently:
  - Start at a vertex with odd degree (for a path) or any vertex (for a circuit).
  - Follow edges, removing each used edge, until stuck (no more unused edges from the current vertex) — this traces out a closed sub-tour ending back where it can't proceed.
  - Whenever stuck, backtrack and splice in additional sub-tours found from vertices along the current path that still have unused edges, until all edges are used.

**Key Insight:** The degree-parity condition (0 or 2 odd-degree vertices) is a necessary *and* sufficient condition for Euler Path existence in a connected graph — a beautiful and classical result. Hierholzer's algorithm then constructs the actual path in O(E) by greedily consuming edges and backtracking to "splice in" any leftover unused edges, rather than trying to plan the whole route in advance.

---

## Algorithm Steps

**Existence check:**
1. Compute the degree of every vertex.
2. Count vertices with odd degree (`oddCount`).
3. If `oddCount == 0`, an Euler Circuit exists (start anywhere).
4. If `oddCount == 2`, an Euler Path exists (must start at one of the two odd-degree vertices).
5. If `oddCount > 2`, no Euler Path or Circuit exists.
6. (Also verify the graph is connected, ignoring isolated vertices with no edges.)

**Hierholzer's Algorithm (construction):**
1. Start at the appropriate vertex (an odd-degree vertex for a path, or any vertex for a circuit).
2. Use a stack-based iterative approach: push the start vertex. While the stack isn't empty, look at the top vertex; if it has an unused edge, traverse it (push the new vertex, remove/mark the edge as used); if not, pop it and add it to the final path (in reverse order, since we're back-filling).
3. Reverse the collected path to get the correct traversal order.

---

## Java Solution

```java
class Solution {
    private List<List<int[]>> adj; // adj.get(u) = list of [neighbor, edgeIndex]
    private boolean[] usedEdge;

    public List<Integer> findEulerPath(int n, int[][] edges) {
        adj = new ArrayList<>();
        for (int i = 0; i < n; i++) {
            adj.add(new ArrayList<>());
        }

        int[] degree = new int[n];
        for (int i = 0; i < edges.length; i++) {
            int u = edges[i][0], v = edges[i][1];
            adj.get(u).add(new int[]{v, i});
            adj.get(v).add(new int[]{u, i});
            degree[u]++;
            degree[v]++;
        }

        usedEdge = new boolean[edges.length];

        // Determine start vertex based on odd-degree count
        int oddCount = 0, start = 0;
        for (int i = 0; i < n; i++) {
            if (degree[i] % 2 == 1) {
                oddCount++;
                start = i; // an odd-degree vertex must be the start
            }
        }

        if (oddCount != 0 && oddCount != 2) {
            return new ArrayList<>(); // no Euler path/circuit exists
        }

        // Hierholzer's algorithm (iterative, using an explicit stack)
        Deque<Integer> stack = new ArrayDeque<>();
        List<Integer> path = new ArrayList<>();
        stack.push(start);

        while (!stack.isEmpty()) {
            int u = stack.peek();
            boolean advanced = false;

            while (!adj.get(u).isEmpty()) {
                int[] edge = adj.get(u).remove(adj.get(u).size() - 1);
                int v = edge[0], edgeId = edge[1];

                if (!usedEdge[edgeId]) {
                    usedEdge[edgeId] = true;
                    stack.push(v);
                    advanced = true;
                    break;
                }
            }

            if (!advanced) {
                path.add(stack.pop());
            }
        }

        Collections.reverse(path);

        // If not all edges were used, the graph wasn't connected (no valid Euler path)
        return path.size() == edges.length + 1 ? path : new ArrayList<>();
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(V + E)
- Computing degrees is O(E); Hierholzer's algorithm processes each edge exactly once (each edge is traversed and marked used a single time).

**Space Complexity:** O(V + E)
- Adjacency list storage O(V + E); the stack and path list are O(E) in the worst case.

---

## Additional Notes

- **Edge Cases:**
  - Disconnected graph with edges in multiple components (no Euler Path/Circuit possible even if degree parity looks fine within each component — must verify connectivity, or rely on the "all edges used" check at the end as an implicit connectivity verification).
  - Graph with isolated vertices (no edges) — these should be ignored when checking connectivity, since they don't participate in any path.
  - More than 2 odd-degree vertices (immediately return empty — no Euler Path/Circuit exists).
  - Multigraph with duplicate edges between the same pair (handled correctly since each edge is tracked individually via its index, not just by endpoint pair).
- **Common Mistakes:**
  - Using a plain adjacency list without tracking edge identity (just neighbor vertices), which fails on multigraphs (can't distinguish between multiple parallel edges).
  - Recursive Hierholzer's implementation causing stack overflow on graphs with many edges — the iterative, explicit-stack version (as shown) avoids this.
  - Forgetting to reverse the collected path at the end (Hierholzer's naturally builds the path in reverse via backtracking).
  - Not verifying that all edges were actually used in the final path (a mismatch indicates the graph wasn't fully connected, so no valid Euler Path/Circuit exists despite correct degree parity).
- **Alternative Approaches:**
  - **Fleury's Algorithm:** An older, more intuitive but much slower (O(E²)) approach that avoids "bridges" (unless no other choice) at each step to avoid prematurely disconnecting the remaining graph — Hierholzer's is strictly preferred in practice for its O(E) efficiency.
