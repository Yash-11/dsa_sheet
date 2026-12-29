# Find the Smallest Divisor Given a Threshold

## Problem Description

Given an array of integers `nums` and an integer `threshold`, choose a positive integer `divisor` and divide all the array elements by it, then compute the sum of the division results (each result rounded **up** to the nearest integer). Find the smallest divisor such that the resulting sum is less than or equal to `threshold`.

**Constraints:**
- 1 <= nums.length <= 5 * 10^4
- 1 <= nums[i] <= 10^6
- nums.length <= threshold <= 10^6

---

## Examples

### Example 1:
```
Input: nums = [1,2,5,9], threshold = 6
Output: 5
Explanation: With divisor=5: ceil(1/5)+ceil(2/5)+ceil(5/5)+ceil(9/5) = 1+1+1+2 = 5 <= 6.
```

### Example 2:
```
Input: nums = [44,22,33,11,1], threshold = 5
Output: 44
```

---

## Approach/Intuition

- As the divisor increases, the resulting sum of `ceil(nums[i] / divisor)` monotonically decreases (or stays the same). This monotonicity lets us binary search for the smallest divisor that keeps the sum within `threshold`.
- Search space: `low = 1`, `high = max(nums)` (using a divisor larger than the max element always yields a sum equal to the count of elements, which is the smallest possible sum).
- For a candidate `divisor`, compute the sum of `ceil(nums[i] / divisor)` for all elements — a feasibility check.
- If the sum is `<= threshold`, this divisor works; try smaller (`high = mid`). Otherwise, try larger (`low = mid + 1`).

**Key Insight:** "Smallest value such that a monotonic decreasing function's result satisfies a bound" is a classic binary-search-on-answer setup.

---

## Algorithm Steps

1. Set `low = 1`, `high = max(nums)`.
2. While `low < high`:
   - `mid = low + (high - low) / 2`.
   - Compute `sum = sumOfDivisions(nums, mid)`.
   - If `sum <= threshold`, `high = mid` (try smaller divisor).
   - Else, `low = mid + 1`.
3. Return `low`.

`sumOfDivisions(nums, divisor)`:
- Sum `Math.ceil((double) nums[i] / divisor)` for every element, computed via integer arithmetic as `(nums[i] + divisor - 1) / divisor`.

---

## Java Solution

```java
class Solution {
    public int smallestDivisor(int[] nums, int threshold) {
        int low = 1, high = 0;
        for (int num : nums) {
            high = Math.max(high, num);
        }

        while (low < high) {
            int mid = low + (high - low) / 2;

            if (sumOfDivisions(nums, mid) <= threshold) {
                high = mid; // this divisor works, try smaller
            } else {
                low = mid + 1;
            }
        }

        return low;
    }

    private long sumOfDivisions(int[] nums, int divisor) {
        long sum = 0;
        for (int num : nums) {
            // Ceiling division without floating point
            sum += (num + divisor - 1) / divisor;
        }
        return sum;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n log(max(nums)))
- Binary search over the divisor range, with an O(n) sum computation per candidate.

**Space Complexity:** O(1)
- Only a constant number of variables are used.

---

## Additional Notes

- **Edge Cases:**
  - `threshold == nums.length` → the largest divisor value (`max(nums)`) is forced as the answer (each term becomes 1).
  - All elements equal → the sum computation simplifies uniformly.
  - Single-element array.

- **Common Mistakes:**
  - Using floating-point division and `Math.ceil`, which can introduce precision errors for large values — prefer the integer formula `(num + divisor - 1) / divisor`.
  - Setting `high` too low (e.g., to `threshold` instead of `max(nums)`), which could exclude the correct answer.

- **Alternative Approaches:**
  - Linear search over all possible divisors from 1 to max(nums): O(n * max(nums)), far too slow for large value ranges.
