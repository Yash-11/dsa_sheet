# Container With Most Water

## Problem Description

You are given an integer array `height` of length `n`. There are `n` vertical lines drawn such that the two endpoints of the `i`-th line are `(i, 0)` and `(i, height[i])`.

Find two lines that, together with the x-axis, form a container that holds the most water. Return the maximum amount of water a container can store.

**Constraints:**
- n == height.length
- 2 <= n <= 10^5
- 0 <= height[i] <= 10^4

---

## Examples

### Example 1:
```
Input: height = [1,8,6,2,5,4,8,3,7]
Output: 49
Explanation: Lines at index 1 (height 8) and index 8 (height 7) form a container of width 7 and height min(8,7)=7, area = 49.
```

### Example 2:
```
Input: height = [1,1]
Output: 1
Explanation: Only one pair available: width 1, height min(1,1)=1, area = 1.
```

---

## Approach/Intuition

**Brute Force:** Try every pair `(i, j)` and compute `min(height[i], height[j]) * (j - i)` — O(n²).

**Optimal Approach (Two Pointers):**
- Start with the widest possible container: `left = 0`, `right = n - 1`.
- The area is limited by the shorter of the two lines, so moving the pointer at the **taller** line inward can never increase the area (width only shrinks, and height is still capped by the same short line or an even shorter one).
- Therefore, always move the pointer at the **shorter** line inward, hoping to find a taller line that compensates for the reduced width.
- Track the maximum area seen at each step.

**Key Insight:** Since width only decreases as pointers converge, we should discard the pointer that cannot possibly produce a bigger container — the one with the smaller height.

---

## Algorithm Steps

1. Initialize `left = 0`, `right = n - 1`, `maxArea = 0`.
2. While `left < right`:
   - Compute `width = right - left` and `h = min(height[left], height[right])`.
   - Update `maxArea = max(maxArea, width * h)`.
   - If `height[left] < height[right]`, increment `left`; otherwise decrement `right`.
3. Return `maxArea`.

---

## Java Solution

```java
class Solution {
    public int maxArea(int[] height) {
        int left = 0, right = height.length - 1;
        int maxArea = 0;

        while (left < right) {
            int width = right - left;
            int h = Math.min(height[left], height[right]);
            maxArea = Math.max(maxArea, width * h);

            // Move the pointer at the shorter line inward
            if (height[left] < height[right]) {
                left++;
            } else {
                right--;
            }
        }

        return maxArea;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Each pointer moves inward at most n times total; the loop runs at most n-1 times.

**Space Complexity:** O(1)
- Only a constant number of variables are used.

---

## Additional Notes

- **Edge Cases:**
  - All heights equal → area determined purely by width, achieved at the first comparison.
  - Array with a `0` height line — contributes 0 area for any pair including it.
  - Strictly increasing or decreasing heights.

- **Common Mistakes:**
  - Moving both pointers simultaneously, which can skip over the optimal pair.
  - Moving the taller pointer instead of the shorter one — this discards potentially better configurations.

- **Alternative Approaches:**
  - Brute force O(n²): fine for small inputs, but too slow for n up to 10^5.
