# Split Array Largest Sum

## Problem Description

Given an integer array `nums` and an integer `k`, split `nums` into `k` non-empty contiguous subarrays such that the largest sum among these subarrays is **minimized**. Return this minimized largest sum.

**Constraints:**
- 1 <= nums.length <= 1000
- 0 <= nums[i] <= 10^6
- 1 <= k <= min(50, nums.length)

---

## Examples

### Example 1:
```
Input: nums = [7,2,5,10,8], k = 2
Output: 18
Explanation: Split as [7,2,5] (sum=14) and [10,8] (sum=18); the largest sum is 18, minimized.
```

### Example 2:
```
Input: nums = [1,2,3,4,5], k = 2
Output: 9
Explanation: Split as [1,2,3,4] (sum=10) and [5] — better: [1,2,3] (6) and [4,5] (9), largest=9.
```

---

## Approach/Intuition

This problem is structurally identical to "Allocate Minimum Number of Pages" and "Capacity to Ship Packages Within D Days" — all three are the same binary-search-on-answer template: minimize the maximum sub-sum given a fixed number of contiguous groups.

- The minimum possible answer is `max(nums)` (a single element alone must fit in some subarray), and the maximum possible answer is `sum(nums)` (all elements in one subarray).
- As the "maximum sum per subarray" bound increases, the number of subarrays needed decreases — binary search on this monotonic relationship.
- **Feasibility check** for a candidate `maxSum`: greedily accumulate elements into the current subarray; whenever adding the next element would exceed `maxSum`, start a new subarray. Count the subarrays needed; feasible if `<= k`.

**Key Insight:** Recognizing this as the same pattern as book allocation / ship capacity problems means the solution transfers directly — only the variable names differ.

---

## Algorithm Steps

1. Set `low = max(nums)`, `high = sum(nums)`.
2. While `low < high`:
   - `mid = low + (high - low) / 2`.
   - If `subarraysNeeded(nums, mid) <= k`, `high = mid` (try smaller max).
   - Else, `low = mid + 1`.
3. Return `low`.

`subarraysNeeded(nums, maxSum)`:
1. `count = 1`, `currentSum = 0`.
2. For each element: if `currentSum + nums[i] > maxSum`, increment `count` and reset `currentSum = 0`; add `nums[i]` to `currentSum`.
3. Return `count`.

---

## Java Solution

```java
class Solution {
    public int splitArray(int[] nums, int k) {
        int low = 0, high = 0;
        for (int num : nums) {
            low = Math.max(low, num); // must fit the largest single element
            high += num;              // upper bound: everything in one subarray
        }

        while (low < high) {
            int mid = low + (high - low) / 2;

            if (subarraysNeeded(nums, mid) <= k) {
                high = mid; // this max works, try smaller
            } else {
                low = mid + 1;
            }
        }

        return low;
    }

    private int subarraysNeeded(int[] nums, int maxSum) {
        int count = 1;
        int currentSum = 0;

        for (int num : nums) {
            if (currentSum + num > maxSum) {
                count++;
                currentSum = 0;
            }
            currentSum += num;
        }

        return count;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n log(sum(nums) - max(nums)))
- Binary search over the sum range, with an O(n) feasibility check per candidate.

**Space Complexity:** O(1)
- Only a constant number of variables are used.

---

## Additional Notes

- **Edge Cases:**
  - `k == 1` → the entire array is one subarray, answer is `sum(nums)`.
  - `k == nums.length` → each element is its own subarray, answer is `max(nums)`.
  - Array containing `0`s — doesn't affect the greedy grouping logic.

- **Common Mistakes:**
  - Confusing "largest sum minimized" (this problem) with "count of subarrays maximized" — the binary search direction and feasibility check must align with minimizing the max.
  - Off-by-one in the greedy simulation, similar to the ship-capacity and book-allocation problems.

- **Alternative Approaches:**
  - Dynamic Programming: `dp[i][j]` = minimum largest sum splitting the first `i` elements into `j` parts, using prefix sums — O(n² * k) time, correct but much slower than binary search for large `n`.
