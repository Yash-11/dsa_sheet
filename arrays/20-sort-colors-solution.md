# Sort Colors (Dutch National Flag)

## Problem Description

Given an array `nums` with `n` objects colored red, white, or blue, sort them in-place so that objects of the same color are adjacent, with the colors in the order red, white, and blue. We will use the integers `0`, `1`, and `2` to represent the color red, white, and blue, respectively. You must solve this problem without using the library's sort function.

**Constraints:**
- n == nums.length
- 1 <= n <= 300
- nums[i] is either 0, 1, or 2

**Follow-up:** Can you solve it in one pass and O(1) space?

---

## Examples

### Example 1:
```
Input: nums = [2,0,2,1,1,0]
Output: [0,0,1,1,2,2]
```

### Example 2:
```
Input: nums = [2,0,1]
Output: [0,1,2]
```

---

## Approach/Intuition

**Dutch National Flag Algorithm** (by Edsger Dijkstra):

**Key Insight:** Use three pointers to partition array into three sections:
- `[0...low-1]` → all 0s
- `[low...mid-1]` → all 1s
- `[mid...high]` → unknown (to be processed)
- `[high+1...n-1]` → all 2s

**Strategy:**
- `low` marks the boundary of 0s
- `mid` is current element being examined
- `high` marks the boundary of 2s
- Process elements at `mid` and swap to appropriate positions

---

## Algorithm Steps

1. Initialize `low = 0`, `mid = 0`, `high = n - 1`
2. While `mid <= high`:
   - If `nums[mid] == 0`:
     - Swap with `nums[low]`
     - Increment both `low` and `mid`
   - If `nums[mid] == 1`:
     - Just increment `mid` (1s stay in middle)
   - If `nums[mid] == 2`:
     - Swap with `nums[high]`
     - Decrement `high` (don't increment mid, need to check swapped element)
3. Array is sorted

---

## Java Solution

**Optimal: One Pass, O(1) Space**
```java
class Solution {
    public void sortColors(int[] nums) {
        int low = 0;              // Boundary for 0s
        int mid = 0;              // Current element
        int high = nums.length - 1;  // Boundary for 2s

        while (mid <= high) {
            if (nums[mid] == 0) {
                // Swap with low boundary
                swap(nums, low, mid);
                low++;
                mid++;
            } else if (nums[mid] == 1) {
                // 1 is in correct position, just move forward
                mid++;
            } else {  // nums[mid] == 2
                // Swap with high boundary
                swap(nums, mid, high);
                high--;
                // Don't increment mid - need to check swapped element
            }
        }
    }

    private void swap(int[] nums, int i, int j) {
        int temp = nums[i];
        nums[i] = nums[j];
        nums[j] = temp;
    }
}
```

**Alternative: Counting Sort (Two Pass)**
```java
class Solution {
    public void sortColors(int[] nums) {
        int count0 = 0, count1 = 0, count2 = 0;

        // First pass: count occurrences
        for (int num : nums) {
            if (num == 0) count0++;
            else if (num == 1) count1++;
            else count2++;
        }

        // Second pass: overwrite array
        int i = 0;
        while (count0-- > 0) nums[i++] = 0;
        while (count1-- > 0) nums[i++] = 1;
        while (count2-- > 0) nums[i++] = 2;
    }
}
```

---

## Complexity Analysis

**Dutch National Flag (Optimal):**
- **Time Complexity:** O(n)
  - Single pass through array
  - Each element is processed at most once

- **Space Complexity:** O(1)
  - Only using three pointer variables
  - In-place sorting

**Counting Sort:**
- **Time Complexity:** O(n)
  - Two passes through array

- **Space Complexity:** O(1)
  - Only using three counter variables

---

## Additional Notes

- **Edge Cases:**
  - All same color
  - Already sorted
  - Array with single element
  - Array with two colors only

- **Common Mistakes:**
  - Incrementing `mid` after swapping with `high` (must check swapped element)
  - Wrong boundary conditions (`mid <= high`, not `mid < high`)
  - Not understanding why we don't increment mid when swapping with high

- **Why Don't We Increment `mid` After Swapping with `high`?**
  ```
  nums = [1, 2, 0]
         ^     ^
        mid  high

  After swap: [1, 0, 2]
              ^  ^
             mid (need to check this 0!)

  If we increment mid, we'd skip the 0 that was just swapped.
  ```

- **Visualization:**
  ```
  Initial: [2, 0, 2, 1, 1, 0]
           L
           M
                       H

  Step 1: [0, 0, 2, 1, 1, 2]  (swap 2 with high)
           L
           M
                    H

  Step 2: [0, 0, 2, 1, 1, 2]  (swap 0 with low)
              L
              M
                    H
  ...continue...
  ```

- **Similar Problems:**
  - Partition Array (for quicksort)
  - Sort Array by Parity
  - Segregate 0s and 1s
  - Three-way partitioning

- **Follow-up:**
  - What if there are k colors instead of 3?
  - Answer: Use counting sort with k buckets or k-way partitioning
