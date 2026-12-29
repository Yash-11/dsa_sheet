# Remove Duplicates from Sorted Array

## Problem Description

Given an integer array `nums` sorted in non-decreasing order, remove the duplicates in-place such that each unique element appears only once. The relative order of the elements should be kept the same. Return the number of unique elements in `nums`.

Consider the number of unique elements of `nums` to be `k`. To get accepted, you need to do the following:
- Change the array `nums` such that the first `k` elements contain the unique elements in the order they were present initially
- The remaining elements of `nums` are not important as well as the size of `nums`
- Return `k`

**Constraints:**
- 1 <= nums.length <= 3 * 10^4
- -100 <= nums[i] <= 100
- nums is sorted in non-decreasing order

---

## Examples

### Example 1:
```
Input: nums = [1,1,2]
Output: 2, nums = [1,2,_]
Explanation: Your function should return k = 2, with the first two elements of nums being 1 and 2.
It does not matter what you leave beyond the returned k.
```

### Example 2:
```
Input: nums = [0,0,1,1,1,2,2,3,3,4]
Output: 5, nums = [0,1,2,3,4,_,_,_,_,_]
Explanation: Your function should return k = 5, with the first five elements being 0, 1, 2, 3, and 4.
```

---

## Approach/Intuition

**Key Insight:** Since array is sorted, all duplicates are adjacent. Use two pointers to overwrite duplicates with unique elements.

**Strategy:**
- Keep one pointer `i` for iterating through array
- Keep another pointer `j` for position of next unique element
- Since first element is always unique, start `j` at 0
- When `nums[i] != nums[j]`, we found a new unique element
- Place it at position `j+1` and increment `j`

**Why it works:** In a sorted array, if `nums[i] != nums[j]`, then `nums[i]` is a new unique value we haven't seen yet.

---

## Algorithm Steps

1. Handle edge case: if array is empty, return 0
2. Initialize `j = 0` (tracks position of last unique element)
3. Iterate `i` from 1 to n-1:
   - If `nums[i] != nums[j]`:
     - Increment `j`
     - Set `nums[j] = nums[i]`
4. Return `j + 1` (number of unique elements)

---

## Java Solution

```java
class Solution {
    public int removeDuplicates(int[] nums) {
        // Edge case: empty array
        if (nums.length == 0) return 0;

        int j = 0;  // Pointer for position of last unique element

        // Iterate through array starting from index 1
        for (int i = 1; i < nums.length; i++) {
            // If current element is different from last unique element
            if (nums[i] != nums[j]) {
                j++;              // Move to next position
                nums[j] = nums[i]; // Place new unique element
            }
        }

        // Return count of unique elements
        return j + 1;
    }
}
```

**More Concise Version:**
```java
class Solution {
    public int removeDuplicates(int[] nums) {
        int j = 0;
        for (int i = 0; i < nums.length; i++) {
            if (i == 0 || nums[i] != nums[i - 1]) {
                nums[j++] = nums[i];
            }
        }
        return j;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Single pass through the array
- Each element is visited once
- All operations are O(1)

**Space Complexity:** O(1)
- Only using two pointer variables
- In-place modification of array
- No extra data structures

---

## Additional Notes

- **Edge Cases:**
  - Array with single element (already unique)
  - Array with all same elements (k = 1)
  - Array with all unique elements (k = n)
  - Empty array

- **Common Mistakes:**
  - Starting both pointers at 0 (need to compare with previous)
  - Creating new array (violates in-place requirement)
  - Not understanding that elements beyond k don't matter

- **Follow-up:**
  - Remove Duplicates from Sorted Array II (allow at most 2 duplicates)
  - Remove Element (remove specific value)
  - Move Zeroes (similar two-pointer technique)

- **Why Sorted Array Matters:**
  - For unsorted array, would need O(n) space with HashSet or O(n²) time
  - Sorted property allows us to use O(1) space with O(n) time
