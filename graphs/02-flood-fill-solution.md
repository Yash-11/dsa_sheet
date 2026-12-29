# Flood Fill

## Problem Description

You are given an image represented by an `m x n` grid of integers `image`, where `image[i][j]` represents the pixel value. You are also given three integers `sr`, `sc`, and `color`. Perform a flood fill starting from pixel `(sr, sc)`: change the color of the starting pixel and every pixel connected to it (4-directionally) with the same original color, to `color`. Return the modified image.

**Constraints:**
- m == image.length, n == image[i].length
- 1 <= m, n <= 50
- 0 <= image[i][j], color < 2^16
- 0 <= sr < m, 0 <= sc < n

---

## Examples

### Example 1:
```
Input: image = [[1,1,1],[1,1,0],[1,0,1]], sr = 1, sc = 1, color = 2
Output: [[2,2,2],[2,2,0],[2,0,1]]
Explanation: The pixel at (1,1) and all connected pixels with the same original color (1) are repainted to 2.
```

### Example 2:
```
Input: image = [[0,0,0],[0,0,0]], sr = 0, sc = 0, color = 0
Output: [[0,0,0],[0,0,0]]
Explanation: The new color is the same as the starting pixel's color, so nothing changes (avoid infinite loop here).
```

---

## Approach/Intuition

- This is a direct application of DFS/BFS flood-fill, identical in spirit to "Number of Islands" but repainting instead of counting.
- Starting from `(sr, sc)`, recursively (or iteratively via BFS) visit every 4-directionally connected pixel that shares the **original** color, repainting each to the new `color`.
- Must guard against the case where `color == originalColor`: without a check, this would cause infinite recursion since every repainted pixel would still match the "target color" condition.

**Key Insight:** Capture the `originalColor` before making any changes, and stop recursing/expanding if the new color equals the original color, since repainting would then never terminate.

---

## Algorithm Steps

1. Let `originalColor = image[sr][sc]`.
2. If `originalColor == color`, return `image` unchanged (avoids infinite recursion).
3. Run DFS/BFS from `(sr, sc)`:
   - If out of bounds or `image[r][c] != originalColor`, stop this branch.
   - Set `image[r][c] = color`.
   - Recurse/enqueue into all 4 neighbors.
4. Return the modified `image`.

---

## Java Solution

```java
class Solution {
    public int[][] floodFill(int[][] image, int sr, int sc, int color) {
        int originalColor = image[sr][sc];

        // Avoid infinite recursion if new color equals the original color
        if (originalColor == color) {
            return image;
        }

        dfs(image, sr, sc, originalColor, color);
        return image;
    }

    private void dfs(int[][] image, int r, int c, int originalColor, int newColor) {
        int rows = image.length, cols = image[0].length;

        if (r < 0 || r >= rows || c < 0 || c >= cols || image[r][c] != originalColor) {
            return;
        }

        image[r][c] = newColor;

        dfs(image, r + 1, c, originalColor, newColor);
        dfs(image, r - 1, c, originalColor, newColor);
        dfs(image, r, c + 1, originalColor, newColor);
        dfs(image, r, c - 1, originalColor, newColor);
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(m * n)
- In the worst case, every pixel shares the original color and gets visited once.

**Space Complexity:** O(m * n)
- Worst-case recursion stack depth if the whole image is one connected region.

---

## Additional Notes

- **Edge Cases:**
  - `color == originalColor` (must return immediately to avoid infinite loop).
  - Single-pixel image.
  - Starting pixel has no same-colored neighbors (only that one pixel changes).
- **Common Mistakes:**
  - Forgetting the `originalColor == color` guard, causing infinite recursion/stack overflow.
  - Checking against the **new** color instead of the **original** color when deciding whether to continue the flood fill.
- **Alternative Approaches:**
  - **BFS with a queue** for an iterative solution, useful when recursion depth could exceed the call stack limit on large images.
