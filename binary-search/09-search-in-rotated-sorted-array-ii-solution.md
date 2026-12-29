# Search in Rotated Sorted Array II (with duplicates)

## Problem Description

There is an integer array `nums`, sorted in non-decreasing order (possibly with duplicates), that has been rotated at an unknown pivot. Given the rotated array `nums` and a `target`, return `true` if `target` is in `nums`, or `false` otherwise.

**Constraints:**
- 1 <= nums.length <= 5000
- -10^4 <= nums[i], target <= 10^4
- nums is guaranteed to be rotated at some pivot

---

## Examples

### Example 1:
```
Input: nums = [2,5,6,0,0,1,2], target = 0
Output: true
```

### Example 2:
```
Input: nums = [2,5,6,0,0,1,2], target = 3
Output: false
```

---

## Approach/Intuition

- This extends "Search in Rotated Sorted Array," but duplicates break the usual trick of determining which half is sorted by comparing `nums[low]`, `nums[mid]`, `nums[high]`.
- When `nums[low] == nums[mid] == nums[high]`, we cannot tell which half is properly sorted (e.g., `[1,0,1,1,1]` and `[1,1,1,0,1]` look identical at these three points). In that case, shrink the search range by simply doing `low++` and `high--` and continue.
- Otherwise, apply the same logic as the no-duplicates version:
  - If the left half (`low` to `mid`) is sorted (`nums[low] <= nums[mid]`):
    - If `target` lies within `[nums[low], nums[mid])`, search left; else search right.
  - Else the right half is sorted:
    - If `target` lies within `(nums[mid], nums[high]]`, search right; else search left.

**Key Insight:** Duplicates can create ambiguity at the pivot, degrading worst-case time to O(n) (e.g., all elements equal), but on average the search still behaves like O(log n).

---

## Algorithm Steps

1. Initialize `low = 0`, `high = n - 1`.
2. While `low <= high`:
   - `mid = low + (high - low) / 2`.
   - If `nums[mid] == target`, return `true`.
   - If `nums[low] == nums[mid] && nums[mid] == nums[high]`: `low++`, `high--`; continue.
   - Else if `nums[low] <= nums[mid]` (left half sorted):
     - If `nums[low] <= target && target < nums[mid]`, `high = mid - 1`; else `low = mid + 1`.
   - Else (right half sorted):
     - If `nums[mid] < target && target <= nums[high]`, `low = mid + 1`; else `high = mid - 1`.
3. Return `false` if not found.

---

## Java Solution

```java
class Solution {
    public boolean search(int[] nums, int target) {
        int low = 0, high = nums.length - 1;

        while (low <= high) {
            int mid = low + (high - low) / 2;

            if (nums[mid] == target) {
                return true;
            }

            // Ambiguous case: can't tell which half is sorted
            if (nums[low] == nums[mid] && nums[mid] == nums[high]) {
                low++;
                high--;
            } else if (nums[low] <= nums[mid]) {
                // Left half is sorted
                if (nums[low] <= target && target < nums[mid]) {
                    high = mid - 1;
                } else {
                    low = mid + 1;
                }
            } else {
                // Right half is sorted
                if (nums[mid] < target && target <= nums[high]) {
                    low = mid + 1;
                } else {
                    high = mid - 1;
                }
            }
        }

        return false;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(log n) average, O(n) worst case
- Worst case occurs when many duplicates force the `low++`/`high--` shrinking (e.g., an array of all identical values).

**Space Complexity:** O(1)
- Only a constant number of variables are used.

---

## Additional Notes

- **Edge Cases:**
  - Array with all duplicate values → degrades to O(n) linear shrink.
  - No rotation (already sorted) → behaves like standard binary search.
  - Target not present at all.

- **Common Mistakes:**
  - Forgetting the ambiguous-duplicate check, leading to incorrect half-sorted assumptions and missed targets.
  - Using `<=` vs `<` inconsistently in the sorted-half range checks, causing off-by-one exclusions.

- **Alternative Approaches:**
  - Linear scan: O(n) time, O(1) space — simpler, and asymptotically no worse than the worst case of the binary search approach here, but doesn't exploit the partial ordering.
