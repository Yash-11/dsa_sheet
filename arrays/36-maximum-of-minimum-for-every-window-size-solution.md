# Maximum of Minimum for Every Window Size

## Problem Description

Given an array `nums` of `n` integers, for every window size `k` from `1` to `n`, find the maximum value among the minimums of all windows of that size. Return an array `result` of size `n` where `result[k-1]` is the answer for window size `k`.

**Constraints:**
- 1 <= nums.length <= 10^5
- -10^9 <= nums[i] <= 10^9

---

## Examples

### Example 1:
```
Input: nums = [10,20,30,50,10,70,30]
Output: [70,30,20,10,10,10,10]
Explanation: For window size 1, the max of all single-element "minimums" is 70. For window size 2, the best window minimum is 30 (from [20,30] or others), etc.
```

### Example 2:
```
Input: nums = [10,20,30]
Output: [30,20,10]
```

---

## Approach/Intuition

**Brute Force:** For every window size `k`, slide a window of that size across the array and track the minimum — O(n²) total.

**Optimal Approach (Previous/Next Smaller Element using Monotonic Stack, O(n)):**
- For each element `nums[i]`, determine the maximum-length window in which `nums[i]` is the **minimum** element. This window spans from just after the previous smaller element to just before the next smaller element.
- Compute `prevSmaller[i]` = index of the nearest element to the left that is smaller than `nums[i]` (or `-1` if none).
- Compute `nextSmaller[i]` = index of the nearest element to the right that is smaller than `nums[i]` (or `n` if none).
- The window length for which `nums[i]` can be the minimum is `len = nextSmaller[i] - prevSmaller[i] - 1`.
- Update `answer[len] = max(answer[len], nums[i])` — this says "for window size `len`, `nums[i]` is a candidate minimum achievable."
- Since a value that's the minimum for window size `len` is also a valid (possibly not tightest, but still achievable) minimum for any smaller window size, propagate answers from larger window sizes down to smaller ones by taking a suffix maximum: `answer[k] = max(answer[k], answer[k+1])` iterating `k` from `n-1` down to `1`.

**Key Insight:** Every element is the "tightest bound" minimum for exactly one maximal window size (determined by its nearest smaller neighbors on both sides), and larger windows' best values are always valid for smaller window sizes too, so a final suffix-max pass fills in all gaps.

---

## Algorithm Steps

1. Compute `prevSmaller[]` using a monotonic increasing stack (from left to right).
2. Compute `nextSmaller[]` using a monotonic increasing stack (from right to left).
3. Initialize `answer[]` of size `n+1` with all zeros (1-indexed by window size).
4. For each index `i`, compute `len = nextSmaller[i] - prevSmaller[i] - 1`, and set `answer[len] = max(answer[len], nums[i])`.
5. Propagate from larger to smaller window sizes: for `k` from `n-1` down to `1`, `answer[k] = max(answer[k], answer[k+1])`.
6. Return `answer[1..n]`.

---

## Java Solution

```java
import java.util.*;

class Solution {
    public int[] maxOfMinForEveryWindowSize(int[] nums) {
        int n = nums.length;
        int[] prevSmaller = new int[n];
        int[] nextSmaller = new int[n];
        Deque<Integer> stack = new ArrayDeque<>();

        // Previous smaller element index for each position
        for (int i = 0; i < n; i++) {
            while (!stack.isEmpty() && nums[stack.peek()] >= nums[i]) {
                stack.pop();
            }
            prevSmaller[i] = stack.isEmpty() ? -1 : stack.peek();
            stack.push(i);
        }
        stack.clear();

        // Next smaller element index for each position
        for (int i = n - 1; i >= 0; i--) {
            while (!stack.isEmpty() && nums[stack.peek()] >= nums[i]) {
                stack.pop();
            }
            nextSmaller[i] = stack.isEmpty() ? n : stack.peek();
            stack.push(i);
        }

        // answer[len] = best (max) minimum achievable for window size len
        int[] answer = new int[n + 1];
        for (int i = 0; i < n; i++) {
            int len = nextSmaller[i] - prevSmaller[i] - 1;
            answer[len] = Math.max(answer[len], nums[i]);
        }

        // Propagate: a value valid for a larger window is valid for smaller windows too
        for (int k = n - 1; k >= 1; k--) {
            answer[k] = Math.max(answer[k], answer[k + 1]);
        }

        return Arrays.copyOfRange(answer, 1, n + 1);
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Computing `prevSmaller`/`nextSmaller` each takes O(n) using a monotonic stack (each index is pushed and popped at most once); the propagation pass is also O(n).

**Space Complexity:** O(n)
- For the stack and the `prevSmaller`, `nextSmaller`, and `answer` arrays.

---

## Additional Notes

- **Edge Cases:**
  - Strictly increasing array → each element's "tightest" window grows to the right only.
  - Strictly decreasing array → each element's "tightest" window grows to the left only.
  - Array with duplicate values → careful use of `>=` in the stack comparisons prevents incorrect window boundaries.

- **Common Mistakes:**
  - Using `>` instead of `>=` (or vice versa) inconsistently between the previous/next smaller computations, which can double-count or mis-bound windows with duplicate values.
  - Forgetting the final suffix-max propagation step, which leaves gaps (window sizes with no directly-assigned value) at their initial value of 0.

- **Alternative Approaches:**
  - Sparse Table / Sliding Window Minimum with a deque for each window size: O(n) per window size, O(n²) total — much slower than the monotonic stack method.
