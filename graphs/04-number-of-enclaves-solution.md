# Number of Enclaves

## Problem Description

You are given an `m x n` binary matrix `grid`, where `0` represents a sea cell and `1` represents a land cell. A **move** consists of walking from one land cell to another adjacent (4-directionally) land cell, or walking off the boundary of the grid. Return the number of land cells in `grid` for which you cannot walk off the boundary of the grid in any number of moves (i.e., cells that are part of a land region entirely enclosed, not touching the border).

**Constraints:**
- m == grid.length, n == grid[i].length
- 1 <= m, n <= 500
- `grid[i][j]` is `0` or `1`

---

## Examples

### Example 1:
```
Input: grid = [[0,0,0,0],[1,0,1,0],[0,1,1,0],[0,0,0,0]]
Output: 3
Explanation: There are three 1's that are enclosed by 0's, and one 1 that is on the boundary.
```

### Example 2:
```
Input: grid = [[0,1,1,0],[0,0,1,0],[0,0,1,0],[0,0,0,0]]
Output: 0
Explanation: All 1's are either on the boundary or can reach the boundary through other 1's.
```

---

## Approach/Intuition

- This is structurally the same "flood-fill-from-the-border" trick used in **Surrounded Regions**: any land cell reachable from a border land cell (directly or through connected land) can "walk off the grid," so it's excluded from the answer.
- Start flood-fills (DFS/BFS) from every land cell on the border, marking all land cells reachable from the border as visited/removed.
- After removing all border-connected land, count the remaining `1`s — these are the enclosed cells.

**Key Insight:** Rather than checking, for each land region, whether it touches the border (which requires tracking full regions), it's simpler to flood-fill inward from every border land cell first, eliminating all "escapable" land — whatever `1`s remain afterward are, by definition, fully enclosed.

---

## Algorithm Steps

1. For every border cell `(r, c)` with `grid[r][c] == 1`, run DFS/BFS, marking every connected land cell as `0` (sink it, since it's not enclosed).
2. After processing all border cells, scan the entire grid and count remaining cells equal to `1` — these are the enclosed land cells.
3. Return the count.

---

## Java Solution

```java
class Solution {
    public int numEnclaves(int[][] grid) {
        int rows = grid.length, cols = grid[0].length;

        // Step 1: Sink all land connected to the border
        for (int r = 0; r < rows; r++) {
            sink(grid, r, 0);
            sink(grid, r, cols - 1);
        }
        for (int c = 0; c < cols; c++) {
            sink(grid, 0, c);
            sink(grid, rows - 1, c);
        }

        // Step 2: Count remaining land cells (fully enclosed)
        int count = 0;
        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (grid[r][c] == 1) {
                    count++;
                }
            }
        }

        return count;
    }

    private void sink(int[][] grid, int r, int c) {
        int rows = grid.length, cols = grid[0].length;

        if (r < 0 || r >= rows || c < 0 || c >= cols || grid[r][c] == 0) {
            return;
        }

        grid[r][c] = 0;

        sink(grid, r + 1, c);
        sink(grid, r - 1, c);
        sink(grid, r, c + 1);
        sink(grid, r, c - 1);
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(m * n)
- Each cell is visited a constant number of times: once (at most) during border flood-fills, and once during the final counting scan.

**Space Complexity:** O(m * n)
- Worst-case recursion depth if a large connected region touches the border.

---

## Additional Notes

- **Edge Cases:**
  - Grid with no land at all (answer is 0).
  - All land touches the border (answer is 0).
  - All land is fully enclosed (answer equals total land count).
  - 1-row or 1-column grid (every land cell is on the border, so answer is 0).
- **Common Mistakes:**
  - Only checking the four border cells' immediate neighbors instead of flood-filling the entire connected region from each border land cell.
  - Forgetting to sink border land on all four edges (top, bottom, left, right).
- **Alternative Approaches:**
  - **BFS with a multi-source queue** seeded with all border land cells simultaneously, instead of one DFS call per border cell.
