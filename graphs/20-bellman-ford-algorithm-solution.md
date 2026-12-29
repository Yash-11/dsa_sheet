# Bellman-Ford Algorithm

## Problem Description

Given a weighted directed graph with `V` vertices, a list of edges (weights may be **negative**, but no negative cycle reachable from the source), and a source vertex, find the shortest distance from the source to every other vertex. If a negative cycle exists that's reachable from the source, detect and report it.

**Constraints:**
- 1 <= V <= 500
- 0 <= edges.length <= 10^4
- Edge weights can be negative
- The graph is directed

---

## Examples

### Example 1:
```
Input: V = 5, edges = [[0,1,-1],[0,2,4],[1,2,3],[1,3,2],[1,4,2],[3,2,5],[3,1,1],[4,3,-3]], source = 0
Output: distances = [0, -1, 2, -2, 1]
Explanation: Even with negative edges (e.g., 0->1 with weight -1), the algorithm correctly finds shortest paths since there's no negative cycle.
```

### Example 2:
```
Input: V = 3, edges = [[0,1,1],[1,2,-1],[2,0,-1]], source = 0
Output: "Negative cycle detected"
Explanation: The cycle 0->1->2->0 has total weight 1 + (-1) + (-1) = -1, a negative cycle, so shortest paths are undefined (can be made arbitrarily small by looping).
```

---

## Approach/Intuition

- Unlike Dijkstra, Bellman-Ford can handle **negative edge weights** correctly, because it doesn't rely on greedily finalizing the closest vertex — instead, it repeatedly relaxes **all** edges, allowing distance estimates to improve gradually over multiple passes.
- Key theorem: in a graph with no negative cycle, the shortest path between any two vertices uses at most `V - 1` edges. So relaxing all edges `V - 1` times guarantees that every shortest distance has been found (each pass can "extend" the finalized shortest-path prefix by one more edge).
- After `V - 1` passes, run **one more pass**: if any edge can still be relaxed (i.e., its distance would still decrease), that means a negative cycle exists reachable from the source (a valid shortest path would never need a `V`th edge in a cycle-free graph).

**Key Insight:** Bellman-Ford trades Dijkstra's speed for generality — by relaxing *all* edges repeatedly rather than greedily picking the next-closest vertex, it works correctly even with negative weights, and the extra `V`th pass elegantly detects negative cycles as a natural side effect.

---

## Algorithm Steps

1. Initialize `dist[]` with `infinity` for all vertices except `dist[source] = 0`.
2. Repeat `V - 1` times:
   - For each edge `(u, v, w)`: if `dist[u] != infinity` and `dist[u] + w < dist[v]`, update `dist[v] = dist[u] + w`.
3. Run one more pass over all edges: if any edge can still be relaxed, a negative cycle exists reachable from the source — report it.
4. Otherwise, return `dist[]` as the final shortest distances.

---

## Java Solution

```java
class Solution {
    public int[] bellmanFord(int V, int[][] edges, int source) {
        int[] dist = new int[V];
        Arrays.fill(dist, Integer.MAX_VALUE);
        dist[source] = 0;

        // Relax all edges V-1 times
        for (int i = 0; i < V - 1; i++) {
            for (int[] edge : edges) {
                int u = edge[0], v = edge[1], w = edge[2];

                if (dist[u] != Integer.MAX_VALUE && dist[u] + w < dist[v]) {
                    dist[v] = dist[u] + w;
                }
            }
        }

        // One more pass to detect negative cycles reachable from source
        for (int[] edge : edges) {
            int u = edge[0], v = edge[1], w = edge[2];

            if (dist[u] != Integer.MAX_VALUE && dist[u] + w < dist[v]) {
                throw new IllegalStateException("Graph contains a negative-weight cycle reachable from the source");
            }
        }

        return dist;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(V * E)
- V - 1 relaxation passes, each scanning all E edges, plus one final pass for cycle detection.

**Space Complexity:** O(V)
- Only the `dist[]` array is needed (edges are typically already given as a list, not requiring extra adjacency structure).

---

## Additional Notes

- **Edge Cases:**
  - Negative cycle unreachable from the source (should not be reported, since it doesn't affect any shortest path from `source`) — the algorithm handles this correctly because `dist[u]` stays `infinity` for vertices in an unreachable negative cycle, so the relaxation check `dist[u] != infinity` skips them.
  - Disconnected graph (unreachable vertices remain at `infinity`).
  - Graph with no negative weights at all (Bellman-Ford still works correctly, just slower than Dijkstra would be).
  - Single vertex graph (`V = 1`, zero relaxation passes needed, `dist = [0]`).
- **Common Mistakes:**
  - Forgetting the `dist[u] != infinity` guard before relaxing, which can cause integer overflow (`infinity + negative weight` might wrap around and appear smaller than the true infinity).
  - Running only `V` passes instead of `V - 1` relaxation passes plus 1 detection pass (off-by-one in loop bounds).
  - Reporting a negative cycle that exists in the graph but is **not reachable** from the source — the check should only flag cycles that actually affect distances from `source`.
- **Alternative Approaches:**
  - **SPFA (Shortest Path Faster Algorithm):** A queue-based optimization of Bellman-Ford that often runs faster in practice by only re-relaxing edges from vertices whose distance just improved, though worst-case complexity remains O(V * E).
  - **Dijkstra's Algorithm:** Much faster (O((V+E) log V)) but only correct for non-negative weights.
