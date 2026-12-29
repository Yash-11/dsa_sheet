# Rotate Image (90 degrees)

## Problem Description

You are given an `n x n` 2D matrix representing an image. Rotate the image by 90 degrees clockwise, in-place (you must not allocate another 2D matrix).

**Constraints:**
- n == matrix.length == matrix[i].length
- 1 <= n <= 20
- -1000 <= matrix[i][j] <= 1000

---

## Examples

### Example 1:
```
Input: matrix = [[1,2,3],[4,5,6],[7,8,9]]
Output: [[7,4,1],[8,5,2],[9,6,3]]
```

### Example 2:
```
Input: matrix = [[5,1],[2,4]]
Output: [[2,5],[4,1]]
```

---

## Approach/Intuition

**Key Mathematical Fact:** Rotating a matrix 90° clockwise is equivalent to:
1. Transposing the matrix (swap `matrix[i][j]` with `matrix[j][i]`), then
2. Reversing each row.

This is because transposing flips the matrix across its main diagonal, and reversing each row then flips it horizontally — the composition of these two reflections is exactly a 90° clockwise rotation.

**Why in-place works:** Transpose only swaps elements within the same matrix, and reversing rows is a simple two-pointer swap — no extra matrix is needed.

---

## Algorithm Steps

1. **Transpose:** For each `i` from `0` to `n-1` and `j` from `i+1` to `n-1`, swap `matrix[i][j]` with `matrix[j][i]`.
2. **Reverse each row:** For each row, use two pointers from both ends to reverse it in-place.

---

## Java Solution

```java
class Solution {
    public void rotate(int[][] matrix) {
        int n = matrix.length;

        // Step 1: Transpose the matrix (swap across main diagonal)
        for (int i = 0; i < n; i++) {
            for (int j = i + 1; j < n; j++) {
                int temp = matrix[i][j];
                matrix[i][j] = matrix[j][i];
                matrix[j][i] = temp;
            }
        }

        // Step 2: Reverse each row
        for (int i = 0; i < n; i++) {
            int left = 0, right = n - 1;
            while (left < right) {
                int temp = matrix[i][left];
                matrix[i][left] = matrix[i][right];
                matrix[i][right] = temp;
                left++;
                right--;
            }
        }
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n²)
- We visit every cell once during transpose and once during row reversal.

**Space Complexity:** O(1)
- All swaps are done in-place; no auxiliary matrix is used.

---

## Additional Notes

- **Edge Cases:**
  - 1x1 matrix → no change needed.
  - Matrix with all identical values → rotation is a no-op visually but the algorithm still runs correctly.

- **Common Mistakes:**
  - Transposing the full matrix (i from 0 to n-1, j from 0 to n-1) instead of only the upper triangle — this would swap elements back and cancel the transpose.
  - Confusing clockwise vs counter-clockwise rotation (for counter-clockwise: reverse columns first, then transpose, or transpose then reverse each column).

- **Alternative Approaches:**
  - Layer-by-layer rotation: rotate elements 4 at a time in concentric square rings — also O(n²) time, O(1) space, but more error-prone to implement correctly.
