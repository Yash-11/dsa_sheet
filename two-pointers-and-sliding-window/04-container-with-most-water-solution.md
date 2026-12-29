# Container With Most Water

## Problem Description

You are given an integer array `height` of length `n`. There are `n` vertical lines drawn such that the two endpoints of the `i`th line are `(i, 0)` and `(i, height[i])`.

Find two lines that together with the x-axis form a container, such that the container contains the most water.

Return the maximum amount of water a container can store.

Notice that you may not slant the container.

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
Explanation: The lines at index 1 (height 8) and index 8 (height 7) form the container with the most water.
The area is min(8, 7) * (8 - 1) = 7 * 7 = 49.
```

### Example 2:
```
Input: height = [1,1]
Output: 1
Explanation: The only container is formed by both lines: min(1,1) * (1-0) = 1.
```

### Example 3:
```
Input: height = [4,3,2,1,4]
Output: 16
Explanation: The two lines of height 4 (indices 0 and 4) form the widest and tallest possible container: min(4,4) * (4-0) = 16.
```

---

## Approach/Intuition

The brute force checks every pair of lines in O(n^2). The two-pointer trick reduces this to O(n) by making a greedy, provably-correct choice about which pointer to move at each step.

**Key Insight:** Start with the widest possible container — the leftmost and rightmost lines. The area of any container is `min(height[left], height[right]) * (right - left)`. As we move the pointers inward, the width can only shrink, so the *only* way to potentially find a larger area is if the height increases enough to compensate. Since area is capped by the **shorter** of the two lines, moving the **taller** line inward can never help: the width shrinks and the limiting height is still bounded by the shorter line (or gets worse). So the only line worth moving is the **shorter** one — moving it is the only way a taller line might be discovered that could increase the area despite the reduced width.

**Why we never miss the optimal answer:** Suppose `height[left] <= height[right]`. Every container using `left` paired with any line between `left+1` and `right` has width `<= right - left` and height bounded by `height[left]` (since `height[left]` is the shorter side against `right`, and any inner line paired with `left` still has area `<= height[left] * (right - left)`, which is exactly the area we just computed). So no container using `left` with anything to the left of `right` can beat what we already checked — it's safe to discard `left` and move inward.

---

## Algorithm Steps

1. Initialize `left = 0`, `right = n - 1`, and `maxArea = 0`
2. While `left < right`:
   - Compute the current area: `min(height[left], height[right]) * (right - left)`
   - Update `maxArea` if this area is larger
   - Move the pointer at the **shorter** line inward (`left++` if `height[left] < height[right]`, otherwise `right--`)
3. Return `maxArea` once the pointers meet

---

## Java Solution

**Two-Pointer Approach (Optimal)**
```java
class Solution {
    public int maxArea(int[] height) {
        int left = 0;
        int right = height.length - 1;
        int maxArea = 0;

        while (left < right) {
            int width = right - left;
            int minHeight = Math.min(height[left], height[right]);
            int currentArea = minHeight * width;

            maxArea = Math.max(maxArea, currentArea);

            // Always move the pointer at the shorter line - it's the only
            // one that could possibly lead to a larger area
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

**Brute Force (for comparison)**
```java
class Solution {
    public int maxArea(int[] height) {
        int maxArea = 0;
        int n = height.length;

        // O(n^2) - check every pair of lines
        for (int i = 0; i < n; i++) {
            for (int j = i + 1; j < n; j++) {
                int width = j - i;
                int minHeight = Math.min(height[i], height[j]);
                maxArea = Math.max(maxArea, minHeight * width);
            }
        }

        return maxArea;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Each step moves either `left` forward or `right` backward
- The pointers can move a combined total of at most `n` times before they meet, so the loop runs at most `n` times

**Space Complexity:** O(1)
- Only a few integer variables (`left`, `right`, `maxArea`) are used — no auxiliary data structures

---

## Additional Notes

- **Edge Cases:**
  - Exactly two lines → the only possible container is between them
  - All lines the same height → area is maximized by taking the full width
  - A single very tall line surrounded by short lines → the tall line alone contributes nothing without a wide enough partner
  - Lines with height `0` → contribute zero area for any container using them as the limiting side

- **Common Mistakes:**
  - Moving both pointers at once, or moving the taller pointer — this can skip over the true optimal pair
  - Forgetting that area is limited by the **shorter** line, not the average or the taller line
  - Using `<=` instead of `<` when comparing heights to decide which pointer to move (doesn't break correctness but is worth being intentional about — moving right on ties is an arbitrary but valid choice)
  - Off-by-one on width calculation — width is `right - left`, not `right - left + 1` (line positions, not index counts)

- **Visualization:**
  ```
  height = [1,8,6,2,5,4,8,3,7]
              0 1 2 3 4 5 6 7 8  (indices)

  left=0(1), right=8(7): area=min(1,7)*8=8   -> move left (shorter)
  left=1(8), right=8(7): area=min(8,7)*7=49  -> move right (shorter)  [BEST]
  left=1(8), right=7(3): area=min(8,3)*6=18  -> move right (shorter)
  left=1(8), right=6(8): area=min(8,8)*5=40  -> move right (tie, move right)
  left=1(8), right=5(4): area=min(8,4)*4=16  -> move right (shorter)
  left=1(8), right=4(5): area=min(8,5)*3=15  -> move right (shorter)
  left=1(8), right=3(2): area=min(8,2)*2=4   -> move right (shorter)
  left=1(8), right=2(6): area=min(8,6)*1=6   -> move right (shorter)
  left=1, right=1: loop ends

  Maximum area found: 49
  ```

- **Alternative Approaches:**
  - Brute force checking every pair: O(n^2) time, O(1) space — correct but too slow for `n` up to `10^5`
  - No known approach beats O(n) for this problem since every line must be examined at least once

- **Similar Problems:**
  - Trapping Rain Water
  - Largest Rectangle in Histogram
  - Two Sum II - Input Array Is Sorted (same two-pointer narrowing shape)

- **Follow-up:**
  - What if the container could be slanted? (Different geometry problem entirely, not solvable with this two-pointer trick)
  - What if we needed the actual pair of indices, not just the max area? (Track `bestLeft`/`bestRight` alongside `maxArea` during the same scan)
