# 01 Matrix (Nearest 0 for Each Cell)

## Problem Description

Given an `m x n` binary matrix `mat`, return the distance of the nearest `0` for each cell, where the distance between two adjacent cells is 1 (4-directional adjacency).

**Constraints:**
- m == mat.length, n == mat[i].length
- 1 <= m, n <= 10^4
- 1 <= m * n <= 10^4
- `mat[i][j]` is `0` or `1`
- There is at least one `0` in `mat`

---

## Examples

### Example 1:
```
Input: mat = [[0,0,0],[0,1,0],[0,0,0]]
Output: [[0,0,0],[0,1,0],[0,0,0]]
Explanation: The single '1' is adjacent to a '0' on every side, so its distance is 1.
```

### Example 2:
```
Input: mat = [[0,0,0],[0,1,0],[1,1,1]]
Output: [[0,0,0],[0,1,0],[1,2,1]]
Explanation: The bottom-middle '1' is 2 steps away from the nearest '0'.
```

---

## Approach/Intuition

- This is a **multi-source BFS** problem, just like Rotting Oranges: instead of finding the shortest path from one source, we find the shortest distance from *each* cell to its nearest `0`, where all `0`s act as simultaneous sources.
- Initialize the BFS queue with the coordinates of every `0` cell (distance 0), and mark all `1` cells with an initially "unknown" large distance.
- Expand outward level by level; each `1` cell gets assigned a distance equal to the BFS level at which it's first reached — guaranteed to be its shortest distance to any `0`, because BFS explores in increasing order of distance.

**Key Insight:** Running BFS separately from every `1` cell to find its nearest `0` would be O((mn)²). Reversing the search — starting BFS from all `0`s simultaneously and propagating outward — computes all distances in a single O(mn) pass, since BFS naturally finds shortest distances from a set of sources to everything else.

---

## Algorithm Steps

1. Create a `result` matrix of the same size, initialized to `-1` (unknown) for `1`s and `0` for `0`s.
2. Initialize a BFS queue with the coordinates of every cell where `mat[r][c] == 0`.
3. While the queue is non-empty:
   - Dequeue a cell `(r, c)`.
   - For each of its 4 neighbors `(nr, nc)`: if still unvisited (`result[nr][nc] == -1`), set `result[nr][nc] = result[r][c] + 1` and enqueue `(nr, nc)`.
4. Return `result`.

---

## Java Solution

```java
class Solution {
    public int[][] updateMatrix(int[][] mat) {
        int rows = mat.length, cols = mat[0].length;
        int[][] result = new int[rows][cols];
        Queue<int[]> queue = new LinkedList<>();

        // Initialize: 0-cells are sources with distance 0; 1-cells start as unvisited (-1)
        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (mat[r][c] == 0) {
                    result[r][c] = 0;
                    queue.offer(new int[]{r, c});
                } else {
                    result[r][c] = -1;
                }
            }
        }

        int[][] directions = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};

        // Multi-source BFS expanding outward from all 0-cells
        while (!queue.isEmpty()) {
            int[] cell = queue.poll();
            int r = cell[0], c = cell[1];

            for (int[] dir : directions) {
                int nr = r + dir[0], nc = c + dir[1];

                if (nr >= 0 && nr < rows && nc >= 0 && nc < cols && result[nr][nc] == -1) {
                    result[nr][nc] = result[r][c] + 1;
                    queue.offer(new int[]{nr, nc});
                }
            }
        }

        return result;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(m * n)
- Every cell is enqueued and processed exactly once.

**Space Complexity:** O(m * n)
- The queue and result matrix both take space proportional to the grid size.

---

## Additional Notes

- **Edge Cases:**
  - Matrix entirely `0`s (all distances are 0).
  - Single `0` surrounded by many `1`s (BFS expands outward ring by ring).
  - Guaranteed at least one `0` exists (per constraints), so the BFS queue always starts non-empty.
- **Common Mistakes:**
  - Running BFS from each `1` cell individually to find the nearest `0` — correct but far too slow (O((mn)²)) for larger grids.
  - Forgetting to initialize all `0` cells as sources with distance 0 at the start (must seed BFS with *all* of them, not just one).
  - Overwriting `result[nr][nc]` after it's already been set (should only set unvisited cells, checked via `-1`).
- **Alternative Approaches:**
  - **Two-pass DP:** Sweep the matrix top-left to bottom-right taking `min(up, left) + 1`, then bottom-right to top-left taking `min(down, right) + 1` — achieves the same O(mn) result without an explicit queue, using dynamic programming instead of BFS.
