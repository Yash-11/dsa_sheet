# Prim's Algorithm

## Problem Description

Given a connected, undirected, weighted graph with `V` vertices and a list of edges, find the total weight of the **Minimum Spanning Tree (MST)** using Prim's Algorithm, which grows the tree one vertex at a time starting from an arbitrary root.

**Constraints:**
- 1 <= V <= 10^5
- V-1 <= edges.length <= 10^5
- The graph is connected

---

## Examples

### Example 1:
```
Input: V = 4, edges = [[0,1,10],[0,2,6],[0,3,5],[1,3,15],[2,3,4]]
Output: MST total weight = 19
Explanation: Starting from vertex 0, greedily adding the cheapest edge that connects a new vertex to the growing tree: 0-3 (5), 3-2 (4), 0-1 (10) — total 19.
```

### Example 2:
```
Input: V = 3, edges = [[0,1,1],[1,2,2],[0,2,3]]
Output: MST total weight = 3
Explanation: Starting from vertex 0: add 0-1 (1), then 1-2 (2) — total 3.
```

---

## Approach/Intuition

- Prim's Algorithm grows the MST **vertex by vertex**, starting from an arbitrary root: maintain a "frontier" of edges connecting the current tree to vertices not yet included, and repeatedly add the **cheapest** such edge, expanding the tree to include the new vertex.
- Use a **min-heap** keyed by edge weight to always efficiently find the cheapest frontier edge. When a vertex is added to the tree, push all its edges to not-yet-included neighbors onto the heap.
- Track which vertices are already in the tree (visited) to avoid re-adding them or forming cycles; skip heap entries pointing to already-included vertices (lazy deletion, similar to Dijkstra's stale-entry handling).

**Key Insight:** Prim's is essentially "Dijkstra's algorithm with a different objective": instead of tracking shortest distance-from-source, it tracks the cheapest edge connecting each unvisited vertex to the growing tree. This structural similarity is why both algorithms share the same greedy-with-min-heap pattern.

---

## Algorithm Steps

1. Build a weighted adjacency list from the edges.
2. Initialize a `visited[]` boolean array (all `false`), and a min-heap with `(0, arbitraryStartVertex)` (weight, vertex).
3. Initialize `mstWeight = 0` and `verticesAdded = 0`.
4. While the heap is non-empty and `verticesAdded < V`:
   - Pop the cheapest edge `(weight, vertex)`.
   - If `vertex` is already visited, skip (stale/redundant entry).
   - Mark `vertex` visited, add `weight` to `mstWeight`, increment `verticesAdded`.
   - For each neighbor of `vertex` not yet visited, push `(edgeWeight, neighbor)` onto the heap.
5. Return `mstWeight`.

---

## Java Solution

```java
class Solution {
    public int primMST(int V, int[][] edges) {
        List<List<int[]>> adj = new ArrayList<>(); // adj.get(u) = list of [v, weight]
        for (int i = 0; i < V; i++) {
            adj.add(new ArrayList<>());
        }
        for (int[] edge : edges) {
            int u = edge[0], v = edge[1], w = edge[2];
            adj.get(u).add(new int[]{v, w});
            adj.get(v).add(new int[]{u, w});
        }

        boolean[] visited = new boolean[V];
        PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[0] - b[0]);
        pq.offer(new int[]{0, 0}); // start from vertex 0 with weight 0

        int mstWeight = 0;
        int verticesAdded = 0;

        while (!pq.isEmpty() && verticesAdded < V) {
            int[] current = pq.poll();
            int weight = current[0], vertex = current[1];

            if (visited[vertex]) {
                continue; // already in the tree, skip stale entry
            }

            visited[vertex] = true;
            mstWeight += weight;
            verticesAdded++;

            for (int[] edge : adj.get(vertex)) {
                int neighbor = edge[0], edgeWeight = edge[1];
                if (!visited[neighbor]) {
                    pq.offer(new int[]{edgeWeight, neighbor});
                }
            }
        }

        return mstWeight;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(E log E)
- Each edge can be pushed onto the heap at most once from each endpoint, giving O(E) pushes/pops, each O(log E).

**Space Complexity:** O(V + E)
- Adjacency list O(V + E); `visited[]` array O(V); heap can hold up to O(E) entries.

---

## Additional Notes

- **Edge Cases:**
  - Disconnected graph — Prim's as written only finds the MST of the component reachable from the starting vertex; `verticesAdded` will be less than V, and remaining vertices are simply never processed (would need to restart Prim's from an unvisited vertex to get a full spanning forest).
  - Single vertex graph (`V == 1`, MST weight is trivially 0, no edges needed).
  - Duplicate edges between the same pair of vertices with different weights (the heap naturally prioritizes the cheaper one; the more expensive one is simply skipped once the vertex is marked visited).
- **Common Mistakes:**
  - Forgetting the `visited` check before adding an edge's weight, which could double-count vertices or include cycles.
  - Not pushing edges for a vertex's *all* neighbors when it's added to the tree — must push before checking `visited` on push (checking on pop, i.e., lazy deletion, is fine and often simpler).
  - Confusing this with Dijkstra's algorithm — Prim's `weight` in the heap represents "cost of the edge connecting this vertex to the tree," not "cumulative distance from a source" as in Dijkstra.
- **Alternative Approaches:**
  - **Kruskal's Algorithm:** Sort all edges globally and use Union-Find to greedily accept non-cycle-forming edges — often simpler to reason about and preferred for sparse graphs, while Prim's (with a heap) tends to perform comparably or better on dense graphs.
  - **O(V²) array-based Prim's:** For dense graphs, using a simple array scan instead of a heap to find the minimum frontier edge each iteration can outperform the heap-based version due to lower constant factors.
