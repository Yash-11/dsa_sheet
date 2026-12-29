# First and Last Position of Element in Sorted Array (Lower Bound & Upper Bound)

## Problem Description

Given an array of integers `nums` sorted in non-decreasing order, find the starting and ending index of a given `target` value. If `target` is not found, return `[-1, -1]`. The algorithm must run in `O(log n)` time.

**Constraints:**
- 0 <= nums.length <= 10^5
- -10^9 <= nums[i], target <= 10^9
- nums is sorted in non-decreasing order

---

## Examples

### Example 1:
```
Input: nums = [5,7,7,8,8,10], target = 8
Output: [3,4]
```

### Example 2:
```
Input: nums = [5,7,7,8,8,10], target = 6
Output: [-1,-1]
```

---

## Approach/Intuition

- A single binary search finds *some* occurrence of `target`, but not necessarily the first or last one.
- Instead, run two separate binary searches:
  - **Lower Bound:** find the leftmost index where `nums[i] == target` by, upon finding a match, continuing to search the left half (`high = mid - 1`) to see if an earlier occurrence exists.
  - **Upper Bound:** find the rightmost index similarly by continuing to search the right half (`low = mid + 1`) upon a match.
- Both searches are O(log n), so the total remains O(log n).

**Key Insight:** Instead of stopping at the first match, keep narrowing the search window in the direction that could yield an earlier/later occurrence — this is a "biased" binary search.

---

## Algorithm Steps

1. Run `findBound(nums, target, true)` to get the leftmost index.
2. If not found (`-1`), return `[-1, -1]`.
3. Run `findBound(nums, target, false)` to get the rightmost index.
4. Return `[leftmost, rightmost]`.

For `findBound(nums, target, isFirst)`:
1. `low = 0`, `high = n-1`, `result = -1`.
2. While `low <= high`:
   - `mid = low + (high-low)/2`.
   - If `nums[mid] == target`: record `result = mid`; then if `isFirst`, `high = mid - 1`, else `low = mid + 1`.
   - Else if `nums[mid] < target`: `low = mid + 1`.
   - Else: `high = mid - 1`.
3. Return `result`.

---

## Java Solution

```java
class Solution {
    public int[] searchRange(int[] nums, int target) {
        int first = findBound(nums, target, true);
        if (first == -1) {
            return new int[] {-1, -1};
        }
        int last = findBound(nums, target, false);
        return new int[] {first, last};
    }

    private int findBound(int[] nums, int target, boolean isFirst) {
        int low = 0, high = nums.length - 1;
        int result = -1;

        while (low <= high) {
            int mid = low + (high - low) / 2;

            if (nums[mid] == target) {
                result = mid;
                if (isFirst) {
                    high = mid - 1; // keep searching left for an earlier occurrence
                } else {
                    low = mid + 1;  // keep searching right for a later occurrence
                }
            } else if (nums[mid] < target) {
                low = mid + 1;
            } else {
                high = mid - 1;
            }
        }

        return result;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(log n)
- Two independent binary searches, each O(log n).

**Space Complexity:** O(1)
- Only a constant number of variables are used.

---

## Additional Notes

- **Edge Cases:**
  - Empty array → return `[-1, -1]`.
  - Target not present at all.
  - Target is the only element, or all elements equal the target.

- **Common Mistakes:**
  - Stopping the search as soon as a match is found instead of continuing to narrow toward the boundary.
  - Off-by-one errors in updating `high`/`low` after a match (must exclude `mid` itself from the next search range).

- **Alternative Approaches:**
  - Use library binary search functions (e.g., `Collections.binarySearch` or `Arrays.binarySearch`) to find any occurrence, then linearly scan outward — O(log n) + O(k) where k is the number of occurrences, which degrades to O(n) if the target appears many times.
