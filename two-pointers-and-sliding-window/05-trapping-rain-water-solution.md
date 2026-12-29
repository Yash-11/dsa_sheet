# Trapping Rain Water

## Problem Description

Given `n` non-negative integers representing an elevation map where the width of each bar is `1`, compute how much water it can trap after raining.

**Constraints:**
- n == height.length
- 1 <= n <= 2 * 10^4
- 0 <= height[i] <= 10^5

---

## Examples

### Example 1:
```
Input: height = [0,1,0,2,1,0,1,3,2,1,2,1]
Output: 6
Explanation: The elevation map traps 6 units of water (as shown by the blue sections in the classic diagram of this problem).
```

### Example 2:
```
Input: height = [4,2,0,3,2,5]
Output: 9
Explanation: The bars form basins that together hold 9 units of water.
```

### Example 3:
```
Input: height = [3,3,3]
Output: 0
Explanation: A flat surface (or a strictly increasing/decreasing one) traps no water since there is nowhere for water to be held on both sides.
```

---

## Approach/Intuition

**Core Idea:** The amount of water trapped above any bar at index `i` is determined entirely by the tallest bar to its left and the tallest bar to its right:

```
water[i] = max(0, min(maxLeft[i], maxRight[i]) - height[i])
```

Water is trapped like it's held in a container whose walls are the tallest bars seen so far on each side — the water level at position `i` is capped by the **shorter** of the two walls (the taller wall doesn't matter beyond that, water simply spills to the shorter side's level).

**Naive version (prefix/suffix max arrays):** Precompute `maxLeft[i]` (tallest bar from the start up to `i`) and `maxRight[i]` (tallest bar from `i` to the end) in two passes, then a third pass sums `min(maxLeft[i], maxRight[i]) - height[i]` for every index. This is O(n) time but O(n) extra space.

**Two-Pointer Optimization:** We can compute the same result in O(1) space by observing that we don't need the *exact* `maxLeft[i]` and `maxRight[i]` simultaneously — we only need to know which one is smaller, because that's the side determining the trapped water at the current position.

**Key Insight:** Maintain `left`/`right` pointers and running maxima `leftMax`/`rightMax`. If `leftMax < rightMax`, then the water level at `left` is *definitely* capped by `leftMax` (since there's some bar of height `rightMax >= leftMax` somewhere to the right, even if we haven't scanned all the way there, so the right wall is guaranteed tall enough not to be the limiting factor). This lets us safely process `left` immediately and advance it, without knowing the exact rightmost maximum yet. Symmetric logic applies when `rightMax <= leftMax`.

---

## Algorithm Steps

**Two-pointer version:**
1. Initialize `left = 0`, `right = n - 1`, `leftMax = 0`, `rightMax = 0`, `totalWater = 0`
2. While `left < right`:
   - If `height[left] < height[right]`:
     - If `height[left] >= leftMax`, update `leftMax = height[left]` (new tallest wall so far, no water trapped here)
     - Else add `leftMax - height[left]` to `totalWater`
     - Increment `left`
   - Else:
     - If `height[right] >= rightMax`, update `rightMax = height[right]`
     - Else add `rightMax - height[right]` to `totalWater`
     - Decrement `right`
3. Return `totalWater`

---

## Java Solution

**Two-Pointer Approach (Optimal, O(1) space)**
```java
class Solution {
    public int trap(int[] height) {
        int n = height.length;
        if (n < 3) {
            return 0; // Need at least 3 bars to trap any water
        }

        int left = 0;
        int right = n - 1;
        int leftMax = 0;
        int rightMax = 0;
        int totalWater = 0;

        while (left < right) {
            if (height[left] < height[right]) {
                // The right side has a bar at least as tall as height[right],
                // which is already >= height[left], so leftMax safely bounds
                // the water level at position `left`.
                if (height[left] >= leftMax) {
                    leftMax = height[left]; // New tallest wall on the left, no water here
                } else {
                    totalWater += leftMax - height[left]; // Water trapped above this bar
                }
                left++;
            } else {
                if (height[right] >= rightMax) {
                    rightMax = height[right];
                } else {
                    totalWater += rightMax - height[right];
                }
                right--;
            }
        }

        return totalWater;
    }
}
```

**Prefix/Suffix Max Arrays (Alternative, O(n) space, easier to understand first)**
```java
class Solution {
    public int trap(int[] height) {
        int n = height.length;
        if (n < 3) {
            return 0;
        }

        int[] maxLeft = new int[n];
        int[] maxRight = new int[n];

        // Build prefix max: tallest bar from the start up to i (inclusive)
        maxLeft[0] = height[0];
        for (int i = 1; i < n; i++) {
            maxLeft[i] = Math.max(maxLeft[i - 1], height[i]);
        }

        // Build suffix max: tallest bar from i (inclusive) to the end
        maxRight[n - 1] = height[n - 1];
        for (int i = n - 2; i >= 0; i--) {
            maxRight[i] = Math.max(maxRight[i + 1], height[i]);
        }

        // Water above each bar is capped by the shorter surrounding wall
        int totalWater = 0;
        for (int i = 0; i < n; i++) {
            totalWater += Math.min(maxLeft[i], maxRight[i]) - height[i];
        }

        return totalWater;
    }
}
```

**Monotonic Stack Approach (Alternative, computes water "layer by layer")**
```java
import java.util.ArrayDeque;
import java.util.Deque;

class Solution {
    public int trap(int[] height) {
        Deque<Integer> stack = new ArrayDeque<>(); // stores indices, decreasing heights
        int totalWater = 0;
        int i = 0;

        while (i < height.length) {
            while (!stack.isEmpty() && height[i] > height[stack.peek()]) {
                int top = stack.pop();
                if (stack.isEmpty()) {
                    break; // No left wall to trap water against
                }
                int distance = i - stack.peek() - 1;
                int boundedHeight = Math.min(height[i], height[stack.peek()]) - height[top];
                totalWater += distance * boundedHeight;
            }
            stack.push(i);
            i++;
        }

        return totalWater;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Two-pointer version: single pass, `left` and `right` together traverse the array once
- Prefix/suffix version: three separate O(n) passes
- Monotonic stack version: each index is pushed and popped at most once

**Space Complexity:**
- Two-pointer version: **O(1)** — only a handful of scalar variables
- Prefix/suffix version: **O(n)** — two auxiliary arrays of size `n`
- Monotonic stack version: **O(n)** worst case for the stack

---

## Additional Notes

- **Edge Cases:**
  - Fewer than 3 bars → cannot trap any water, return 0 immediately
  - Strictly increasing or strictly decreasing heights → no water trapped (no basin exists)
  - All bars the same height → no water trapped (flat surface)
  - Very tall bars at both ends with a deep valley in between → tests that the algorithm correctly uses the *smaller* of the two maxima

- **Common Mistakes:**
  - Using `max(maxLeft, maxRight)` instead of `min(...)` — water is capped by the shorter wall, not the taller one
  - In the two-pointer version, updating `leftMax`/`rightMax` and adding to `totalWater` in the wrong order (should update the max *before* checking against it — or equivalently, add water only when the current bar is strictly less than the running max)
  - Trying to move the pointer with the *taller* current bar instead of the shorter one — this breaks the invariant that guarantees correctness
  - Off-by-one errors in the prefix/suffix array construction (forgetting to initialize `maxLeft[0]`/`maxRight[n-1]`)

- **Visualization:**
  ```
  height = [0,1,0,2,1,0,1,3,2,1,2,1]

  Elevation map (# = bar, ~ = trapped water):
  3         #
  2     #   ##~##
  1   #~#~###~####~#
  0 #~#~#~#~#~#~#~#~#

  Total trapped water = 6
  ```

  ```
  Two-pointer trace (partial):
  left=0(0), right=11(1): height[left] < height[right] -> leftMax=max(0,0)=0, left++
  left=1(1), right=11(1): tie -> go into "else" branch -> rightMax=max(0,1)=1, right--
  left=1(1), right=10(2): height[left]<height[right] -> leftMax=max(0,1)=1, left++
  left=2(0), right=10(2): height[left]<height[right] -> 0 < leftMax(1) -> water += 1-0=1, left++
  ... continues until left meets right, accumulating totalWater = 6
  ```

- **Alternative Approaches:**
  - Prefix/suffix max arrays: O(n) time, O(n) space — most intuitive starting point
  - Monotonic decreasing stack: O(n) time, O(n) space — processes water "layer by layer" horizontally instead of bar by bar
  - Dynamic programming with memoized max lookups — conceptually the same as the prefix/suffix approach

- **Similar Problems:**
  - Container With Most Water
  - Trapping Rain Water II (2D version)
  - Largest Rectangle in Histogram
  - Product of Array Except Self (similar prefix/suffix pattern)

- **Follow-up:**
  - How would you solve the 2D version (Trapping Rain Water II) where the elevation map is a grid? (Requires a min-heap / priority-queue based BFS from the boundary inward, since two-pointers don't generalize to 2D)
  - How would you handle streaming input where you can't see the whole array at once? (The prefix/suffix approach needs the full array; the two-pointer approach also needs both ends known upfront, so a true streaming solution would need a different strategy, e.g. processing from both ends of a buffered window)
