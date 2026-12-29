# Shortest Path in Binary Matrix

## Problem Description

Given an `n x n` binary matrix `grid`, return the length of the shortest **clear path** from top-left `(0, 0)` to bottom-right `(n-1, n-1)`. A clear path consists of cells with value `0`, and you may move in any of the 8 directions (horizontally, vertically, or diagonally). If no clear path exists, return `-1`.

**Constraints:**
- n == grid.length == grid[i].length
- 1 <= n <= 100
- `grid[i][j]` is `0` or `1`

---

## Examples

### Example 1:
```
Input: grid = [[0,1],[1,0]]
Output: 2
Explanation: The path (0,0) -> (1,1) moves diagonally, length 2 (counting both cells).
```

### Example 2:
```
Input: grid = [[0,0,0],[1,1,0],[1,1,0]]
Output: 4
Explanation: Path (0,0)->(0,1)->(0,2)->(1,2)->(2,2), length 4.
```

### Example 3:
```
Input: grid = [[1,0,0],[1,1,0],[1,1,0]]
Output: -1
Explanation: The starting cell (0,0) itself is blocked (value 1), so no path exists.
```

---

## Approach/Intuition

- Since all moves have the same "cost" (each step counts as 1, moving to any of 8 neighboring cells), this is an unweighted shortest-path problem — the perfect fit for **BFS**, which finds shortest paths in unweighted graphs by exploring level by level.
- Treat each clear (`0`) cell as a graph node, with edges to its up-to-8 clear neighbors. BFS from `(0,0)`, tracking path length (number of cells visited, including start and end), and return as soon as the destination is reached.

**Key Insight:** BFS is optimal here specifically because every move has equal weight (1) — if moves had varying costs, Dijkstra would be needed instead. The 8-directional movement (including diagonals) is the only twist compared to a standard 4-directional grid BFS.

---

## Algorithm Steps

1. If `grid[0][0] == 1` or `grid[n-1][n-1] == 1`, return `-1` immediately (start or end is blocked).
2. Initialize a BFS queue with `(0, 0)` and `pathLength = 1`; mark `(0,0)` as visited.
3. While the queue is non-empty:
   - Process one full level (all cells at the current path length):
     - If the destination `(n-1, n-1)` is dequeued, return the current `pathLength`.
     - For each of the 8 neighbors: if in bounds, unvisited, and clear (`0`), mark visited and enqueue.
   - Increment `pathLength`.
4. If the queue empties without reaching the destination, return `-1`.

---

## Java Solution

```java
class Solution {
    public int shortestPathBinaryMatrix(int[][] grid) {
        int n = grid.length;

        if (grid[0][0] == 1 || grid[n - 1][n - 1] == 1) {
            return -1;
        }

        if (n == 1) {
            return 1; // single cell, already the destination
        }

        int[][] directions = {
            {-1, -1}, {-1, 0}, {-1, 1},
            {0, -1},           {0, 1},
            {1, -1},  {1, 0},  {1, 1}
        };

        boolean[][] visited = new boolean[n][n];
        Queue<int[]> queue = new LinkedList<>();
        queue.offer(new int[]{0, 0});
        visited[0][0] = true;

        int pathLength = 1;

        while (!queue.isEmpty()) {
            int size = queue.size();

            for (int i = 0; i < size; i++) {
                int[] cell = queue.poll();
                int r = cell[0], c = cell[1];

                if (r == n - 1 && c == n - 1) {
                    return pathLength;
                }

                for (int[] dir : directions) {
                    int nr = r + dir[0], nc = c + dir[1];

                    if (nr >= 0 && nr < n && nc >= 0 && nc < n
                            && !visited[nr][nc] && grid[nr][nc] == 0) {
                        visited[nr][nc] = true;
                        queue.offer(new int[]{nr, nc});
                    }
                }
            }

            pathLength++;
        }

        return -1;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n²)
- Each of the n² cells is visited and enqueued at most once, with constant work (8 neighbor checks) per cell.

**Space Complexity:** O(n²)
- The `visited` matrix and BFS queue both scale with the grid size.

---

## Additional Notes

- **Edge Cases:**
  - Start or end cell is blocked (return -1 immediately).
  - Single-cell grid (`n == 1`), answer is 1 if that cell is clear.
  - No path exists due to blocking cells (BFS exhausts, return -1).
  - Start equals end for `n == 1` (handled by the early special case).
- **Common Mistakes:**
  - Using only 4-directional movement instead of 8-directional (forgetting diagonal moves), which would produce an incorrect (too long or nonexistent) path.
  - Off-by-one in path length — the answer counts the number of *cells* visited (including both start and end), so `pathLength` should start at 1, not 0.
  - Not checking `grid[0][0] == 1` upfront, which could otherwise let a blocked start cell be silently added to the queue.
- **Alternative Approaches:**
  - **A\* Search:** Using a heuristic like Chebyshev distance (since diagonal moves are allowed) to guide the search toward the destination faster than plain BFS, useful for very large grids.
  - **Bidirectional BFS:** Search simultaneously from `(0,0)` and `(n-1,n-1)`, meeting in the middle, to reduce search space for large grids.
