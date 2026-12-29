# Rotting Oranges

## Problem Description

You are given an `m x n` grid where each cell can have one of three values: `0` (empty), `1` (fresh orange), or `2` (rotten orange). Every minute, any fresh orange that is 4-directionally adjacent to a rotten orange becomes rotten. Return the minimum number of minutes that must elapse until no cell has a fresh orange. If this is impossible, return `-1`.

**Constraints:**
- m == grid.length, n == grid[i].length
- 1 <= m, n <= 10
- `grid[i][j]` is `0`, `1`, or `2`

---

## Examples

### Example 1:
```
Input: grid = [[2,1,1],[1,1,0],[0,1,1]]
Output: 4
Explanation: The rot spreads outward minute by minute until all fresh oranges are rotten, taking 4 minutes.
```

### Example 2:
```
Input: grid = [[2,1,1],[0,1,1],[1,0,1]]
Output: -1
Explanation: The orange at (2,0) is isolated by zeros and can never become rotten.
```

### Example 3:
```
Input: grid = [[0,2]]
Output: 0
Explanation: There are no fresh oranges at the start, so 0 minutes are needed.
```

---

## Approach/Intuition

- This is a classic **multi-source BFS** problem: rot spreads simultaneously from *all* currently rotten oranges each minute, not from just one source.
- Initialize a queue with the coordinates of every initially rotten orange (multiple sources), and count the total number of fresh oranges.
- Process the queue level by level (each level = one minute): for every rotten orange in the current level, rot its fresh neighbors, decrement the fresh count, and add them to the queue for the next level.
- Track the number of minutes (levels) processed. After BFS completes, if any fresh oranges remain, return `-1`; otherwise return the minute count.

**Key Insight:** BFS naturally processes nodes in order of distance from the sources. Since rot spreads outward simultaneously from every rotten orange, seeding the BFS queue with *all* rotten oranges at once (rather than running BFS separately from each) correctly models simultaneous spread, and the number of BFS levels equals the number of minutes elapsed.

---

## Algorithm Steps

1. Scan the grid: enqueue all coordinates of rotten oranges (`2`), and count all fresh oranges (`1`).
2. If there are no fresh oranges, return 0 immediately.
3. Initialize `minutes = 0`.
4. While the queue is non-empty and there are still fresh oranges:
   - Increment `minutes`.
   - For each orange currently in the queue (process one full level):
     - For each of its 4 neighbors that is fresh (`1`), rot it (`2`), decrement fresh count, and enqueue it.
5. If fresh count is still greater than 0 after BFS completes, return `-1`.
6. Otherwise, return `minutes`.

---

## Java Solution

```java
class Solution {
    public int orangesRotting(int[][] grid) {
        int rows = grid.length, cols = grid[0].length;
        Queue<int[]> queue = new LinkedList<>();
        int freshCount = 0;

        // Step 1: find all initially rotten oranges and count fresh ones
        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (grid[r][c] == 2) {
                    queue.offer(new int[]{r, c});
                } else if (grid[r][c] == 1) {
                    freshCount++;
                }
            }
        }

        if (freshCount == 0) {
            return 0;
        }

        int minutes = 0;
        int[][] directions = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};

        // Step 2: multi-source BFS, level by level (each level = one minute)
        while (!queue.isEmpty() && freshCount > 0) {
            minutes++;
            int size = queue.size();

            for (int i = 0; i < size; i++) {
                int[] cell = queue.poll();

                for (int[] dir : directions) {
                    int nr = cell[0] + dir[0];
                    int nc = cell[1] + dir[1];

                    if (nr >= 0 && nr < rows && nc >= 0 && nc < cols && grid[nr][nc] == 1) {
                        grid[nr][nc] = 2;
                        freshCount--;
                        queue.offer(new int[]{nr, nc});
                    }
                }
            }
        }

        return freshCount == 0 ? minutes : -1;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(m * n)
- Each cell is enqueued and processed at most once.

**Space Complexity:** O(m * n)
- The queue can hold up to all cells in the grid in the worst case.

---

## Additional Notes

- **Edge Cases:**
  - No fresh oranges at all (return 0 immediately).
  - No rotten oranges but fresh oranges exist (return -1, since nothing can spread).
  - Isolated fresh oranges that can never be reached (return -1).
  - Grid entirely empty (`0`s only, return 0).
- **Common Mistakes:**
  - Running BFS separately from each rotten orange instead of seeding all of them into the queue at once — this correctly models simultaneous spread but is easy to get wrong (e.g., re-counting minutes incorrectly).
  - Forgetting to check remaining `freshCount` after BFS ends to distinguish "all rotted" from "some unreachable."
  - Off-by-one in minute counting (incrementing `minutes` even when the queue starts empty of any level to process).
- **Alternative Approaches:**
  - **DFS from each rotten orange, tracking minimum time per cell:** Works but is less natural than BFS for shortest "simultaneous spread time" problems; BFS is the standard and cleanest fit here.
