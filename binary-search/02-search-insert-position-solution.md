# Search Insert Position

## Problem Description

Given a sorted array of distinct integers and a target value, return the index if the target is found. If not, return the index where it would be if it were inserted in order. You must write an algorithm with `O(log n)` runtime complexity.

**Constraints:**
- 1 <= nums.length <= 10^4
- -10^4 <= nums[i] <= 10^4
- nums contains distinct values sorted in ascending order
- -10^4 <= target <= 10^4

---

## Examples

### Example 1:
```
Input: nums = [1,3,5,6], target = 5
Output: 2
```

### Example 2:
```
Input: nums = [1,3,5,6], target = 2
Output: 1
Explanation: 2 would be inserted at index 1
```

### Example 3:
```
Input: nums = [1,3,5,6], target = 7
Output: 4
Explanation: 7 would be inserted at end
```

### Example 4:
```
Input: nums = [1,3,5,6], target = 0
Output: 0
Explanation: 0 would be inserted at beginning
```

---

## Approach/Intuition

**Key Insight:** This is finding the "lower bound" - the first position where target can be inserted.

**Binary Search Modification:**
- Standard binary search finds exact match
- Here, we need to find insertion position when not found
- When loop ends, `left` points to insertion position

**Why `left` is the answer:**
- `left` is the smallest index where `nums[index] >= target`
- If target exists, `left` is its index
- If target doesn't exist, `left` is where it should be inserted

---

## Algorithm Steps

1. Initialize `left = 0`, `right = n - 1`
2. While `left <= right`:
   - Calculate `mid`
   - If `nums[mid] == target`, return `mid`
   - If `nums[mid] < target`, search right: `left = mid + 1`
   - If `nums[mid] > target`, search left: `right = mid - 1`
3. Return `left` (insertion position)

---

## Java Solution

**Standard Approach**
```java
class Solution {
    public int searchInsert(int[] nums, int target) {
        int left = 0;
        int right = nums.length - 1;

        while (left <= right) {
            int mid = left + (right - left) / 2;

            if (nums[mid] == target) {
                return mid;  // Found exact match
            } else if (nums[mid] < target) {
                left = mid + 1;  // Search right half
            } else {
                right = mid - 1;  // Search left half
            }
        }

        // Target not found, left is insertion position
        return left;
    }
}
```

**Simplified Version**
```java
class Solution {
    public int searchInsert(int[] nums, int target) {
        int left = 0;
        int right = nums.length;

        while (left < right) {
            int mid = left + (right - left) / 2;

            if (nums[mid] < target) {
                left = mid + 1;
            } else {
                right = mid;
            }
        }

        return left;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(log n)
- Binary search halves search space each iteration
- At most log₂(n) iterations

**Space Complexity:** O(1)
- Only using constant variables

---

## Additional Notes

- **Edge Cases:**
  - Target smaller than all elements → insert at 0
  - Target larger than all elements → insert at n
  - Target equals first element
  - Target equals last element
  - Single element array

- **Common Mistakes:**
  - Returning `right` instead of `left`
  - Not understanding why `left` is the answer
  - Off-by-one errors

- **Why `left` is Insertion Position:**
  ```
  nums = [1, 3, 5, 6], target = 2

  Step 1: left=0, right=3, mid=1
          nums[1]=3 > 2, right=0

  Step 2: left=0, right=0, mid=0
          nums[0]=1 < 2, left=1

  Step 3: left=1, right=0, left > right → exit

  left=1 is insertion position: [1, 2, 3, 5, 6]
                                    ↑
  ```

- **Invariant Maintained:**
  ```
  After each iteration:
  - All elements before 'left' are < target
  - All elements from 'right' onwards are >= target
  - When loop exits, left == right + 1
  ```

- **Visualization:**
  ```
  nums = [1, 3, 5, 6], target = 4

  Initial:  [1, 3, 5, 6]
             L     M     R

  After:    [1, 3, 5, 6]
                   L R

  After:    [1, 3, 5, 6]
                     LR

  Final:    [1, 3, 5, 6]
                     R L

  Insert at left=2: [1, 3, 4, 5, 6]
  ```

- **Lower Bound Concept:**
  ```
  Lower bound = first position where value >= target
  Upper bound = first position where value > target

  This problem finds lower bound
  ```

- **Similar Problems:**
  - Find First and Last Position of Element
  - First Bad Version
  - Sqrt(x)
  - Valid Perfect Square

- **Template for Lower Bound:**
  ```java
  int lowerBound(int[] nums, int target) {
      int left = 0, right = nums.length;
      while (left < right) {
          int mid = left + (right - left) / 2;
          if (nums[mid] < target) {
              left = mid + 1;
          } else {
              right = mid;
          }
      }
      return left;
  }
  ```

- **Interview Tips:**
  - Explain the difference from standard binary search
  - Draw example showing left pointer position
  - Discuss why left is always the answer
  - Mention this is "lower bound" pattern
  - Test with edge cases (beginning, end, middle)
