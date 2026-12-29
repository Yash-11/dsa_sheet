# Find Peak Element

## Problem Description

A peak element is an element that is strictly greater than its neighbors. Given an integer array `nums`, find a peak element and return its index. If the array contains multiple peaks, return the index of **any** of them. You may imagine `nums[-1] = nums[n] = -infinity`. The algorithm must run in `O(log n)` time.

**Constraints:**
- 1 <= nums.length <= 1000
- -2^31 <= nums[i] <= 2^31 - 1
- nums[i] != nums[i+1] for all valid i

---

## Examples

### Example 1:
```
Input: nums = [1,2,3,1]
Output: 2
Explanation: 3 is a peak element, index 2.
```

### Example 2:
```
Input: nums = [1,2,1,3,5,6,4]
Output: 1 or 5
Explanation: nums[1]=2 is a peak, and nums[5]=6 is also a peak — either index is valid.
```

---

## Approach/Intuition

- Because `nums[-1]` and `nums[n]` are considered `-infinity`, a peak is guaranteed to exist.
- Use binary search on the "slope" of the array: compare `nums[mid]` with `nums[mid+1]`.
  - If `nums[mid] < nums[mid+1]`, the array is rising at `mid`, so a peak must exist somewhere to the right (search `mid+1 ... high`).
  - If `nums[mid] > nums[mid+1]`, the array is falling at `mid`, so `mid` itself could be a peak, or a peak exists to the left (search `low ... mid`).
- This works because we're guaranteed a peak exists in whichever direction we move — we're essentially "climbing uphill."

**Key Insight:** We don't need to find *the* global peak — any local peak suffices, and binary search can locate one in O(log n) by always moving toward the ascending direction.

---

## Algorithm Steps

1. Initialize `low = 0`, `high = n - 1`.
2. While `low < high`:
   - `mid = low + (high - low) / 2`.
   - If `nums[mid] < nums[mid + 1]`, a peak is to the right: `low = mid + 1`.
   - Else, a peak is at `mid` or to the left: `high = mid`.
3. Return `low` (equals `high` at termination).

---

## Java Solution

```java
class Solution {
    public int findPeakElement(int[] nums) {
        int low = 0, high = nums.length - 1;

        while (low < high) {
            int mid = low + (high - low) / 2;

            if (nums[mid] < nums[mid + 1]) {
                // Ascending slope, a peak exists to the right
                low = mid + 1;
            } else {
                // Descending slope (or peak), a peak exists at mid or to the left
                high = mid;
            }
        }

        return low;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(log n)
- Each iteration halves the search range.

**Space Complexity:** O(1)
- Only a constant number of variables are used.

---

## Additional Notes

- **Edge Cases:**
  - Single-element array → that element is trivially a peak (both virtual neighbors are -infinity).
  - Strictly increasing array → the last element is the peak.
  - Strictly decreasing array → the first element is the peak.
  - Multiple peaks → any one is a valid answer, and binary search will find exactly one deterministically based on the comparisons made.

- **Common Mistakes:**
  - Assuming the array must be sorted or unimodal — it need not be; the algorithm works because of the "climbing uphill" guarantee at the boundaries.
  - Off-by-one errors accessing `nums[mid + 1]` — safe here since `mid < high <= n-1`, so `mid+1` is always a valid index within the loop.

- **Alternative Approaches:**
  - Linear scan: check each element against its neighbors — O(n) time, simpler but doesn't meet the O(log n) requirement.
