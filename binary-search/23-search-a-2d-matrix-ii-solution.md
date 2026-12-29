# Search a 2D Matrix II

## Problem Description

Write an efficient algorithm that searches for a `target` value in an `m x n` integer matrix. The matrix has the following properties:
- Integers in each row are sorted in ascending order from left to right.
- Integers in each column are sorted in ascending order from top to bottom.

(Note: unlike "Search a 2D Matrix," row starts are **not** guaranteed to be greater than the previous row's end.)

**Constraints:**
- m == matrix.length
- n == matrix[i].length
- 1 <= n, m <= 300
- -10^9 <= matrix[i][j] <= 10^9
- All rows are sorted in ascending order, all columns are sorted in ascending order

---

## Examples

### Example 1:
```
Input: matrix = [[1,4,7,11,15],[2,5,8,12,19],[3,6,9,16,22],[10,13,14,17,24],[18,21,23,26,30]], target = 5
Output: true
```

### Example 2:
```
Input: matrix = [[1,4,7,11,15],[2,5,8,12,19],[3,6,9,16,22],[10,13,14,17,24],[18,21,23,26,30]], target = 20
Output: false
```

---

## Approach/Intuition

- Since row starts aren't monotonic across rows, treating this as a fully sorted 1D array (like "Search a 2D Matrix") doesn't work.
- **Staircase Search:** start at the **top-right** corner of the matrix.
  - If the current value equals `target`, return `true`.
  - If the current value is **greater than** `target`, the entire column below (all larger, since columns are sorted ascending top-to-bottom, and this is already the smallest in this column's downward direction) can't contain target either — move left (`col--`), eliminating this entire column.
  - If the current value is **less than** `target`, the entire row to the left is even smaller — move down (`row++`), eliminating this entire row.
- Each step eliminates exactly one row or one column, so at most `m + n` steps are needed.

**Key Insight:** Starting from a corner where one direction increases and the other decreases (top-right or bottom-left) lets each comparison definitively rule out an entire row or column — this is a form of "eliminate a line at a time" search, distinct from classic binary search but still highly efficient.

---

## Algorithm Steps

1. Start at `row = 0`, `col = n - 1` (top-right corner).
2. While `row < m` and `col >= 0`:
   - If `matrix[row][col] == target`, return `true`.
   - If `matrix[row][col] > target`, move left: `col--`.
   - Else, move down: `row++`.
3. Return `false` if the pointers go out of bounds without finding the target.

---

## Java Solution

```java
class Solution {
    public boolean searchMatrix(int[][] matrix, int target) {
        int m = matrix.length, n = matrix[0].length;
        int row = 0, col = n - 1; // start at top-right corner

        while (row < m && col >= 0) {
            int value = matrix[row][col];

            if (value == target) {
                return true;
            } else if (value > target) {
                col--; // eliminate this column (everything below is larger)
            } else {
                row++; // eliminate this row (everything to the left is smaller)
            }
        }

        return false;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(m + n)
- Each step moves either left or down, and there are at most `m` down-moves and `n` left-moves before exiting the matrix.

**Space Complexity:** O(1)
- Only two pointer variables are used.

---

## Additional Notes

- **Edge Cases:**
  - Target smaller than every element → immediately moves left off the matrix.
  - Target larger than every element → immediately moves down off the matrix.
  - Single row or single column matrix.

- **Common Mistakes:**
  - Starting from the top-left or bottom-right corner — these don't work because both directions from those corners are monotonic in the *same* direction relative to the target, so a single comparison can't eliminate a whole row or column.
  - Attempting a full binary search per row (O(m log n)) — correct but strictly worse than the O(m+n) staircase approach for this problem's guarantees.

- **Alternative Approaches:**
  - Binary search each row individually for the target: O(m log n) time — works but is asymptotically slower than the staircase method.
  - Divide and conquer: partition the matrix into quadrants using the middle element, recursively searching relevant quadrants — O(n^log₄3) time in theory, more complex to implement correctly.
