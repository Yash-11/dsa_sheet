# Contains Duplicate

## Problem Description

Given an integer array `nums`, return `true` if any value appears at least twice in the array, and return `false` if every element is distinct.

**Constraints:**
- 1 <= nums.length <= 10^5
- -10^9 <= nums[i] <= 10^9

---

## Examples

### Example 1:
```
Input: nums = [1,2,3,1]
Output: true
Explanation: 1 appears twice.
```

### Example 2:
```
Input: nums = [1,2,3,4]
Output: false
Explanation: All elements are distinct.
```

---

## Approach/Intuition

**Brute Force:** Compare every pair of elements — O(n²) time.

**Sorting Approach:** Sort the array, then check adjacent elements for equality — O(n log n) time, O(1) or O(log n) extra space depending on sort implementation.

**Optimal Approach (Hash Set):**
- Traverse the array while adding each element to a hash set.
- If an element is already present in the set before insertion, a duplicate exists.
- This trades O(n) space for O(n) time.

**Key Insight:** A hash set gives O(1) average lookup, so we can detect a repeat the moment we see it, in a single pass.

---

## Algorithm Steps

1. Create an empty hash set.
2. Iterate through `nums`.
3. For each element, check if it's already in the set.
4. If yes, return `true` immediately.
5. If no, add it to the set and continue.
6. If the loop completes without finding a duplicate, return `false`.

---

## Java Solution

```java
class Solution {
    public boolean containsDuplicate(int[] nums) {
        Set<Integer> seen = new HashSet<>();

        for (int num : nums) {
            // If already seen, we found a duplicate
            if (!seen.add(num)) {
                return true;
            }
        }

        return false;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- We traverse the array once; set operations are O(1) on average.

**Space Complexity:** O(n)
- In the worst case (no duplicates), we store all n elements in the set.

---

## Additional Notes

- **Edge Cases:**
  - Array with a single element → always `false`.
  - All elements identical → `true` after the second element.
  - Negative numbers and large value ranges (hash set handles these fine, unlike a counting array).

- **Common Mistakes:**
  - Using nested loops (O(n²)) when a hash set gives O(n).
  - Sorting the input array in-place when the original order must be preserved elsewhere in the calling code.

- **Alternative Approaches:**
  - Sort then scan for adjacent duplicates: O(n log n) time, O(1) extra space if sorting in-place — good when memory is more constrained than time.
