# Binary Search on a Sorted Array

## Problem Description

Given a sorted array of integers `nums` and a target value `target`, write a function to search for `target` in `nums`. If `target` exists, return its index. Otherwise, return `-1`. You must write an algorithm with `O(log n)` runtime complexity.

**Constraints:**
- 1 <= nums.length <= 10^4
- -10^4 <= nums[i], target <= 10^4
- All integers in `nums` are unique
- `nums` is sorted in ascending order

---

## Examples

### Example 1:
```
Input: nums = [-1,0,3,5,9,12], target = 9
Output: 4
Explanation: 9 exists in nums and its index is 4
```

### Example 2:
```
Input: nums = [-1,0,3,5,9,12], target = 2
Output: -1
Explanation: 2 does not exist in nums so return -1
```

---

## Approach/Intuition

**Binary Search** is a divide-and-conquer algorithm that efficiently searches in sorted arrays.

**Key Insight:** In a sorted array, we can eliminate half of the search space in each step by comparing the target with the middle element.

**Strategy:**
1. Maintain search boundaries: `left` and `right`
2. Find middle element
3. If middle == target, found it
4. If middle < target, search right half
5. If middle > target, search left half
6. Repeat until found or search space exhausted

---

## Algorithm Steps

1. Initialize `left = 0`, `right = n - 1`
2. While `left <= right`:
   - Calculate `mid = left + (right - left) / 2`
   - If `nums[mid] == target`, return `mid`
   - If `nums[mid] < target`, set `left = mid + 1`
   - If `nums[mid] > target`, set `right = mid - 1`
3. If not found, return `-1`

---

## Java Solution

**Standard Binary Search**
```java
class Solution {
    public int search(int[] nums, int target) {
        int left = 0;
        int right = nums.length - 1;

        while (left <= right) {
            // Calculate mid (avoids overflow)
            int mid = left + (right - left) / 2;

            if (nums[mid] == target) {
                return mid;  // Target found
            } else if (nums[mid] < target) {
                left = mid + 1;  // Search right half
            } else {
                right = mid - 1;  // Search left half
            }
        }

        return -1;  // Target not found
    }
}
```

**Recursive Approach**
```java
class Solution {
    public int search(int[] nums, int target) {
        return binarySearchRecursive(nums, target, 0, nums.length - 1);
    }

    private int binarySearchRecursive(int[] nums, int target, int left, int right) {
        if (left > right) {
            return -1;  // Base case: not found
        }

        int mid = left + (right - left) / 2;

        if (nums[mid] == target) {
            return mid;
        } else if (nums[mid] < target) {
            return binarySearchRecursive(nums, target, mid + 1, right);
        } else {
            return binarySearchRecursive(nums, target, left, mid - 1);
        }
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(log n)
- Each iteration eliminates half of the remaining elements
- At most log₂(n) iterations needed
- Example: Array of size 1000 requires at most 10 comparisons

**Space Complexity:**
- Iterative: O(1) - only using constant variables
- Recursive: O(log n) - recursion stack depth

---

## Additional Notes

- **Edge Cases:**
  - Single element array
  - Target smaller than all elements
  - Target larger than all elements
  - Target in first/last position

- **Common Mistakes:**
  - Using `mid = (left + right) / 2` → can cause integer overflow
  - Using `left < right` instead of `left <= right` → misses single element case
  - Not updating left/right correctly (off-by-one errors)
  - Infinite loop when not moving pointers correctly

- **Why `mid = left + (right - left) / 2`:**
  ```
  Instead of: mid = (left + right) / 2

  Prevents overflow when left + right > Integer.MAX_VALUE

  Equivalent: mid = left + (right - left) / 2
           = (2*left + right - left) / 2
           = (left + right) / 2
  ```

- **Visualization:**
  ```
  nums = [-1, 0, 3, 5, 9, 12], target = 9

  Step 1: left=0, right=5, mid=2
          nums[2]=3 < 9, search right half

  Step 2: left=3, right=5, mid=4
          nums[4]=9 == 9, found at index 4
  ```

- **Binary Search Template:**
  ```java
  while (left <= right) {
      int mid = left + (right - left) / 2;
      if (condition_met) return answer;
      else if (search_right) left = mid + 1;
      else right = mid - 1;
  }
  return -1;
  ```

- **Similar Problems:**
  - Search Insert Position
  - First Bad Version
  - Find Smallest Letter Greater Than Target
  - Peak Index in Mountain Array

- **When to Use Binary Search:**
  - Array is sorted
  - Need O(log n) search time
  - Can define a condition to eliminate half of search space
  - "Binary Search on Answer" pattern for optimization problems

- **Follow-up:**
  - What if array has duplicates? (find first/last occurrence)
  - What if array is rotated? (modified binary search)
  - What if we want to find insertion position? (Search Insert Position)
