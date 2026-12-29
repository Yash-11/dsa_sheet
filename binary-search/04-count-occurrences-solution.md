# Count occurrences of a number in a sorted array

## Problem Description

Given a sorted array `nums` (non-decreasing) and a `target` value, count how many times `target` appears in the array. Solve in `O(log n)` time.

**Constraints:**
- 0 <= nums.length <= 10^5
- -10^9 <= nums[i], target <= 10^9

---

## Examples

### Example 1:
```
Input: nums = [1,2,2,2,3,4], target = 2
Output: 3
```

### Example 2:
```
Input: nums = [1,3,5], target = 4
Output: 0
```

---

## Approach/Intuition

- This builds directly on "First and Last Position of Element in Sorted Array."
- Find the **lower bound** (first index where `nums[i] == target`) and the **upper bound** (last index where `nums[i] == target`) using two binary searches.
- If the target isn't found, the count is `0`.
- Otherwise, the count is `lastIndex - firstIndex + 1`.

**Key Insight:** Once we know the first and last positions of a value in a sorted array, the count is just the size of that index range — no need to scan through all occurrences.

---

## Algorithm Steps

1. Find `first = findBound(nums, target, true)` (leftmost occurrence).
2. If `first == -1`, return `0` (target not present).
3. Find `last = findBound(nums, target, false)` (rightmost occurrence).
4. Return `last - first + 1`.

(`findBound` is the same biased binary search used for first/last position problems.)

---

## Java Solution

```java
class Solution {
    public int countOccurrences(int[] nums, int target) {
        int first = findBound(nums, target, true);
        if (first == -1) {
            return 0; // target not present
        }
        int last = findBound(nums, target, false);
        return last - first + 1;
    }

    private int findBound(int[] nums, int target, boolean isFirst) {
        int low = 0, high = nums.length - 1;
        int result = -1;

        while (low <= high) {
            int mid = low + (high - low) / 2;

            if (nums[mid] == target) {
                result = mid;
                if (isFirst) {
                    high = mid - 1;
                } else {
                    low = mid + 1;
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
- Two binary searches, each O(log n).

**Space Complexity:** O(1)
- Only a constant number of variables are used.

---

## Additional Notes

- **Edge Cases:**
  - Empty array → return `0`.
  - Target appears exactly once.
  - Every element equals the target → count equals array length.

- **Common Mistakes:**
  - Using a single binary search and then linearly scanning outward to count occurrences — degrades to O(n) if the target is very frequent.
  - Off-by-one errors when computing `last - first + 1`.

- **Alternative Approaches:**
  - Linear scan: O(n) time, O(1) space — simple but doesn't meet the O(log n) requirement for large sorted arrays.
