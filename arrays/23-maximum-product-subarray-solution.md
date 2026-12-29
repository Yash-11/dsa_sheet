# Maximum Product Subarray

## Problem Description

Given an integer array `nums`, find a contiguous non-empty subarray that has the largest product, and return the product.

**Constraints:**
- 1 <= nums.length <= 2 * 10^4
- -10 <= nums[i] <= 10
- The product of any subarray is guaranteed to fit in a 32-bit integer.

---

## Examples

### Example 1:
```
Input: nums = [2,3,-2,4]
Output: 6
Explanation: [2,3] has the largest product 6.
```

### Example 2:
```
Input: nums = [-2,0,-1]
Output: 0
Explanation: The result cannot be 2 (product of -2 and -1) because -1 is not adjacent to -2; the max is 0.
```

---

## Approach/Intuition

Unlike Kadane's algorithm for maximum **sum** subarray, products behave differently because of negative numbers: a large negative number multiplied by another negative number can become a large positive number.

**Key Insight:** At each index, we must track both the maximum **and** minimum product ending at that index, because a very negative running product can flip into the new maximum if multiplied by another negative number.

- `maxEndingHere` = max product of subarray ending at current index.
- `minEndingHere` = min product of subarray ending at current index.
- If the current number is negative, multiplying it swaps the roles of max and min (the min becomes a candidate for the new max, and vice versa).
- At each step: `newMax = max(nums[i], maxEndingHere * nums[i], minEndingHere * nums[i])`, similarly for `newMin`.
- Track the overall best product seen across all indices.

---

## Algorithm Steps

1. Initialize `maxEndingHere = minEndingHere = result = nums[0]`.
2. For each index `i` from `1` to `n-1`:
   - If `nums[i] < 0`, swap `maxEndingHere` and `minEndingHere`.
   - Update `maxEndingHere = max(nums[i], maxEndingHere * nums[i])`.
   - Update `minEndingHere = min(nums[i], minEndingHere * nums[i])`.
   - Update `result = max(result, maxEndingHere)`.
3. Return `result`.

---

## Java Solution

```java
class Solution {
    public int maxProduct(int[] nums) {
        int maxEndingHere = nums[0];
        int minEndingHere = nums[0];
        int result = nums[0];

        for (int i = 1; i < nums.length; i++) {
            int curr = nums[i];

            // If current number is negative, max and min roles swap
            if (curr < 0) {
                int temp = maxEndingHere;
                maxEndingHere = minEndingHere;
                minEndingHere = temp;
            }

            maxEndingHere = Math.max(curr, maxEndingHere * curr);
            minEndingHere = Math.min(curr, minEndingHere * curr);

            result = Math.max(result, maxEndingHere);
        }

        return result;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Single pass through the array with constant work per element.

**Space Complexity:** O(1)
- Only a few variables are tracked; no extra data structures.

---

## Additional Notes

- **Edge Cases:**
  - Array with a single element → answer is that element.
  - Array containing `0` — resets both max and min to consider starting fresh after the zero.
  - All negative numbers with an even count → the whole array might be the answer.

- **Common Mistakes:**
  - Tracking only the maximum product ending at each index, ignoring the minimum — this misses cases where two negatives multiply into a large positive.
  - Forgetting to swap `maxEndingHere`/`minEndingHere` when the current number is negative.

- **Alternative Approaches:**
  - Prefix/suffix product approach: compute running products from left and from right, resetting to 1 whenever a 0 is encountered, then take the max across both passes — also O(n) time, O(1) space, and avoids explicit swapping logic.
