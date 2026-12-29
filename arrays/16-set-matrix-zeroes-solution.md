# Set Matrix Zeroes

## Problem Description

Given an `m x n` integer matrix `matrix`, if an element is `0`, set its entire row and column to `0`'s. You must do it in place.

**Constraints:**
- m == matrix.length
- n == matrix[0].length
- 1 <= m, n <= 200
- -2^31 <= matrix[i][j] <= 2^31 - 1

**Follow-up:**
- A straightforward solution using O(mn) space is probably a bad idea
- A simple improvement uses O(m + n) space, but still not the best
- Could you devise a constant space solution?

---

## Examples

### Example 1:
```
Input: matrix = [[1,1,1],[1,0,1],[1,1,1]]
Output: [[1,0,1],[0,0,0],[1,0,1]]
```

### Example 2:
```
Input: matrix = [[0,1,2,0],[3,4,5,2],[1,3,1,5]]
Output: [[0,0,0,0],[0,4,5,0],[0,3,1,0]]
```

---

## Approach/Intuition

**Three Approaches:**

**1. O(mn) Space:** Create a copy of matrix, mark positions, then set zeros

**2. O(m+n) Space:** Use two arrays to track which rows and columns need to be zeroed

**3. O(1) Space (Optimal):** Use first row and first column as markers
   - Use matrix[0][j] to track if column j needs to be zeroed
   - Use matrix[i][0] to track if row i needs to be zeroed
   - Need separate variable for first column to avoid conflict

**Why it works:** We can use the first row/column itself to store metadata about which rows/columns to zero out.

---

## Algorithm Steps (O(1) Space)

1. **Track if first row/column need to be zeroed:**
   - Check if first row contains any 0
   - Check if first column contains any 0

2. **Mark zeros using first row/column:**
   - For each cell (i, j) where i>0 and j>0:
     - If matrix[i][j] == 0, mark matrix[i][0] = 0 and matrix[0][j] = 0

3. **Set zeros based on markers:**
   - For each cell (i, j) where i>0 and j>0:
     - If matrix[i][0] == 0 or matrix[0][j] == 0, set matrix[i][j] = 0

4. **Handle first row and column:**
   - If first row needs to be zeroed, set all matrix[0][j] = 0
   - If first column needs to be zeroed, set all matrix[i][0] = 0

---

## Java Solution

**Optimal: O(1) Space**
```java
class Solution {
    public void setZeroes(int[][] matrix) {
        int m = matrix.length;
        int n = matrix[0].length;

        boolean firstRowZero = false;
        boolean firstColZero = false;

        // Check if first row needs to be zeroed
        for (int j = 0; j < n; j++) {
            if (matrix[0][j] == 0) {
                firstRowZero = true;
                break;
            }
        }

        // Check if first column needs to be zeroed
        for (int i = 0; i < m; i++) {
            if (matrix[i][0] == 0) {
                firstColZero = true;
                break;
            }
        }

        // Use first row and column as markers
        for (int i = 1; i < m; i++) {
            for (int j = 1; j < n; j++) {
                if (matrix[i][j] == 0) {
                    matrix[i][0] = 0;  // Mark row
                    matrix[0][j] = 0;  // Mark column
                }
            }
        }

        // Set zeros based on markers (skip first row/col for now)
        for (int i = 1; i < m; i++) {
            for (int j = 1; j < n; j++) {
                if (matrix[i][0] == 0 || matrix[0][j] == 0) {
                    matrix[i][j] = 0;
                }
            }
        }

        // Handle first row
        if (firstRowZero) {
            for (int j = 0; j < n; j++) {
                matrix[0][j] = 0;
            }
        }

        // Handle first column
        if (firstColZero) {
            for (int i = 0; i < m; i++) {
                matrix[i][0] = 0;
            }
        }
    }
}
```

**O(m + n) Space Solution**
```java
class Solution {
    public void setZeroes(int[][] matrix) {
        int m = matrix.length;
        int n = matrix[0].length;

        boolean[] rowZero = new boolean[m];
        boolean[] colZero = new boolean[n];

        // Mark which rows and columns need to be zeroed
        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                if (matrix[i][j] == 0) {
                    rowZero[i] = true;
                    colZero[j] = true;
                }
            }
        }

        // Set zeros
        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                if (rowZero[i] || colZero[j]) {
                    matrix[i][j] = 0;
                }
            }
        }
    }
}
```

---

## Complexity Analysis

**O(1) Space Solution:**
- **Time Complexity:** O(m × n)
  - Multiple passes through matrix
  - Each cell visited constant number of times

- **Space Complexity:** O(1)
  - Only using two boolean variables
  - Using matrix itself for storage

**O(m + n) Space Solution:**
- **Time Complexity:** O(m × n)
- **Space Complexity:** O(m + n)
  - Two arrays of size m and n

---

## Additional Notes

- **Edge Cases:**
  - Matrix with single row/column
  - Matrix with all zeros
  - Matrix with no zeros
  - Zero in first row/column

- **Common Mistakes:**
  - Setting zeros while finding zeros (corrupts data)
  - Not handling first row/column separately
  - Overwriting markers before using them

- **Why Process First Row/Column Last:**
  ```
  If we process them first, we lose the marker information
  stored in matrix[0][...] and matrix[...][0]
  ```

- **Visualization:**
  ```
  Original:
  [1, 1, 1]
  [1, 0, 1]
  [1, 1, 1]

  After marking (first row/col used as markers):
  [1, 0, 1]  ← column 1 needs to be zeroed
  [0, 0, 1]  ← row 1 needs to be zeroed
  [1, 1, 1]
  ↑
  row 1 needs to be zeroed

  After setting zeros:
  [1, 0, 1]
  [0, 0, 0]
  [1, 0, 1]
  ```

- **Similar Problems:**
  - Spiral Matrix
  - Rotate Image
  - Game of Life (similar in-place marking technique)

- **Alternative Marker Value:**
  - Could use a special value (like Integer.MIN_VALUE) if we know it won't appear
  - But using first row/column is more elegant and works for all values
