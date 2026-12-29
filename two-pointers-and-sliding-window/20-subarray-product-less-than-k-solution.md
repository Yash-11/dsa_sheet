# Subarray Product Less Than K

## Problem Description

Given an array of integers `nums` and an integer `k`, return the number of contiguous subarrays where the product of all the elements in the subarray is **strictly less than** `k`.

**Constraints:**
- 1 <= nums.length <= 3 * 10^4
- 1 <= nums[i] <= 1000
- 0 <= k <= 10^6

---

## Examples

### Example 1:
```
Input: nums = [10,5,2,6], k = 100
Output: 8
Explanation: The 8 subarrays that have product less than 100 are:
[10], [5], [2], [6], [10,5], [5,2], [2,6], [5,2,6]
Note that [10,5,2] is not included as the product of 100 is not strictly less than k.
```

### Example 2:
```
Input: nums = [1,2,3], k = 0
Output: 0
Explanation: No subarray has a product that is strictly less than 0, since all elements are positive.
```

### Example 3:
```
Input: nums = [1,1,1], k = 2
Output: 6
Explanation: Every subarray's product is 1, which is < 2. There are 6 subarrays total: [1],[1],[1],[1,1],[1,1],[1,1,1].
```

---

## Approach/Intuition

Since every element in `nums` is a **positive** integer (`nums[i] >= 1`), the product of a subarray is **monotonic** with respect to both expansion and shrinking: adding another positive element can only keep the product the same (if that element is 1) or increase it, and removing an element can only keep it the same or decrease it. This is the same kind of monotonicity that makes sliding window work for Minimum Size Subarray Sum, just applied to products instead of sums.

**Key Insight:** Expand the window by moving `right` forward, multiplying the running product by `nums[right]`. If the product becomes `>= k`, the window is no longer valid — shrink from the left (dividing out `nums[left]` and advancing `left`) until the product is back below `k`.

**The counting trick:** Once the window `[left, right]` is valid (product `< k`), how many *new* subarrays does adding `nums[right]` contribute? Every subarray ending exactly at `right` and starting anywhere from `left` to `right` is valid — because starting further right than `left` only makes the product smaller (fewer positive factors), and we already know the full window down to `left` has product `< k`. There are exactly `(right - left + 1)` such subarrays (one for each possible start). So we add `(right - left + 1)` to the running count at every step, which tallies *all* valid subarrays ending at each `right` without enumerating them individually.

**Why positivity matters:** If `nums` could contain `0` or negative numbers, the product would no longer move monotonically as the window grows or shrinks (a single `0` can make the whole product `0` regardless of window size; negative numbers can flip the sign back and forth), and this sliding-window approach would break down.

---

## Algorithm Steps

1. If `k <= 1`, return `0` immediately (no product of positive integers can ever be strictly less than 1 or less, since the smallest product of a non-empty subarray is at least 1)
2. Initialize `left = 0`, `product = 1`, `count = 0`
3. Iterate `right` from `0` to `nums.length - 1`:
   - Multiply `product` by `nums[right]` (expand window)
   - While `product >= k`:
     - Divide `product` by `nums[left]` and increment `left` (shrink window from the left)
   - Add `(right - left + 1)` to `count` (all subarrays ending at `right` starting from `left` to `right` are valid)
4. Return `count`

---

## Java Solution

**Sliding Window (Optimal)**
```java
class Solution {
    public int numSubarrayProductLessThanK(int[] nums, int k) {
        // Edge case: if k <= 1, no subarray of positive integers can have
        // a product strictly less than k (minimum possible product is 1)
        if (k <= 1) {
            return 0;
        }

        int left = 0;
        long product = 1; // use long to avoid overflow while multiplying
        int count = 0;

        for (int right = 0; right < nums.length; right++) {
            product *= nums[right]; // expand window to include nums[right]

            // Shrink window from the left while product is too large
            while (product >= k) {
                product /= nums[left];
                left++;
            }

            // All subarrays ending at 'right' with start in [left, right]
            // have product < k -- there are (right - left + 1) of them
            count += right - left + 1;
        }

        return count;
    }
}
```

**Brute Force (for comparison)**
```java
class Solution {
    public int numSubarrayProductLessThanK(int[] nums, int k) {
        if (k <= 1) {
            return 0;
        }

        int n = nums.length;
        int count = 0;

        for (int i = 0; i < n; i++) {
            long product = 1;
            for (int j = i; j < n; j++) {
                product *= nums[j];
                if (product < k) {
                    count++;
                } else {
                    break; // product only grows from here (all elements positive)
                }
            }
        }

        return count;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- `right` scans the array once; `left` only ever moves forward, so the combined pointer movement across the entire run is bounded by O(n)
- Multiplication and division are O(1) per step

**Space Complexity:** O(1)
- Only a constant number of variables (`left`, `product`, `count`) are used regardless of input size

---

## Additional Notes

- **Edge Cases:**
  - `k = 0` or `k = 1`: answer is always `0`, since the smallest product of any non-empty subarray of positive integers is `1`, which is never strictly less than `0` or `1`
  - Single-element array: answer is `1` if `nums[0] < k`, else `0`
  - All elements equal to `1`: every subarray has product `1`; if `k > 1`, the answer is the total number of subarrays, `n*(n+1)/2`
  - Large products overflowing `int`: use `long` for the running product (an element can be up to 1000 and the window can be large, so the product can exceed `Integer.MAX_VALUE` mid-computation even though it's bounded back down by the shrink step)

- **Common Mistakes:**
  - Forgetting the `k <= 1` guard, which causes the `while (product >= k)` loop to spin (or behave incorrectly) when `k` is `0` or `1`
  - Using `int` instead of `long` for `product`, risking overflow before the shrink step catches up
  - Off-by-one when counting: the number of valid subarrays ending at `right` is `right - left + 1`, not `right - left`
  - Assuming this same technique works if `nums` contains `0`s — it doesn't directly, since a `0` collapses the product regardless of window size (this problem's constraints guarantee `nums[i] >= 1`, so it's not an issue here, but it's a common trap when adapting the pattern)

- **Visualization:**
  ```
  nums = [10,5,2,6], k = 100

  right=0: product=10                          (< 100) → count += 1 (window [0,0])   count=1
  right=1: product=50                          (< 100) → count += 2 (window [0,1])   count=3
  right=2: product=100 >= 100 → shrink: product/=10=10, left=1  (< 100, stop)
           count += (2-1+1)=2 (window [1,2])   count=5
  right=3: product=10*6=60                     (< 100) → count += (3-1+1)=3 (window [1,3])  count=8

  Final count = 8 ✓ matches Example 1
  ```

- **Alternative Approaches:**
  - Taking logarithms to turn products into sums and reusing a sum-based sliding window (like Minimum Size Subarray Sum) — mathematically valid but introduces floating-point precision concerns, so the direct product approach is preferred
  - Brute force with early break (shown above) — O(n²) worst case, acceptable only for small inputs

- **Similar Problems:**
  - Minimum Size Subarray Sum (same monotonic expand/shrink template, applied to sums)
  - Max Consecutive Ones III
  - Count Number of Nice Subarrays
  - Fruit Into Baskets

- **Follow-up:**
  - What if `nums` could contain `0`s? (Any subarray containing a `0` has product `0`, which is `< k` for any `k > 0` — would need special handling rather than a pure multiplicative sliding window)
  - What if `nums` could contain negative numbers? (Product sign flips unpredictably as the window changes; sliding window no longer applies directly — would likely need a different technique such as tracking the count and position of negative numbers)
