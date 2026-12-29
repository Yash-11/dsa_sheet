# Maximum Sum Subarray of Size K

## Problem Description

Given an array of integers `arr` and a positive integer `k`, find the maximum sum of any contiguous subarray of size exactly `k`.

**Constraints:**
- 1 <= arr.length <= 10^5
- 1 <= k <= arr.length
- -10^4 <= arr[i] <= 10^4

---

## Examples

### Example 1:
```
Input: arr = [2, 1, 5, 1, 3, 2], k = 3
Output: 9
Explanation: Subarray [5, 1, 3] has the maximum sum of 9
```

### Example 2:
```
Input: arr = [2, 3, 4, 1, 5], k = 2
Output: 7
Explanation: Subarray [3, 4] has the maximum sum of 7
```

### Example 3:
```
Input: arr = [1, 1, 1, 1, 1], k = 5
Output: 5
Explanation: The only subarray of size 5 is the whole array, sum = 5
```

---

## Approach/Intuition

**Brute force** would compute the sum of every subarray of size `k` independently, re-summing `k` elements each time, giving O(n * k) time. But there's a lot of wasted, repeated work: consecutive windows of size `k` overlap in `k - 1` elements.

**Key Insight:** Instead of recomputing the sum from scratch for every window, maintain a **running sum** for a window of fixed size `k`. When the window slides one position to the right:
- We **add** the new element entering the window (`arr[right]`)
- We **subtract** the element leaving the window (`arr[left]`)

This turns each slide into O(1) work instead of O(k) work.

**Why sliding window works here:** Because the window size is fixed at `k`, we can maintain the invariant "the window always has exactly `k` elements" by moving both `left` and `right` pointers together once the window first reaches size `k`. This is the simplest form of sliding window — a **fixed-size window**.

---

## Algorithm Steps

1. Compute the sum of the first `k` elements (the initial window) — this is our first candidate maximum
2. Set `windowSum` to this initial sum, and `maxSum = windowSum`
3. Slide the window from index `k` to the end of the array:
   - Add the incoming element `arr[right]` to `windowSum`
   - Subtract the outgoing element `arr[right - k]` from `windowSum`
   - Update `maxSum = Math.max(maxSum, windowSum)`
4. Return `maxSum`

---

## Java Solution

**Sliding Window - O(n)**
```java
class Solution {
    public int maxSum(int[] arr, int k) {
        int n = arr.length;

        // Step 1: compute sum of the first window of size k
        int windowSum = 0;
        for (int i = 0; i < k; i++) {
            windowSum += arr[i];
        }

        int maxSum = windowSum;

        // Step 2: slide the window across the rest of the array
        for (int right = k; right < n; right++) {
            windowSum += arr[right];        // add the new element entering the window
            windowSum -= arr[right - k];    // remove the element leaving the window
            maxSum = Math.max(maxSum, windowSum);
        }

        return maxSum;
    }
}
```

**Brute Force (for comparison, not optimal)**
```java
class Solution {
    public int maxSum(int[] arr, int k) {
        int n = arr.length;
        int maxSum = Integer.MIN_VALUE;

        // Try every possible starting index for a window of size k
        for (int start = 0; start + k <= n; start++) {
            int currentSum = 0;
            // Recompute the sum of this window from scratch (wasteful)
            for (int i = start; i < start + k; i++) {
                currentSum += arr[i];
            }
            maxSum = Math.max(maxSum, currentSum);
        }

        return maxSum;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Sliding window: computing the initial window is O(k), and sliding across the remaining `n - k` positions is O(1) per step, giving O(n) total
- Brute force: O(n * k), since each of the O(n) windows costs O(k) to sum

**Space Complexity:** O(1)
- Only a constant number of variables (`windowSum`, `maxSum`, loop indices) are used regardless of input size

---

## Additional Notes

- **Edge Cases:**
  - `k == arr.length`: only one window exists (the whole array)
  - `k == 1`: the answer is simply the maximum element in the array
  - Array with all negative numbers: the "maximum" sum will still be the least negative window sum
  - Array with all identical elements: every window has the same sum

- **Common Mistakes:**
  - Recomputing the window sum from scratch on every slide instead of incrementally updating it (defeats the purpose of the sliding window optimization)
  - Off-by-one errors when computing the outgoing index (should be `right - k`, not `right - k + 1` or `right - k - 1`)
  - Forgetting to initialize `maxSum` with the first window's sum before starting the loop, leading to incorrect results if all sums happen to be smaller than a default of 0
  - Iterating `right` incorrectly, e.g., starting from `k - 1` instead of `k`

- **Visualization:**
  ```
  arr = [2, 1, 5, 1, 3, 2], k = 3

  Initial window [2,1,5]: windowSum = 8, maxSum = 8

  Slide right=3 (arr[3]=1 enters, arr[0]=2 leaves):
    windowSum = 8 + 1 - 2 = 7, maxSum = 8

  Slide right=4 (arr[4]=3 enters, arr[1]=1 leaves):
    windowSum = 7 + 3 - 1 = 9, maxSum = 9

  Slide right=5 (arr[5]=2 enters, arr[2]=5 leaves):
    windowSum = 9 + 2 - 5 = 6, maxSum = 9

  Result: 9  (from window [5,1,3])
  ```

- **Alternative Approaches:**
  - Prefix sum array: precompute prefix sums so any window sum is `prefix[right] - prefix[left - 1]` in O(1) after O(n) preprocessing — conceptually similar cost to the sliding window but uses O(n) extra space instead of O(1)

- **Similar Problems:**
  - Maximum Average Subarray I
  - Grumpy Bookstore Owner
  - Sliding Window Maximum
  - Minimum Size Subarray Sum

- **Follow-up:**
  - What if `k` could vary and you needed the max sum for many different values of `k`? (Consider precomputing prefix sums)
  - What if you needed the maximum sum subarray of size *at most* k instead of *exactly* k? (Different formulation, often combined with variable-size sliding window)
