# Search a 2D Matrix

## Problem Description

Given an `m x n` matrix where each row is sorted in ascending order, and the first integer of each row is greater than the last integer of the previous row, determine if a `target` value exists in the matrix. The algorithm must run in `O(log(m*n))` time.

**Constraints:**
- m == matrix.length
- n == matrix[i].length
- 1 <= m, n <= 100
- -10^4 <= matrix[i][j], target <= 10^4

---

## Examples

### Example 1:
```
Input: matrix = [[1,3,5,7],[10,11,16,20],[23,30,34,60]], target = 3
Output: true
```

### Example 2:
```
Input: matrix = [[1,3,5,7],[10,11,16,20],[23,30,34,60]], target = 13
Output: false
```

---

## Approach/Intuition

- Because each row is sorted and rows are arranged so that row `i`'s values are all less than row `i+1`'s values, the entire matrix can be treated as a **single sorted array** of length `m * n` if we map a flat index to `(row, col)` coordinates.
- For a flat index `idx` (0-indexed), the corresponding cell is `matrix[idx / n][idx % n]`.
- Perform a standard binary search over the range `[0, m*n - 1]` using this index mapping to access matrix elements.

**Key Insight:** The matrix's ordering guarantee (sorted rows + increasing row starts) makes it equivalent to a 1D sorted array, so a single binary search suffices instead of first searching for the correct row and then the correct column.

---

## Algorithm Steps

1. Let `m` = number of rows, `n` = number of columns.
2. Initialize `low = 0`, `high = m * n - 1`.
3. While `low <= high`:
   - `mid = low + (high - low) / 2`.
   - Compute `row = mid / n`, `col = mid % n`.
   - If `matrix[row][col] == target`, return `true`.
   - If `matrix[row][col] < target`, `low = mid + 1`.
   - Else, `high = mid - 1`.
4. Return `false` if not found.

---

## Java Solution

```java
class Solution {
    public boolean searchMatrix(int[][] matrix, int target) {
        int m = matrix.length, n = matrix[0].length;
        int low = 0, high = m * n - 1;

        while (low <= high) {
            int mid = low + (high - low) / 2;
            int row = mid / n;
            int col = mid % n;
            int value = matrix[row][col];

            if (value == target) {
                return true;
            } else if (value < target) {
                low = mid + 1;
            } else {
                high = mid - 1;
            }
        }

        return false;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(log(m * n))
- Standard binary search over the flattened index range.

**Space Complexity:** O(1)
- Only a constant number of variables are used; no actual flattening/copying is performed.

---

## Additional Notes

- **Edge Cases:**
  - Single row or single column matrix.
  - Target smaller than the smallest element or larger than the largest element.
  - Matrix with a single element.

- **Common Mistakes:**
  - Performing two separate binary searches (first to find the row, then the column) — unnecessary here since the matrix satisfies the stronger "fully sorted as 1D" property; that two-step approach is needed for "Search a 2D Matrix II" instead, where rows/columns are sorted but row starts don't increase monotonically.
  - Incorrect index-to-coordinate mapping (`row = mid / n`, `col = mid % n`) — mixing up rows and columns.

- **Alternative Approaches:**
  - Binary search rows first (based on first/last column values) to find the candidate row, then binary search within that row — also O(log m + log n) = O(log(m*n)), functionally equivalent but requires two separate search steps.
