# Find Minimum in Rotated Sorted Array

## Problem Description

Suppose an array of length `n` sorted in ascending order is rotated between 1 and n times. Given the rotated sorted array `nums` of unique elements, return the minimum element. The algorithm must run in `O(log n)` time.

**Constraints:**
- 1 <= n <= 5000
- -5000 <= nums[i] <= 5000
- All elements of `nums` are unique
- `nums` is sorted and rotated between 1 and n times

---

## Examples

### Example 1:
```
Input: nums = [3,4,5,1,2]
Output: 1
```

### Example 2:
```
Input: nums = [4,5,6,7,0,1,2]
Output: 0
```

---

## Approach/Intuition

- A rotated sorted array consists of two sorted subarrays; the minimum element is exactly the "pivot" point where the rotation happened.
- Use binary search: compare `nums[mid]` with `nums[high]`.
  - If `nums[mid] > nums[high]`, the minimum must be in the right half (the pivot is somewhere in `mid+1 ... high`), so `low = mid + 1`.
  - Else (`nums[mid] <= nums[high]`), the right half from `mid` to `high` is already sorted, meaning the minimum is either `mid` itself or somewhere in the left half, so `high = mid` (not `mid - 1`, since `mid` could be the answer).
- The loop terminates when `low == high`, which points to the minimum element.

**Key Insight:** Comparing `nums[mid]` to `nums[high]` (rather than `nums[low]`) reliably tells us which side is sorted and where the true minimum could still be, even without knowing the exact rotation amount.

---

## Algorithm Steps

1. Initialize `low = 0`, `high = n - 1`.
2. While `low < high`:
   - `mid = low + (high - low) / 2`.
   - If `nums[mid] > nums[high]`, the minimum is to the right: `low = mid + 1`.
   - Else, the minimum is at `mid` or to the left: `high = mid`.
3. Return `nums[low]` (or `nums[high]`, they're equal at termination).

---

## Java Solution

```java
class Solution {
    public int findMin(int[] nums) {
        int low = 0, high = nums.length - 1;

        while (low < high) {
            int mid = low + (high - low) / 2;

            if (nums[mid] > nums[high]) {
                // Minimum is in the right portion
                low = mid + 1;
            } else {
                // Right portion (mid..high) is sorted; minimum is mid or to the left
                high = mid;
            }
        }

        return nums[low];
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
  - Array not rotated at all (already sorted) → the loop finds `nums[0]` as the minimum.
  - Array rotated exactly `n` times (equivalent to no rotation).
  - Single-element array → that element is trivially the minimum.

- **Common Mistakes:**
  - Comparing `nums[mid]` with `nums[low]` instead of `nums[high]` — this comparison is ambiguous in some cases and doesn't reliably narrow the search.
  - Setting `high = mid - 1` when `nums[mid] <= nums[high]`, which can skip over `mid` itself when it is the actual minimum.

- **Alternative Approaches:**
  - Linear scan: O(n) time, O(1) space — simple but doesn't meet the required O(log n) bound.
