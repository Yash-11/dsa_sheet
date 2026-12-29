# Path With Minimum Effort

## Problem Description

You are given an `m x n` grid `heights`, where `heights[row][col]` represents the height of cell `(row, col)`. You start at `(0, 0)` and want to reach `(rows-1, cols-1)`, moving 4-directionally. The **effort** of a path is the maximum absolute difference in heights between two consecutive cells along that path. Return the minimum effort required to travel from the top-left to the bottom-right.

**Constraints:**
- rows == heights.length, columns == heights[i].length
- 1 <= rows, columns <= 100
- 1 <= heights[i][j] <= 10^6

---

## Examples

### Example 1:
```
Input: heights = [[1,2,2],[3,8,2],[5,3,5]]
Output: 2
Explanation: The route [1,3,5,3,5] has a maximum absolute difference of 2 in consecutive cells, and this is the minimum possible.
```

### Example 2:
```
Input: heights = [[1,2,3],[3,8,4],[5,3,5]]
Output: 1
Explanation: The route [1,2,3,4,5] has consecutive differences all <= 1.
```

---

## Approach/Intuition

- This is a **modified Dijkstra's algorithm** where instead of minimizing the *sum* of edge weights along a path, we minimize the *maximum* edge weight along the path.
- Treat each cell as a graph node, with edges to its 4 neighbors weighted by the absolute height difference. Define `effort[cell]` as the minimum possible "maximum edge weight" needed to reach that cell from the start.
- Use a min-heap keyed by current effort. When relaxing an edge to a neighbor, the new candidate effort is `max(currentEffort, |heightDiff|)` — not a sum — since the path's effort is defined by its single worst step, not the cumulative cost.

**Key Insight:** Dijkstra's greedy correctness generalizes beyond simple weight-summing: it works for any "monotonic" combination of edge weights along a path (like `max`), as long as adding more edges never *decreases* the combined value — which holds for `max` (adding an edge can only keep the max the same or increase it), just as it holds for `+` with non-negative weights.

---

## Algorithm Steps

1. Create an `effort[][]` matrix initialized to `infinity`, except `effort[0][0] = 0`.
2. Initialize a min-heap with `(0, 0, 0)` (effort, row, col).
3. While the heap is non-empty:
   - Pop the cell with the smallest effort. If it's the destination `(rows-1, cols-1)`, return its effort immediately.
   - If this popped effort is stale (greater than the already-recorded `effort[row][col]`), skip.
   - For each of the 4 neighbors: compute `newEffort = max(currentEffort, |heights[nr][nc] - heights[r][c]|)`. If `newEffort < effort[nr][nc]`, update and push.
4. Return `effort[rows-1][cols-1]` (guaranteed to be reachable in a fully connected grid).

---

## Java Solution

```java
class Solution {
    public int minimumEffortPath(int[][] heights) {
        int rows = heights.length, cols = heights[0].length;
        int[][] effort = new int[rows][cols];
        for (int[] row : effort) {
            Arrays.fill(row, Integer.MAX_VALUE);
        }
        effort[0][0] = 0;

        // Min-heap ordered by effort: [effort, row, col]
        PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[0] - b[0]);
        pq.offer(new int[]{0, 0, 0});

        int[][] directions = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};

        while (!pq.isEmpty()) {
            int[] current = pq.poll();
            int curEffort = current[0], r = current[1], c = current[2];

            if (r == rows - 1 && c == cols - 1) {
                return curEffort;
            }

            if (curEffort > effort[r][c]) {
                continue; // stale entry
            }

            for (int[] dir : directions) {
                int nr = r + dir[0], nc = c + dir[1];

                if (nr >= 0 && nr < rows && nc >= 0 && nc < cols) {
                    int diff = Math.abs(heights[nr][nc] - heights[r][c]);
                    int newEffort = Math.max(curEffort, diff);

                    if (newEffort < effort[nr][nc]) {
                        effort[nr][nc] = newEffort;
                        pq.offer(new int[]{newEffort, nr, nc});
                    }
                }
            }
        }

        return effort[rows - 1][cols - 1];
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(m * n * log(m * n))
- Each cell can be pushed onto the heap multiple times (bounded by its 4 neighbors' relaxations); heap operations are O(log(mn)).

**Space Complexity:** O(m * n)
- The `effort[][]` matrix and priority queue both scale with the grid size.

---

## Additional Notes

- **Edge Cases:**
  - Single cell grid (`rows == 1 && cols == 1`), effort is 0 immediately.
  - Flat grid (all same height), effort is 0.
  - Single row or single column grid (only one path exists).
- **Common Mistakes:**
  - Using `+=` (summing) instead of `max()` when relaxing — this solves a *different* problem (minimize total height change) rather than minimize the worst single step.
  - Forgetting to check for the destination early upon popping it from the heap (a valid optimization, though not strictly necessary since checking `effort[rows-1][cols-1]` at the end also works).
  - Not handling the stale-entry check, which could cause redundant (though not incorrect) processing.
- **Alternative Approaches:**
  - **Binary search + BFS/DFS:** Binary search on the answer (candidate max effort value), and for each candidate, check via BFS/DFS if a path exists using only edges with difference <= candidate. O(m*n*log(maxHeight)).
  - **Union-Find (Kruskal's-style):** Sort all edges by weight (height difference), and union cells in increasing order of edge weight until start and end are connected — the weight of the edge that connects them is the answer. This mirrors building a minimum spanning tree.
