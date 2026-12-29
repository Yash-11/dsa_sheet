# Unique Paths

## Problem Description

There is a robot on an `m x n` grid. The robot is initially located at the **top-left corner** (i.e., `grid[0][0]`). The robot tries to move to the **bottom-right corner** (i.e., `grid[m-1][n-1]`). The robot can only move either down or right at any point in time.

Given the two integers `m` and `n`, return the number of possible unique paths that the robot can take to reach the bottom-right corner.

**Constraints:**
- 1 <= m, n <= 100

---

## Examples

### Example 1:
```
Input: m = 3, n = 7
Output: 28
```

### Example 2:
```
Input: m = 3, n = 2
Output: 3
Explanation: From top-left to bottom-right, there are 3 ways:
1. Right -> Down -> Down
2. Down -> Right -> Down
3. Down -> Down -> Right
```

---

## Approach/Intuition

**Key Insight:** To reach cell (i,j), robot can come from:
- Cell (i-1, j) by moving down
- Cell (i, j-1) by moving right

**Recurrence Relation:**
```
dp[i][j] = dp[i-1][j] + dp[i][j-1]
```

**Base Cases:**
```
dp[0][j] = 1  (only one way: all right)
dp[i][0] = 1  (only one way: all down)
```

**This is Pascal's Triangle!**
```
Grid 3x3:
1  1  1
1  2  3
1  3  6

Same as Pascal's Triangle values
```

---

## Algorithm Steps

**Bottom-Up DP:**
1. Create dp[m][n] array
2. Initialize first row to 1
3. Initialize first column to 1
4. For each cell (i,j):
   - dp[i][j] = dp[i-1][j] + dp[i][j-1]
5. Return dp[m-1][n-1]

**Space Optimized:**
1. Use single 1D array
2. Update in place

---

## Java Solution

**Approach 1: 2D DP**
```java
class Solution {
    public int uniquePaths(int m, int n) {
        int[][] dp = new int[m][n];

        // Base cases: first row and column
        for (int i = 0; i < m; i++) {
            dp[i][0] = 1;
        }
        for (int j = 0; j < n; j++) {
            dp[0][j] = 1;
        }

        // Fill DP table
        for (int i = 1; i < m; i++) {
            for (int j = 1; j < n; j++) {
                dp[i][j] = dp[i - 1][j] + dp[i][j - 1];
            }
        }

        return dp[m - 1][n - 1];
    }
}
```

**Approach 2: Space Optimized (1D Array)**
```java
class Solution {
    public int uniquePaths(int m, int n) {
        int[] dp = new int[n];

        // Initialize to 1
        Arrays.fill(dp, 1);

        // Process each row
        for (int i = 1; i < m; i++) {
            for (int j = 1; j < n; j++) {
                // dp[j] = previous dp[j] (from above) + dp[j-1] (from left)
                dp[j] += dp[j - 1];
            }
        }

        return dp[n - 1];
    }
}
```

**Approach 3: Mathematical (Combinatorics)**
```java
class Solution {
    public int uniquePaths(int m, int n) {
        // Total moves: (m-1) down + (n-1) right = m+n-2
        // Choose (m-1) positions for down moves
        // Answer: C(m+n-2, m-1) = (m+n-2)! / ((m-1)! × (n-1)!)

        long result = 1;
        int totalMoves = m + n - 2;
        int choose = Math.min(m - 1, n - 1);  // Optimize calculation

        for (int i = 1; i <= choose; i++) {
            result = result * (totalMoves - choose + i) / i;
        }

        return (int) result;
    }
}
```

**Approach 4: Top-Down (Recursion + Memoization)**
```java
class Solution {
    private int[][] memo;

    public int uniquePaths(int m, int n) {
        memo = new int[m][n];
        for (int[] row : memo) {
            Arrays.fill(row, -1);
        }
        return helper(m - 1, n - 1);
    }

    private int helper(int i, int j) {
        // Base cases
        if (i == 0 || j == 0) {
            return 1;
        }

        if (memo[i][j] != -1) {
            return memo[i][j];
        }

        memo[i][j] = helper(i - 1, j) + helper(i, j - 1);
        return memo[i][j];
    }
}
```

---

## Complexity Analysis

**2D DP:**
- **Time Complexity:** O(m × n)
  - Fill entire grid
- **Space Complexity:** O(m × n)
  - 2D array

**1D DP (Optimized):**
- **Time Complexity:** O(m × n)
- **Space Complexity:** O(n)
  - Single array

**Mathematical:**
- **Time Complexity:** O(min(m, n))
  - Calculate combination
- **Space Complexity:** O(1)

---

## Additional Notes

- **Edge Cases:**
  - 1×1 grid → 1 path
  - 1×n or m×1 grid → 1 path
  - Square grid (m = n)

- **Common Mistakes:**
  - Not initializing base cases
  - Overflow in mathematical approach for large grids
  - Off-by-one errors

- **DP Table Visualization (3×3):**
  ```
      0  1  2
  0   1  1  1
  1   1  2  3
  2   1  3  6

  dp[2][2] = 6 paths
  ```

- **All Paths for 3×2 Grid:**
  ```
  Start: (0,0), End: (2,1)

  Path 1: R → D → D
  Path 2: D → R → D
  Path 3: D → D → R

  Total: 3 paths ✓
  ```

- **Mathematical Explanation:**
  ```
  To go from (0,0) to (m-1,n-1):
  - Must make (m-1) down moves
  - Must make (n-1) right moves
  - Total moves: m+n-2

  Problem: Arrange these moves
  Answer: C(m+n-2, m-1) = (m+n-2)! / ((m-1)! × (n-1)!)

  Example: 3×2 grid
  C(3, 2) = 3! / (2! × 1!) = 6 / 2 = 3 ✓
  ```

- **Connection to Pascal's Triangle:**
  ```
  Pascal's Triangle:
         1
       1   1
     1   2   1
   1   3   3   1
  1  4   6   4  1

  Grid values are triangle values:
  dp[i][j] = C(i+j, i) = Pascal[i+j][i]
  ```

- **Why 1D DP Works:**
  ```
  We only need previous row to compute current row
  Can update array in-place:
  - dp[j] starts as value from previous row (above)
  - After update: dp[j] = previous dp[j] + dp[j-1]
  ```

- **Step-by-step 1D DP (3×3):**
  ```
  Initial: [1, 1, 1]

  Row 1:
  j=1: dp[1] = dp[1] + dp[0] = 1 + 1 = 2
  j=2: dp[2] = dp[2] + dp[1] = 1 + 2 = 3
  Result: [1, 2, 3]

  Row 2:
  j=1: dp[1] = dp[1] + dp[0] = 2 + 1 = 3
  j=2: dp[2] = dp[2] + dp[1] = 3 + 3 = 6
  Result: [1, 3, 6]

  Answer: dp[2] = 6 ✓
  ```

- **Similar Problems:**
  - Unique Paths II (with obstacles)
  - Minimum Path Sum (find min sum instead of count)
  - Triangle (variable width grid)
  - Dungeon Game
  - Grid Game

- **Extensions:**
  ```
  Q: What if we can also move up or left?
  A: Infinite paths (need different approach)

  Q: What if some cells are blocked?
  A: Unique Paths II - set dp[i][j] = 0 for blocked cells

  Q: Find minimum sum path instead of count?
  A: Minimum Path Sum - change + to min
  ```

- **Interview Tips:**
  - Explain recurrence: paths = paths from above + paths from left
  - Show Pascal's Triangle connection
  - Demonstrate space optimization
  - Mention mathematical formula as bonus
  - Walk through small example (3×2)

- **Real-world Applications:**
  - Robot navigation
  - Path counting in graphs
  - Game development (move combinations)
  - Network routing

- **Optimization for Very Large Grids:**
  ```
  Mathematical approach is O(1) space
  But careful with overflow!
  Use long and calculate carefully
  ```

- **Why This is a Classic DP Problem:**
  ```
  1. Optimal substructure: paths to (i,j) depend on paths to (i-1,j) and (i,j-1)
  2. Overlapping subproblems: many paths go through same cells
  3. Clear base cases: edges of grid
  4. Simple recurrence relation
  5. Multiple solution approaches
  ```
