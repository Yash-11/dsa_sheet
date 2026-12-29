# Trapping Rain Water (two pointer / stack approach)

## Problem Description

Given `n` non-negative integers representing an elevation map where the width of each bar is 1, compute how much water it can trap after raining.

**Constraints:**
- n == height.length
- 1 <= n <= 2 * 10^5
- 0 <= height[i] <= 10^5

---

## Examples

### Example 1:
```
Input: height = [0,1,0,2,1,0,1,3,2,1,2,1]
Output: 6
```

### Example 2:
```
Input: height = [4,2,0,3,2,5]
Output: 9
```

---

## Approach/Intuition

The water trapped above index `i` equals `min(maxLeft[i], maxRight[i]) - height[i]`, where `maxLeft[i]` is the tallest bar to the left (inclusive) and `maxRight[i]` is the tallest bar to the right (inclusive).

**Prefix/Suffix Array Approach:** Precompute `maxLeft[]` and `maxRight[]` arrays, then sum `min(maxLeft[i], maxRight[i]) - height[i]` for every index — O(n) time, O(n) space.

**Optimal Approach (Two Pointers, O(1) space):**
- Use `left = 0`, `right = n-1`, and track `leftMax`, `rightMax` as running maxima from each side.
- At each step, move the pointer on the side with the **smaller** running max, because that side's water level is determined by its own running max (the other side is guaranteed to have an equal or taller max bounding it).
- If `height[left] < height[right]`: if `height[left] >= leftMax`, update `leftMax`; otherwise add `leftMax - height[left]` to the total. Then `left++`.
- Symmetric logic applies when moving `right`.

**Key Insight:** Whichever side has the smaller max height is the side whose trapped water is fully determined — the taller side guarantees enough of a wall regardless of its exact height, so we can safely process the shorter side first.

---

## Algorithm Steps

1. Initialize `left = 0`, `right = n-1`, `leftMax = 0`, `rightMax = 0`, `water = 0`.
2. While `left < right`:
   - If `height[left] < height[right]`:
     - If `height[left] >= leftMax`, update `leftMax = height[left]`; else add `leftMax - height[left]` to `water`.
     - Increment `left`.
   - Else:
     - If `height[right] >= rightMax`, update `rightMax = height[right]`; else add `rightMax - height[right]` to `water`.
     - Decrement `right`.
3. Return `water`.

---

## Java Solution

```java
class Solution {
    public int trap(int[] height) {
        int left = 0, right = height.length - 1;
        int leftMax = 0, rightMax = 0;
        int water = 0;

        while (left < right) {
            if (height[left] < height[right]) {
                if (height[left] >= leftMax) {
                    leftMax = height[left];
                } else {
                    water += leftMax - height[left];
                }
                left++;
            } else {
                if (height[right] >= rightMax) {
                    rightMax = height[right];
                } else {
                    water += rightMax - height[right];
                }
                right--;
            }
        }

        return water;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Each pointer moves inward once per step; total steps are bounded by n.

**Space Complexity:** O(1)
- Only a constant number of variables are used, unlike the prefix/suffix array approach.

---

## Additional Notes

- **Edge Cases:**
  - Strictly increasing or decreasing heights → no water trapped.
  - All bars the same height → no water trapped.
  - Array with fewer than 3 elements → no water can be trapped.

- **Common Mistakes:**
  - Moving the pointer on the taller side instead of the shorter side — this can produce incorrect results since the shorter side's bound isn't fully determined yet.
  - Off-by-one errors when comparing `height[left]`/`height[right]` against `leftMax`/`rightMax` (using `>` instead of `>=`, though both work here since equal values contribute 0 water either way).

- **Alternative Approaches:**
  - Monotonic stack: push indices with decreasing heights; when a taller bar is found, pop and compute trapped water layer by layer — O(n) time, O(n) space in the worst case.
  - Prefix/suffix max arrays: O(n) time, O(n) space — conceptually simpler but uses more memory than the two-pointer method.
