# Floyd-Warshall Algorithm

## Problem Description

Given a weighted directed graph with `V` vertices represented as an adjacency matrix (edge weights may be negative, but no negative cycles), compute the shortest distances between **every pair** of vertices.

**Constraints:**
- 1 <= V <= 400
- Edge weights can be negative (no negative cycles)
- `dist[i][j] = infinity` if there's no direct edge from `i` to `j` (and `dist[i][i] = 0`)

---

## Examples

### Example 1:
```
Input: V = 4, dist = [
  [0, 5, INF, 10],
  [INF, 0, 3, INF],
  [INF, INF, 0, 1],
  [INF, INF, INF, 0]
]
Output: [
  [0, 5, 8, 9],
  [INF, 0, 3, 4],
  [INF, INF, 0, 1],
  [INF, INF, INF, 0]
]
Explanation: dist[0][3] improves from 10 (direct) to 9 via 0->1->2->3 (5+3+1=9).
```

### Example 2:
```
Input: V = 2, dist = [[0, 3],[INF, 0]]
Output: [[0, 3],[INF, 0]]
Explanation: No intermediate vertex can improve any existing distance.
```

---

## Approach/Intuition

- Floyd-Warshall solves the **all-pairs shortest path** problem using dynamic programming: it considers, one at a time, whether each vertex `k` can serve as an **intermediate** stop on the path between every pair `(i, j)`.
- The core recurrence: `dist[i][j] = min(dist[i][j], dist[i][k] + dist[k][j])` — "is going through `k` shorter than the current best known path from `i` to `j`?"
- By iterating `k` over all vertices as the *outermost* loop, and updating the full `dist` matrix after considering each `k`, the algorithm guarantees that by the time `k` reaches its last value, every possible combination of intermediate vertices has been considered, yielding true shortest paths for all pairs.

**Key Insight:** The order of loops matters critically: `k` **must** be the outermost loop. This ensures that when computing `dist[i][j]` using intermediate vertex `k`, the values `dist[i][k]` and `dist[k][j]` already reflect all *previously considered* intermediates (`0` to `k-1`), which is exactly the DP invariant the algorithm relies on.

---

## Algorithm Steps

1. Initialize `dist[][]` as the given adjacency matrix (or `infinity` where there's no direct edge, `0` on the diagonal).
2. For `k` from 0 to V-1 (each vertex considered as a potential intermediate):
   - For `i` from 0 to V-1:
     - For `j` from 0 to V-1:
       - If `dist[i][k] + dist[k][j] < dist[i][j]`, update `dist[i][j] = dist[i][k] + dist[k][j]`.
3. (Optional) Detect negative cycles: if any `dist[i][i] < 0` after processing, a negative cycle exists.
4. Return the final `dist[][]` matrix.

---

## Java Solution

```java
class Solution {
    private static final int INF = Integer.MAX_VALUE / 2; // avoid overflow when adding

    public int[][] floydWarshall(int[][] dist) {
        int V = dist.length;

        // Consider each vertex k as a potential intermediate stop
        for (int k = 0; k < V; k++) {
            for (int i = 0; i < V; i++) {
                for (int j = 0; j < V; j++) {
                    if (dist[i][k] + dist[k][j] < dist[i][j]) {
                        dist[i][j] = dist[i][k] + dist[k][j];
                    }
                }
            }
        }

        return dist;
    }

    // Optional: detect a negative cycle after running the main algorithm
    public boolean hasNegativeCycle(int[][] dist) {
        for (int i = 0; i < dist.length; i++) {
            if (dist[i][i] < 0) {
                return true;
            }
        }
        return false;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(V³)
- Three nested loops, each running V times.

**Space Complexity:** O(V²)
- The distance matrix itself; the algorithm can update it in place (no extra matrix needed).

---

## Additional Notes

- **Edge Cases:**
  - Disconnected pairs of vertices (their distance remains `infinity`).
  - Negative edge weights without a negative cycle (handled correctly).
  - Negative cycle present (detected via `dist[i][i] < 0` after the main loops; shortest paths through/near the cycle are otherwise undefined).
  - Single vertex graph (`V = 1`, trivial `dist = [[0]]`).
- **Common Mistakes:**
  - Placing `k` as an inner loop instead of the outermost loop — this breaks the DP invariant and produces incorrect results.
  - Using `Integer.MAX_VALUE` directly for infinity without accounting for overflow when adding two "infinity" values (`dist[i][k] + dist[k][j]` can overflow); use a large-but-safe constant like `Integer.MAX_VALUE / 2` instead.
  - Forgetting to initialize `dist[i][i] = 0` for all vertices before running the algorithm.
- **Alternative Approaches:**
  - **Running Dijkstra's algorithm from every vertex:** O(V * (V+E) log V) — often faster than Floyd-Warshall for sparse graphs with non-negative weights, but doesn't handle negative weights.
  - **Running Bellman-Ford from every vertex:** O(V² * E) — handles negative weights like Floyd-Warshall but is typically slower for dense graphs; Floyd-Warshall's O(V³) is usually preferable when E is close to V².
