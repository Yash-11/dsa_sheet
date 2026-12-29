# Number of Islands

## Problem Description

Given an `m x n` 2D binary grid `grid` which represents a map of `'1'`s (land) and `'0'`s (water), return the number of islands. An island is surrounded by water and is formed by connecting adjacent lands horizontally or vertically.

**Constraints:**
- m == grid.length, n == grid[i].length
- 1 <= m, n <= 300
- `grid[i][j]` is `'0'` or `'1'`

---

## Examples

### Example 1:
```
Input: grid = [
  ["1","1","1","1","0"],
  ["1","1","0","1","0"],
  ["1","1","0","0","0"],
  ["0","0","0","0","0"]
]
Output: 1
Explanation: All the '1's are connected, forming a single island.
```

### Example 2:
```
Input: grid = [
  ["1","1","0","0","0"],
  ["1","1","0","0","0"],
  ["0","0","1","0","0"],
  ["0","0","0","1","1"]
]
Output: 3
Explanation: Three separate groups of connected '1's.
```

---

## Approach/Intuition

- Scan every cell of the grid. When an unvisited `'1'` is found, it marks the start of a new island — increment the island count.
- From that cell, run a **DFS or BFS** to visit (and mark as visited) every land cell reachable via horizontal/vertical adjacency, effectively "sinking" the whole island so it isn't counted again.
- Continue scanning the rest of the grid for more unvisited land cells.

**Key Insight:** Each connected component of `'1'`s is exactly one island. Flood-filling (DFS/BFS) from each newly discovered land cell and marking visited cells ensures every island is counted exactly once.

---

## Algorithm Steps

1. Initialize `islandCount = 0`.
2. For each cell `(r, c)` in the grid:
   - If `grid[r][c] == '1'`, increment `islandCount` and run DFS/BFS from `(r, c)`, marking every connected `'1'` as visited (e.g., by setting it to `'0'`, or using a separate visited array).
3. Return `islandCount`.

**DFS flood-fill helper:**
- If out of bounds or the cell is `'0'` (water or already visited), return.
- Mark the cell as visited.
- Recurse into all 4 neighbors (up, down, left, right).

---

## Java Solution

```java
class Solution {
    public int numIslands(char[][] grid) {
        if (grid == null || grid.length == 0) {
            return 0;
        }

        int rows = grid.length, cols = grid[0].length;
        int islandCount = 0;

        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (grid[r][c] == '1') {
                    islandCount++;
                    dfs(grid, r, c);
                }
            }
        }

        return islandCount;
    }

    // Flood-fills the island starting at (r, c), marking every land cell as visited ('0')
    private void dfs(char[][] grid, int r, int c) {
        int rows = grid.length, cols = grid[0].length;

        if (r < 0 || r >= rows || c < 0 || c >= cols || grid[r][c] == '0') {
            return;
        }

        grid[r][c] = '0'; // Mark visited by sinking the land

        dfs(grid, r + 1, c);
        dfs(grid, r - 1, c);
        dfs(grid, r, c + 1);
        dfs(grid, r, c - 1);
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(m * n)
- Every cell is visited a constant number of times (once as the outer scan reaches it, and once when flood-filled as part of an island).

**Space Complexity:** O(m * n)
- Worst-case recursion depth (call stack) if the entire grid is one connected island, e.g., a snake-like pattern.

---

## Additional Notes

- **Edge Cases:**
  - Empty grid (return 0).
  - Grid with no land at all (return 0).
  - Grid that is entirely land (return 1).
  - Single-cell grid.
- **Common Mistakes:**
  - Not marking cells as visited, causing infinite recursion or double counting.
  - Mutating the input grid when the interviewer expects it to remain unchanged (use a separate `visited` boolean array in that case).
  - Forgetting boundary checks before accessing `grid[r][c]`.
- **Alternative Approaches:**
  - **BFS with a queue** instead of DFS recursion — avoids stack overflow risk on very large grids.
  - **Union-Find (Disjoint Set Union):** Union adjacent land cells; the number of distinct roots among land cells is the island count. Useful when islands need to be merged dynamically (e.g., cells are added over time).
