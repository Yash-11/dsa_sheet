# Min Cost to Connect All Points

## Problem Description

You are given an array `points` representing integer coordinates of points on a 2D plane, where `points[i] = [x_i, y_i]`. The cost of connecting two points is the **Manhattan distance** between them: `|x1 - x2| + |y1 - y2|`. Return the minimum cost to connect all points such that there is exactly one simple path between any two points.

**Constraints:**
- 1 <= points.length <= 1000
- -10^6 <= x_i, y_i <= 10^6
- All pairs `(x_i, y_i)` are distinct

---

## Examples

### Example 1:
```
Input: points = [[0,0],[2,2],[3,10],[5,2],[7,0]]
Output: 20
Explanation: Connecting the points with the minimum total Manhattan distance while forming a tree (no cycles) gives total cost 20.
```

### Example 2:
```
Input: points = [[3,12],[-2,5],[-4,1]]
Output: 18
Explanation: Connect (-4,1)-(-2,5) [distance 2+4=6] and (-2,5)-(3,12) [distance 5+7=12], total 18.
```

---

## Approach/Intuition

- "Connect all points with exactly one simple path between any two" is exactly the definition of a **spanning tree**, and we want the **minimum** total cost — this is a classic **Minimum Spanning Tree (MST)** problem, where the graph is *implicit*: every pair of points is a potential edge, weighted by their Manhattan distance.
- Since the graph is complete (all `n(n-1)/2` pairs are potential edges), building an explicit edge list and running Kruskal's would be O(n² log n) just from sorting — acceptable for `n <= 1000` (about 500,000 edges).
- Alternatively, **Prim's Algorithm** (using an O(n²) array-based approach, without a heap) is often preferred here: since the graph is dense (complete), Prim's O(V²) approach avoids the log factor and the overhead of an explicit edge list entirely.

**Key Insight:** Recognizing that "connect all points with minimum total cost, forming exactly one path between any two" is literally the MST definition is the key step. Since the implicit graph is complete (dense), the O(V²) array-based Prim's algorithm — rather than a heap-based version — is typically the most efficient fit, avoiding both the log factor of heaps and the memory cost of materializing O(n²) edges.

---

## Algorithm Steps

**Prim's (array-based, O(V²)) approach used here:**
1. Initialize `minDist[]` array (cost to connect each point to the growing tree), starting with `minDist[0] = 0` and all others `infinity`.
2. Initialize `visited[]` boolean array, all `false`.
3. Repeat `n` times:
   - Find the unvisited point with the smallest `minDist` value; mark it visited, add its `minDist` to the total cost.
   - For every other unvisited point, update its `minDist` if the Manhattan distance to the just-added point is smaller than its current `minDist`.
4. Return the total accumulated cost.

---

## Java Solution

```java
class Solution {
    public int minCostConnectPoints(int[][] points) {
        int n = points.length;
        int[] minDist = new int[n];
        boolean[] visited = new boolean[n];
        Arrays.fill(minDist, Integer.MAX_VALUE);
        minDist[0] = 0;

        int totalCost = 0;

        for (int i = 0; i < n; i++) {
            // Find the unvisited point with the smallest minDist
            int u = -1;
            for (int j = 0; j < n; j++) {
                if (!visited[j] && (u == -1 || minDist[j] < minDist[u])) {
                    u = j;
                }
            }

            visited[u] = true;
            totalCost += minDist[u];

            // Update minDist for all unvisited points based on distance to u
            for (int v = 0; v < n; v++) {
                if (!visited[v]) {
                    int dist = Math.abs(points[u][0] - points[v][0]) + Math.abs(points[u][1] - points[v][1]);
                    if (dist < minDist[v]) {
                        minDist[v] = dist;
                    }
                }
            }
        }

        return totalCost;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n²)
- The outer loop runs n times; each iteration scans all n points twice (once to find the minimum, once to update distances) — O(n²) total, appropriate given the implicit complete graph has O(n²) edges.

**Space Complexity:** O(n)
- The `minDist[]` and `visited[]` arrays.

---

## Additional Notes

- **Edge Cases:**
  - Single point (`n == 1`, answer is 0, nothing to connect).
  - Two points (answer is simply their Manhattan distance).
  - Points that are collinear or overlapping in one coordinate (doesn't affect correctness, just specific distance values).
- **Common Mistakes:**
  - Building an explicit O(n²) edge list and sorting it (Kruskal's) — works but is slower (O(n² log n)) and uses more memory than the direct array-based Prim's approach for this dense-graph scenario.
  - Using Euclidean distance instead of Manhattan distance (the problem specifically defines cost as Manhattan distance).
  - Using a heap-based Prim's (O(E log V) with E = O(n²)) — technically correct but with worse constants than the O(n²) array-based version for a complete graph.
- **Alternative Approaches:**
  - **Kruskal's Algorithm with Union-Find:** Generate all O(n²) edges, sort them, and greedily add non-cycle-forming edges — conceptually simpler to reason about but less efficient here due to sorting overhead on a dense graph.
  - **Heap-based Prim's:** More efficient for sparse graphs, but since this problem's implicit graph is complete (dense), it doesn't offer an advantage over the array-based version.
