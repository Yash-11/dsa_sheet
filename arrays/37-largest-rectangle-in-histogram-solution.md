# Largest Rectangle in Histogram

## Problem Description

Given an array of integers `heights` representing the histogram's bar heights where each bar's width is 1, find the area of the largest rectangle that can be formed within the histogram.

**Constraints:**
- 1 <= heights.length <= 10^5
- 0 <= heights[i] <= 10^4

---

## Examples

### Example 1:
```
Input: heights = [2,1,5,6,2,3]
Output: 10
Explanation: The largest rectangle is formed by bars of height 5 and 6 (indices 2-3), giving area 5*2=10.
```

### Example 2:
```
Input: heights = [2,4]
Output: 4
Explanation: A rectangle of height 2 spanning both bars gives area 4; height 4 spanning one bar also gives 4.
```

---

## Approach/Intuition

**Brute Force:** For every bar, expand left and right while the bar height is a valid lower bound, computing area — O(n²) time.

**Optimal Approach (Monotonic Increasing Stack, O(n)):**
- For each bar, the maximum rectangle that uses it as the limiting (shortest) height extends from the nearest shorter bar on its left to the nearest shorter bar on its right.
- Use a stack that maintains indices of bars in increasing order of height. When we encounter a bar shorter than the one at the top of the stack, we know the popped bar's rectangle boundary on the right is the current index.
- The left boundary is whatever index is now at the top of the stack after popping (or -1 if the stack is empty).
- Width = `rightBoundary - leftBoundary - 1`; area = `height[popped] * width`.
- Push a sentinel bar of height 0 at the end to force all remaining bars in the stack to be resolved.

**Key Insight:** The monotonic stack lets us determine, for every bar, its nearest-smaller-to-the-left and nearest-smaller-to-the-right in a single linear pass, which are exactly the boundaries needed to compute its maximal rectangle.

---

## Algorithm Steps

1. Initialize an empty stack (storing indices) and `maxArea = 0`.
2. Iterate `i` from `0` to `n` (using height `0` for the virtual bar at index `n` to flush the stack):
   - While the stack is not empty and `heights[stack.top()] >= currentHeight`:
     - Pop the top index as `height`.
     - Compute `width = stack.isEmpty() ? i : i - stack.top() - 1`.
     - Update `maxArea = max(maxArea, heights[height] * width)`.
   - Push `i` onto the stack.
3. Return `maxArea`.

---

## Java Solution

```java
import java.util.*;

class Solution {
    public int largestRectangleArea(int[] heights) {
        Deque<Integer> stack = new ArrayDeque<>();
        int maxArea = 0;
        int n = heights.length;

        for (int i = 0; i <= n; i++) {
            // Use height 0 for the virtual bar past the end to flush the stack
            int currentHeight = (i == n) ? 0 : heights[i];

            while (!stack.isEmpty() && heights[stack.peek()] >= currentHeight) {
                int height = heights[stack.pop()];
                int width = stack.isEmpty() ? i : i - stack.peek() - 1;
                maxArea = Math.max(maxArea, height * width);
            }

            stack.push(i);
        }

        return maxArea;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Each index is pushed onto the stack exactly once and popped at most once.

**Space Complexity:** O(n)
- The stack can hold up to n indices in the worst case (e.g., a strictly increasing histogram).

---

## Additional Notes

- **Edge Cases:**
  - Single bar → area equals that bar's height.
  - Strictly increasing heights → largest rectangle found only when the sentinel flushes the stack.
  - Strictly decreasing heights → each bar resolves immediately against the next shorter one.
  - All bars the same height → largest rectangle spans the entire histogram.

- **Common Mistakes:**
  - Forgetting the sentinel (virtual bar of height 0) at the end, which leaves bars still in the stack unresolved.
  - Incorrectly computing width when the stack becomes empty after popping (should use `i`, not `i - (-1) - 1`, though they're equivalent — the point is to handle the empty-stack case explicitly).

- **Alternative Approaches:**
  - Precompute `leftSmaller[]` and `rightSmaller[]` arrays using two separate monotonic stack passes, then compute area for each bar — same O(n) complexity, slightly more code but sometimes easier to reason about than the single-pass version.
