# Critical Connections in a Network

## Problem Description

There are `n` servers numbered `0` to `n-1` connected by `connections`, where `connections[i] = [a, b]` represents a connection between server `a` and server `b`. A **critical connection** is a connection that, if removed, would make some server unable to reach some other server (i.e., it disconnects the network). Return all critical connections.

**Constraints:**
- 1 <= n <= 10^5
- n-1 <= connections.length <= 10^5
- 0 <= a_i, b_i < n
- The graph is connected and has no repeated/self-loop connections

---

## Examples

### Example 1:
```
Input: n = 4, connections = [[0,1],[1,2],[2,0],[1,3]]
Output: [[1,3]]
Explanation: Removing [1,3] disconnects server 3 from the rest. The triangle 0-1-2 has redundant paths, so none of its edges are critical.
```

### Example 2:
```
Input: n = 2, connections = [[0,1]]
Output: [[0,1]]
Explanation: The only connection is critical — removing it disconnects the two servers.
```

---

## Approach/Intuition

- This problem is **exactly the "Bridges in a Graph" problem** in different wording: a "critical connection" is precisely a **bridge**. If removing an edge disconnects the graph, that edge is a bridge by definition.
- Apply Tarjan's bridge-finding algorithm directly: run a single DFS tracking `discoveryTime[]` and `lowLink[]` for each vertex. An edge `(u, v)` (where `v` is `u`'s DFS-tree child) is critical if `lowLink[v] > discoveryTime[u]` — meaning `v`'s subtree has no back edge reaching `u` or higher, so it depends entirely on this specific edge to stay connected.

**Key Insight:** Recognizing that "critical connection" is just a renamed "bridge" is the entire trick to this problem — no new algorithm is needed, just the direct application of Tarjan's bridge-finding technique to the given adjacency structure.

---

## Algorithm Steps

1. Build an adjacency list from `connections`.
2. Initialize `discoveryTime[]`, `lowLink[]`, `visited[]` arrays, a `timer`, and an empty result list.
3. Run `dfs(0, parent = -1)` (the graph is guaranteed connected, so starting from vertex 0 suffices):
   - Set `discoveryTime[u] = lowLink[u] = timer++`.
   - For each neighbor `v` (skip if it's the immediate parent):
     - If unvisited: recurse, then `lowLink[u] = min(lowLink[u], lowLink[v])`. If `lowLink[v] > discoveryTime[u]`, add `(u, v)` to the result (critical connection).
     - If visited (back edge): `lowLink[u] = min(lowLink[u], discoveryTime[v])`.
4. Return the result list.

---

## Java Solution

```java
class Solution {
    private List<List<Integer>> adj;
    private int[] discoveryTime, lowLink;
    private boolean[] visited;
    private int timer = 0;
    private List<List<Integer>> criticalConnections;

    public List<List<Integer>> criticalConnections(int n, List<List<Integer>> connections) {
        adj = new ArrayList<>();
        for (int i = 0; i < n; i++) {
            adj.add(new ArrayList<>());
        }
        for (List<Integer> conn : connections) {
            int a = conn.get(0), b = conn.get(1);
            adj.get(a).add(b);
            adj.get(b).add(a);
        }

        discoveryTime = new int[n];
        lowLink = new int[n];
        visited = new boolean[n];
        criticalConnections = new ArrayList<>();

        dfs(0, -1);

        return criticalConnections;
    }

    private void dfs(int u, int parent) {
        visited[u] = true;
        discoveryTime[u] = lowLink[u] = timer++;

        for (int v : adj.get(u)) {
            if (v == parent) {
                continue;
            }

            if (!visited[v]) {
                dfs(v, u);
                lowLink[u] = Math.min(lowLink[u], lowLink[v]);

                if (lowLink[v] > discoveryTime[u]) {
                    criticalConnections.add(Arrays.asList(u, v));
                }
            } else {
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
- Adjacency list O(V + E); `discoveryTime[]`, `lowLink[]`, `visited[]` arrays and recursion depth are all O(V).

---

## Additional Notes

- **Edge Cases:**
  - Tree structure (every connection is critical, since there are no redundant paths).
  - Graph containing a cycle covering all connections (no critical connections at all).
  - `n == 2` with a single connection (that connection is trivially critical).
  - Given the problem guarantees a connected graph, a single DFS call from vertex 0 always covers everything (no need to loop over unvisited starting points as in the general bridges problem).
- **Common Mistakes:**
  - Only checking `v == parent` when there could be multiple direct connections between the same pair of servers — most formulations of this exact problem guarantee no such duplicates, but it's worth double-checking constraints.
  - Deep recursion causing a stack overflow on very large inputs (n up to 10^5) — an iterative DFS with an explicit stack may be needed in practice for such large inputs in Java, since default stack depth can be a limiting factor.
  - Confusing this with the articulation points condition (`>=` instead of `>`) — critical connections are edges (bridges), which use strict `>`.
- **Alternative Approaches:**
  - **Removing each connection one at a time and checking connectivity via BFS/DFS:** O(E * (V + E)) — correct but far too slow for large inputs compared to the O(V + E) single-DFS Tarjan's approach.
