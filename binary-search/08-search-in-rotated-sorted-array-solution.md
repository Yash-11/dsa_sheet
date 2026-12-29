# Search in Rotated Sorted Array

## Problem Description

There is an integer array `nums` sorted in ascending order (with distinct values). Prior to being passed to your function, `nums` is possibly rotated at an unknown pivot index `k` such that the resulting array is `[nums[k], nums[k+1], ..., nums[n-1], nums[0], nums[1], ..., nums[k-1]]`. Given the array `nums` after the possible rotation and an integer `target`, return the index of `target` if it is in `nums`, or `-1` if it is not in `nums`. You must write an algorithm with `O(log n)` runtime complexity.

**Constraints:**
- 1 <= nums.length <= 5000
- -10^4 <= nums[i] <= 10^4
- All values of nums are unique
- nums is an ascending array that is possibly rotated

---

## Examples

### Example 1:
```
Input: nums = [4,5,6,7,0,1,2], target = 0
Output: 4
```

### Example 2:
```
Input: nums = [4,5,6,7,0,1,2], target = 3
Output: -1
```

### Example 3:
```
Input: nums = [1], target = 0
Output: -1
```

---

## Approach/Intuition

**Key Insight:** In a rotated sorted array, at least one half (left or right of mid) is always sorted.

**Strategy:**
1. Use modified binary search
2. Identify which half is sorted
3. Check if target lies in the sorted half
4. If yes, search that half; otherwise search the other half

**Visualization:**
```
[4, 5, 6, 7, 0, 1, 2]
 L        M        R

Left half [4,5,6,7] is sorted (nums[L] <= nums[M])
Right half [0,1,2] is not sorted
```

---

## Algorithm Steps

1. Initialize `left = 0`, `right = n - 1`
2. While `left <= right`:
   - Calculate `mid`
   - If `nums[mid] == target`, return `mid`
   - **Determine which half is sorted:**
     - If `nums[left] <= nums[mid]`: left half is sorted
       - If `target` in range `[nums[left], nums[mid]]`, search left
       - Else search right
     - Else: right half is sorted
       - If `target` in range `[nums[mid], nums[right]]`, search right
       - Else search left
3. Return `-1` if not found

---

## Java Solution

```java
class Solution {
    public int search(int[] nums, int target) {
        int left = 0;
        int right = nums.length - 1;

        while (left <= right) {
            int mid = left + (right - left) / 2;

            // Target found
            if (nums[mid] == target) {
                return mid;
            }

            // Determine which half is sorted
            if (nums[left] <= nums[mid]) {
                // Left half is sorted
                if (nums[left] <= target && target < nums[mid]) {
                    // Target is in sorted left half
                    right = mid - 1;
                } else {
                    // Target is in right half
                    left = mid + 1;
                }
            } else {
                // Right half is sorted
                if (nums[mid] < target && target <= nums[right]) {
                    // Target is in sorted right half
                    left = mid + 1;
                } else {
                    // Target is in left half
                    right = mid - 1;
                }
            }
        }

        return -1;  // Target not found
    }
}
```

**Alternative: Find Pivot First**
```java
class Solution {
    public int search(int[] nums, int target) {
        int n = nums.length;

        // Find pivot (smallest element)
        int pivot = findPivot(nums);

        // If no rotation, normal binary search
        if (pivot == 0) {
            return binarySearch(nums, 0, n - 1, target);
        }

        // If target is at pivot
        if (nums[pivot] == target) return pivot;

        // Decide which half to search
        if (target >= nums[0]) {
            return binarySearch(nums, 0, pivot - 1, target);
        } else {
            return binarySearch(nums, pivot, n - 1, target);
        }
    }

    private int findPivot(int[] nums) {
        int left = 0, right = nums.length - 1;

        while (left < right) {
            int mid = left + (right - left) / 2;
            if (nums[mid] > nums[right]) {
                left = mid + 1;
            } else {
                right = mid;
            }
        }

        return left;
    }

    private int binarySearch(int[] nums, int left, int right, int target) {
        while (left <= right) {
            int mid = left + (right - left) / 2;
            if (nums[mid] == target) return mid;
            else if (nums[mid] < target) left = mid + 1;
            else right = mid - 1;
        }
        return -1;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(log n)
- Single binary search pass
- Each iteration eliminates half of search space

**Space Complexity:** O(1)
- Only using constant extra variables

---

## Additional Notes

- **Edge Cases:**
  - No rotation (already sorted)
  - Array rotated by n positions (back to original)
  - Single element array
  - Target at pivot point
  - Target at either end

- **Common Mistakes:**
  - Not handling the case when one half is sorted properly
  - Using `<` instead of `<=` in comparisons
  - Off-by-one errors in boundary checks
  - Not considering all cases for target position

- **Step-by-step Example:**
  ```
  nums = [4,5,6,7,0,1,2], target = 0

  Step 1: left=0, right=6, mid=3
          nums[3]=7, nums[0]=4 <= nums[3]=7 → left sorted
          target=0 not in [4,7] → search right
          left=4

  Step 2: left=4, right=6, mid=5
          nums[5]=1, nums[4]=0 > nums[5]=1 → right sorted
          target=0 not in [1,2] → search left
          right=4

  Step 3: left=4, right=4, mid=4
          nums[4]=0 == target → found at index 4
  ```

- **Why This Works:**
  ```
  Rotated array has exactly one "break point" where order reverses
  At any mid point, one half must be properly sorted
  We can use normal comparison logic on the sorted half
  ```

- **Similar Problems:**
  - Search in Rotated Sorted Array II (with duplicates)
  - Find Minimum in Rotated Sorted Array
  - Find Peak Element
  - Find Rotation Count

- **Follow-up:**
  - What if array has duplicates? (worst case O(n))
  - Can you find the rotation count?
  - Can you find the pivot index?

- **Interview Tips:**
  - Draw the array to visualize rotation
  - Explain which half is sorted at each step
  - Walk through with an example
  - Mention O(log n) time complexity requirement
