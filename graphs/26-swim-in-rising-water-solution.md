# Swim in Rising Water

## Problem Description

You are given an `n x n` grid `grid` where `grid[i][j]` represents the elevation at that cell. Rain starts at time `0`, and the water level rises to time `t` at time `t`. You can swim from one cell to an adjacent (4-directional) cell if and only if the elevation of **both** cells is at most the current water level `t`. Starting at `(0, 0)`, find the minimum time `t` such that you can reach `(n-1, n-1)`.

**Constraints:**
- n == grid.length == grid[i].length
- 1 <= n <= 50
- 0 <= grid[i][j] < n²
- Each value in `grid` is unique

---

## Examples

### Example 1:
```
Input: grid = [[0,2],[1,3]]
Output: 3
Explanation: At time 3, all cells have elevation <= 3, so we can swim from (0,0) to (1,1) via (1,0) or (0,1).
```

### Example 2:
```
Input: grid = [[0,1,2,3,4],[24,23,22,21,5],[12,13,14,15,16],[11,17,18,19,20],[10,9,8,7,6]]
Output: 16
Explanation: The path that minimizes the maximum elevation encountered reaches a max of 16.
```

---

## Approach/Intuition

- This problem is structurally identical to **"Path With Minimum Effort"**: we need to find a path from start to end that minimizes the **maximum** value encountered along the way (here, the maximum elevation, which determines the minimum time `t` needed).
- Use a modified Dijkstra's algorithm: instead of summing edge weights, track `maxElevation[cell]` = the minimum possible "highest elevation encountered so far" to reach that cell. When relaxing to a neighbor, the candidate value is `max(currentMax, elevation[neighbor])`.
- A min-heap keyed by this running max ensures we always expand the path currently requiring the least water level next, guaranteeing the first time we pop the destination, that's the answer.

**Key Insight:** The answer is the minimum, over all possible paths from start to end, of the **maximum elevation** along that path — exactly the same "minimax path" structure as Path With Minimum Effort, just with elevation directly as the value instead of a height *difference*.

---

## Algorithm Steps

1. Create a `minTime[][]` matrix initialized to `infinity`, except `minTime[0][0] = grid[0][0]`.
2. Initialize a min-heap with `(grid[0][0], 0, 0)` (time, row, col).
3. While the heap is non-empty:
   - Pop the cell with smallest running max-elevation. If it's the destination, return this value.
   - If stale (greater than recorded `minTime[r][c]`), skip.
   - For each of the 4 neighbors: compute `candidate = max(currentValue, grid[nr][nc])`. If `candidate < minTime[nr][nc]`, update and push.
4. Return `minTime[n-1][n-1]`.

---

## Java Solution

```java
class Solution {
    public int swimInWater(int[][] grid) {
        int n = grid.length;
        int[][] minTime = new int[n][n];
        for (int[] row : minTime) {
            Arrays.fill(row, Integer.MAX_VALUE);
        }
        minTime[0][0] = grid[0][0];

        // Min-heap ordered by the running maximum elevation: [maxElevation, row, col]
        PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[0] - b[0]);
        pq.offer(new int[]{grid[0][0], 0, 0});

        int[][] directions = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};

        while (!pq.isEmpty()) {
            int[] current = pq.poll();
            int curMax = current[0], r = current[1], c = current[2];

            if (r == n - 1 && c == n - 1) {
                return curMax;
            }

            if (curMax > minTime[r][c]) {
                continue; // stale entry
            }

            for (int[] dir : directions) {
                int nr = r + dir[0], nc = c + dir[1];

                if (nr >= 0 && nr < n && nc >= 0 && nc < n) {
                    int candidate = Math.max(curMax, grid[nr][nc]);

                    if (candidate < minTime[nr][nc]) {
                        minTime[nr][nc] = candidate;
                        pq.offer(new int[]{candidate, nr, nc});
                    }
                }
            }
        }

        return minTime[n - 1][n - 1];
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n² log n)
- Each of the n² cells can be pushed onto the heap multiple times (bounded by its 4 neighbors); heap operations are O(log(n²)) = O(log n).

**Space Complexity:** O(n²)
- The `minTime[][]` matrix and priority queue both scale with the grid size.

---

## Additional Notes

- **Edge Cases:**
  - Single cell grid (`n == 1`), answer is `grid[0][0]` immediately.
  - Start or end cell has the maximum elevation in the grid (the answer must be at least that value, since you can't avoid standing on the start/end cell).
  - Grid where the direct path is not optimal (a longer detour through lower elevations may minimize the maximum better than a direct high-elevation route).
- **Common Mistakes:**
  - Forgetting that both the source and destination cells' own elevations must be accounted for in the answer (the answer is never less than `max(grid[0][0], grid[n-1][n-1])`).
  - Using `+=` (summing elevations) instead of `max()` when relaxing — this solves a different problem entirely.
  - Not handling the `n == 1` edge case explicitly (though the general algorithm actually handles it correctly too, since the heap would immediately pop the start/destination).
- **Alternative Approaches:**
  - **Binary search + BFS/DFS:** Binary search on the candidate time `t`; for each `t`, check via BFS/DFS whether a path exists using only cells with elevation `<= t`. O(n² log(n²)).
  - **Union-Find (Kruskal's-style):** Process cells in increasing order of elevation, union each with its already-processed neighbors; the answer is the elevation at which start and end become connected — mirrors building a minimum spanning tree.
