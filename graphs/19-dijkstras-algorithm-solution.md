# Dijkstra's Algorithm

## Problem Description

Given a weighted graph with `V` vertices, a list of edges (with **non-negative** weights), and a source vertex, find the shortest distance from the source to every other vertex.

**Constraints:**
- 1 <= V <= 10^5
- 0 <= edges.length <= 2 * 10^5
- Edge weights are non-negative
- The graph may be directed or undirected

---

## Examples

### Example 1:
```
Input: V = 5, edges = [[0,1,2],[0,2,4],[1,2,1],[1,3,7],[2,4,3],[3,4,1]], source = 0
Output: distances = [0, 2, 3, 9, 6]
Explanation: Shortest path to vertex 2 is 0->1->2 (2+1=3), beating the direct edge 0->2 (4).
```

### Example 2:
```
Input: V = 3, edges = [[0,1,1],[1,2,1]], source = 0
Output: distances = [0, 1, 2]
Explanation: A simple chain — distances accumulate along the only path.
```

---

## Approach/Intuition

- Dijkstra's algorithm computes shortest paths using a **greedy** strategy: always expand the currently-closest unvisited vertex next, since (with non-negative weights) once a vertex's shortest distance is finalized, it can never be improved by a longer path later.
- Use a **min-heap (priority queue)** keyed by current best-known distance, so we always process the next-closest vertex efficiently instead of scanning all vertices each time.
- For each vertex popped from the heap (its distance is now finalized), relax all its outgoing edges: if going through this vertex offers a shorter path to a neighbor, update that neighbor's distance and push it into the heap.

**Key Insight:** The **non-negative weight assumption is essential** — it guarantees that once we pop a vertex with the smallest tentative distance, no future relaxation (through a longer, not-yet-processed path) could ever produce a shorter path to it. This greedy finalization is what makes Dijkstra correct and efficient; it breaks down entirely with negative weights (use Bellman-Ford instead).

---

## Algorithm Steps

1. Build a weighted adjacency list from the edges.
2. Initialize `dist[]` array with `infinity` for all vertices except `dist[source] = 0`.
3. Initialize a min-heap with `(0, source)` (distance, vertex).
4. While the heap is non-empty:
   - Pop the vertex `u` with smallest tentative distance.
   - If this distance is stale (greater than the already-recorded `dist[u]`), skip it (lazy deletion).
   - For each edge `u -> v` with weight `w`: if `dist[u] + w < dist[v]`, update `dist[v]` and push `(dist[v], v)` onto the heap.
5. Return `dist[]`.

---

## Java Solution

```java
class Solution {
    public int[] dijkstra(int V, int[][] edges, int source) {
        List<List<int[]>> adj = new ArrayList<>(); // adj.get(u) = list of [v, weight]
        for (int i = 0; i < V; i++) {
            adj.add(new ArrayList<>());
        }
        for (int[] edge : edges) {
            int u = edge[0], v = edge[1], w = edge[2];
            adj.get(u).add(new int[]{v, w});
            adj.get(v).add(new int[]{u, w}); // remove this line if the graph is directed
        }

        int[] dist = new int[V];
        Arrays.fill(dist, Integer.MAX_VALUE);
        dist[source] = 0;

        // Min-heap ordered by tentative distance
        PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[0] - b[0]);
        pq.offer(new int[]{0, source}); // [distance, vertex]

        while (!pq.isEmpty()) {
            int[] current = pq.poll();
            int d = current[0], u = current[1];

            // Lazy deletion: skip stale, already-improved-upon entries
            if (d > dist[u]) {
                continue;
            }

            for (int[] edge : adj.get(u)) {
                int v = edge[0], weight = edge[1];

                if (dist[u] + weight < dist[v]) {
                    dist[v] = dist[u] + weight;
                    pq.offer(new int[]{dist[v], v});
                }
            }
        }

        return dist;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O((V + E) log V)
- Each vertex can be pushed onto the heap multiple times (once per relaxation that improves its distance), and each push/pop is O(log V). With E edges causing at most O(E) relaxations/pushes, total time is O((V + E) log V).

**Space Complexity:** O(V + E)
- Adjacency list O(V + E); the `dist[]` array and priority queue are O(V) to O(E) in the worst case.

---

## Additional Notes

- **Edge Cases:**
  - Disconnected graph (unreachable vertices keep `dist = infinity`).
  - Source vertex with no outgoing edges (only `dist[source] = 0` is finalized).
  - Graph with a single vertex (trivial, `dist = [0]`).
  - Multiple edges between the same pair of vertices (the algorithm naturally picks the minimum via relaxation, no special handling needed).
- **Common Mistakes:**
  - Using Dijkstra on a graph with **negative edge weights** — produces incorrect results since the greedy finalization assumption breaks down (use Bellman-Ford instead).
  - Forgetting the lazy-deletion check (`if (d > dist[u]) continue;`), which can lead to redundant/incorrect processing of stale heap entries (though typically not incorrectness, it does waste time — and is essential if avoiding a separate `visited` set).
  - Using a plain array/linear scan to find the minimum instead of a heap for large graphs, degrading to O(V²) (acceptable for dense graphs, but suboptimal for sparse ones).
- **Alternative Approaches:**
  - **O(V²) array-based Dijkstra:** For dense graphs, simply scanning for the minimum unvisited distance each iteration (no heap) can be simpler and even faster in practice due to lower constant factors.
  - **Bellman-Ford:** Handles negative weights (but not negative cycles), at the cost of O(V * E) time instead of Dijkstra's near-linear performance.
  - **A\* Search:** An extension of Dijkstra using a heuristic to guide the search toward a specific target faster, when only one destination is needed.
