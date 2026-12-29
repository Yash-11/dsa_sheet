# Pacific Atlantic Water Flow

## Problem Description

There is an `m x n` rectangular island bordered by the Pacific Ocean (top and left edges) and the Atlantic Ocean (bottom and right edges). `heights[r][c]` represents the height of the cell `(r, c)`. Rain water can flow from a cell to another adjacent cell (4-directionally) with height less than or equal to the current cell's height. Return a list of grid coordinates where water can flow to **both** the Pacific and Atlantic oceans.

**Constraints:**
- m == heights.length, n == heights[r].length
- 1 <= m, n <= 200
- 0 <= heights[r][c] <= 10^5

---

## Examples

### Example 1:
```
Input: heights = [[1,2,2,3,5],[3,2,3,4,4],[2,4,5,3,1],[6,7,1,4,5],[5,1,1,2,4]]
Output: [[0,4],[1,3],[1,4],[2,2],[3,0],[3,1],[4,0]]
Explanation: These cells can send water to both oceans following non-increasing height paths.
```

### Example 2:
```
Input: heights = [[1]]
Output: [[0,0]]
Explanation: The single cell touches both oceans by definition (it's on the border of both).
```

---

## Approach/Intuition

- Checking, for every cell, whether water can flow from it to both oceans directly (forward simulation) would require an expensive traversal per cell.
- Instead, **reverse the direction of flow**: think of water flowing *uphill* starting from the ocean borders inward. A cell can reach the Pacific if starting from any Pacific-border cell, we can walk to it via non-decreasing heights (reverse of the original non-increasing flow rule).
- Run a multi-source DFS/BFS from all Pacific border cells (top row + left column) to mark all cells that can reach the Pacific. Do the same from all Atlantic border cells (bottom row + right column) to mark cells that can reach the Atlantic.
- The answer is the set of cells marked reachable by **both** oceans.

**Key Insight:** "Can water flow from cell X to the ocean" (a hard many-to-one question per cell) is equivalent to "can we walk uphill (reverse direction) from the ocean border to cell X" (an easy one-to-many multi-source flood fill) — this reversal turns an O(m·n) traversals problem into just two flood fills.

---

## Algorithm Steps

1. Create two boolean matrices, `pacificReachable` and `atlanticReachable`, both `m x n`, initialized to `false`.
2. Run DFS/BFS from every cell in the top row and left column (Pacific border), marking `pacificReachable`. The move condition (reversed): move from cell `(r,c)` to neighbor `(nr,nc)` only if `heights[nr][nc] >= heights[r][c]` (walking "uphill" or flat, matching the reverse of the original flow rule).
3. Similarly, run DFS/BFS from every cell in the bottom row and right column (Atlantic border), marking `atlanticReachable`.
4. Scan the grid; for every cell where both `pacificReachable[r][c]` and `atlanticReachable[r][c]` are true, add `[r, c]` to the result list.
5. Return the result list.

---

## Java Solution

```java
class Solution {
    private int[][] directions = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};

    public List<List<Integer>> pacificAtlantic(int[][] heights) {
        List<List<Integer>> result = new ArrayList<>();
        if (heights == null || heights.length == 0) {
            return result;
        }

        int rows = heights.length, cols = heights[0].length;
        boolean[][] pacific = new boolean[rows][cols];
        boolean[][] atlantic = new boolean[rows][cols];

        // Seed DFS from Pacific border (top row, left column)
        for (int c = 0; c < cols; c++) {
            dfs(heights, pacific, 0, c);
        }
        for (int r = 0; r < rows; r++) {
            dfs(heights, pacific, r, 0);
        }

        // Seed DFS from Atlantic border (bottom row, right column)
        for (int c = 0; c < cols; c++) {
            dfs(heights, atlantic, rows - 1, c);
        }
        for (int r = 0; r < rows; r++) {
            dfs(heights, atlantic, r, cols - 1);
        }

        // Collect cells reachable from both oceans
        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (pacific[r][c] && atlantic[r][c]) {
                    result.add(Arrays.asList(r, c));
                }
            }
        }

        return result;
    }

    private void dfs(int[][] heights, boolean[][] reachable, int r, int c) {
        reachable[r][c] = true;
        int rows = heights.length, cols = heights[0].length;

        for (int[] dir : directions) {
            int nr = r + dir[0], nc = c + dir[1];

            if (nr >= 0 && nr < rows && nc >= 0 && nc < cols
                    && !reachable[nr][nc]
                    && heights[nr][nc] >= heights[r][c]) { // Reverse flow: walk uphill/flat
                dfs(heights, reachable, nr, nc);
            }
        }
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(m * n)
- Each of the two flood fills visits each cell at most once (each is a standard connected-component traversal over the grid).

**Space Complexity:** O(m * n)
- Two boolean matrices of size `m x n`, plus recursion stack depth up to O(m * n) in the worst case.

---

## Additional Notes

- **Edge Cases:**
  - Single cell grid (trivially reaches both oceans).
  - Grid where no interior cell can reach both oceans (only border cells qualify).
  - Flat grid (all same height) — every cell can reach both oceans via the "greater than or equal" condition.
- **Common Mistakes:**
  - Forgetting to reverse the comparison direction (`>=` instead of `<=`) when flood-filling from the ocean inward.
  - Running the flood fill forward from every cell instead of backward from the borders — correct but far less efficient (O(m²n²) vs O(mn)).
  - Double-counting corner cells when seeding the border flood fills (harmless since `reachable` is idempotent, but worth being aware of).
- **Alternative Approaches:**
  - **BFS with a queue** seeded with all border cells for each ocean, instead of recursive DFS — avoids recursion depth issues on large grids.
