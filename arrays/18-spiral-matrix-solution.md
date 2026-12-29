# Spiral Matrix

## Problem Description

Given an `m x n` matrix, return all elements of the matrix in spiral order (starting from the top-left, moving right, then down, then left, then up, and repeating inward).

**Constraints:**
- m == matrix.length
- n == matrix[i].length
- 1 <= m, n <= 10
- -100 <= matrix[i][j] <= 100

---

## Examples

### Example 1:
```
Input: matrix = [[1,2,3],[4,5,6],[7,8,9]]
Output: [1,2,3,6,9,8,7,4,5]
```

### Example 2:
```
Input: matrix = [[1,2,3,4],[5,6,7,8],[9,10,11,12]]
Output: [1,2,3,4,8,12,11,10,9,5,6,7]
```

---

## Approach/Intuition

- Maintain four boundaries: `top`, `bottom`, `left`, `right` representing the current unvisited rectangle.
- Traverse the top row left-to-right, then the right column top-to-bottom, then the bottom row right-to-left, then the left column bottom-to-top.
- After each traversal, shrink the corresponding boundary inward (`top++`, `right--`, `bottom--`, `left++`).
- Repeat until the boundaries cross, i.e., `top > bottom` or `left > right`.
- Guard each of the last three directions with a boundary check, since a single row or column matrix can cause a direction to be traversed twice otherwise.

**Key Insight:** Shrinking a rectangle layer by layer models the spiral naturally — each full loop peels off the outer ring.

---

## Algorithm Steps

1. Initialize `top = 0`, `bottom = m-1`, `left = 0`, `right = n-1`, and an empty result list.
2. While `top <= bottom` and `left <= right`:
   - Traverse row `top` from `left` to `right`; then `top++`.
   - Traverse column `right` from `top` to `bottom` (if `top <= bottom`); then `right--`.
   - If `top <= bottom`, traverse row `bottom` from `right` to `left`; then `bottom--`.
   - If `left <= right`, traverse column `left` from `bottom` to `top`; then `left++`.
3. Return the result list.

---

## Java Solution

```java
import java.util.*;

class Solution {
    public List<Integer> spiralOrder(int[][] matrix) {
        List<Integer> result = new ArrayList<>();
        if (matrix.length == 0) return result;

        int top = 0, bottom = matrix.length - 1;
        int left = 0, right = matrix[0].length - 1;

        while (top <= bottom && left <= right) {
            // Traverse top row, left -> right
            for (int col = left; col <= right; col++) {
                result.add(matrix[top][col]);
            }
            top++;

            // Traverse right column, top -> bottom
            for (int row = top; row <= bottom; row++) {
                result.add(matrix[row][right]);
            }
            right--;

            // Traverse bottom row, right -> left (only if a row remains)
            if (top <= bottom) {
                for (int col = right; col >= left; col--) {
                    result.add(matrix[bottom][col]);
                }
                bottom--;
            }

            // Traverse left column, bottom -> top (only if a column remains)
            if (left <= right) {
                for (int row = bottom; row >= top; row--) {
                    result.add(matrix[row][left]);
                }
                left++;
            }
        }

        return result;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(m × n)
- Every cell is visited and added to the result exactly once.

**Space Complexity:** O(1) extra
- Excluding the output list, only a constant number of boundary variables are used.

---

## Additional Notes

- **Edge Cases:**
  - Single row matrix → traversed left to right only.
  - Single column matrix → traversed top to bottom only.
  - Single element matrix → returns that one element.

- **Common Mistakes:**
  - Omitting the `top <= bottom` / `left <= right` guards before the third and fourth traversals, causing rows/columns to be visited twice for degenerate (single row/column) matrices.

- **Alternative Approaches:**
  - Simulation with direction vector and visited matrix: turn right whenever the next cell is out of bounds or already visited — more general but uses O(m×n) extra space for the visited matrix.
