# Kruskal's Algorithm

## Problem Description

Given a connected, undirected, weighted graph with `V` vertices and a list of edges, find the **Minimum Spanning Tree (MST)** — a subset of edges that connects all vertices with the minimum possible total edge weight, and contains no cycles.

**Constraints:**
- 1 <= V <= 10^5
- V-1 <= edges.length <= 10^5
- The graph is connected

---

## Examples

### Example 1:
```
Input: V = 4, edges = [[0,1,10],[0,2,6],[0,3,5],[1,3,15],[2,3,4]]
Output: MST total weight = 19, edges = [[2,3,4],[0,3,5],[0,1,10]]
Explanation: Selecting edges in increasing weight order, skipping any that would form a cycle, gives edges of weight 4, 5, 10 (total 19), connecting all 4 vertices.
```

### Example 2:
```
Input: V = 3, edges = [[0,1,1],[1,2,2],[0,2,3]]
Output: MST total weight = 3, edges = [[0,1,1],[1,2,2]]
Explanation: The two cheapest edges connect all 3 vertices without forming a cycle; the third edge would create one.
```

---

## Approach/Intuition

- Kruskal's Algorithm builds the MST **greedily by edge weight**: sort all edges in increasing order of weight, then process them one at a time, adding an edge to the MST **only if** it connects two currently-separate components (i.e., doesn't create a cycle).
- Use **Union-Find** to efficiently track which vertices are already connected: for each candidate edge `(u, v, w)`, check if `u` and `v` are already in the same set. If not, union them and include this edge in the MST (add `w` to the total cost); if they are, skip this edge (including it would form a cycle).
- Stop once `V - 1` edges have been added (a spanning tree over V vertices always has exactly V-1 edges).

**Key Insight:** Processing edges in increasing weight order and greedily accepting any edge that doesn't create a cycle is provably optimal (a consequence of the "cut property" of MSTs) — at every step, the cheapest edge that doesn't close a cycle is always safe to include in *some* minimum spanning tree.

---

## Algorithm Steps

1. Sort all edges by weight in ascending order.
2. Initialize a Union-Find structure with V elements.
3. Initialize `mstWeight = 0`, `edgesUsed = 0`, and an empty list for the MST edges.
4. For each edge `(u, v, w)` in sorted order:
   - If `find(u) != find(v)` (they're in different components):
     - Union them, add `w` to `mstWeight`, add the edge to the MST list, increment `edgesUsed`.
   - If `edgesUsed == V - 1`, stop early (MST is complete).
5. Return `mstWeight` (and/or the list of MST edges).

---

## Java Solution

```java
class Solution {
    private int[] parent;
    private int[] rank;

    public int kruskalMST(int V, int[][] edges) {
        // Sort edges by weight ascending
        Arrays.sort(edges, (a, b) -> a[2] - b[2]);

        parent = new int[V];
        rank = new int[V];
        for (int i = 0; i < V; i++) {
            parent[i] = i;
        }

        int mstWeight = 0;
        int edgesUsed = 0;

        for (int[] edge : edges) {
            int u = edge[0], v = edge[1], w = edge[2];
            int rootU = find(u);
            int rootV = find(v);

            if (rootU != rootV) {
                union(rootU, rootV);
                mstWeight += w;
                edgesUsed++;

                if (edgesUsed == V - 1) {
                    break; // MST complete
                }
            }
        }

        return mstWeight;
    }

    private int find(int x) {
        if (parent[x] != x) {
            parent[x] = find(parent[x]); // path compression
        }
        return parent[x];
    }

    private void union(int rootA, int rootB) {
        if (rank[rootA] < rank[rootB]) {
            parent[rootA] = rootB;
        } else if (rank[rootA] > rank[rootB]) {
            parent[rootB] = rootA;
        } else {
            parent[rootB] = rootA;
            rank[rootA]++;
        }
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(E log E)
- Dominated by sorting the edges (O(E log E)); the subsequent Union-Find operations are O(E * α(V)), effectively near-linear.

**Space Complexity:** O(V + E)
- `parent[]` and `rank[]` arrays are O(V); storing/sorting the edge list is O(E).

---

## Additional Notes

- **Edge Cases:**
  - Graph already a tree (exactly V-1 edges, no cycles) — all edges get included.
  - Disconnected graph — Kruskal's as written finds the **Minimum Spanning Forest** instead (one tree per connected component), since it simply stops adding edges once no more can be added without a cycle, which may happen before `edgesUsed == V - 1` if the graph isn't connected.
  - Duplicate edge weights (ties are broken arbitrarily by the sort; any valid MST may be produced, and multiple MSTs can have the same minimum total weight).
- **Common Mistakes:**
  - Forgetting to sort edges by weight first — Kruskal's greedy correctness depends entirely on processing edges in increasing weight order.
  - Not using Union-Find for cycle detection (or using a slower O(V) DFS/BFS check per edge instead), which works but is much slower for large graphs.
  - Not stopping early once `V - 1` edges are used — harmless for correctness but wastes time scanning remaining edges unnecessarily.
- **Alternative Approaches:**
  - **Prim's Algorithm:** Grows the MST from a single starting vertex outward using a priority queue, adding the cheapest edge that connects the growing tree to a new vertex — often preferred for dense graphs, while Kruskal's tends to be preferred for sparse graphs (since it's edge-list driven).
