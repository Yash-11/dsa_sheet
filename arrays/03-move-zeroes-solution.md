# Move Zeroes

## Problem Description

Given an integer array `nums`, move all 0's to the end of it while maintaining the relative order of the non-zero elements. Note that you must do this in-place without making a copy of the array.

**Constraints:**
- 1 <= nums.length <= 10^4
- -2^31 <= nums[i] <= 2^31 - 1

---

## Examples

### Example 1:
```
Input: nums = [0,1,0,3,12]
Output: [1,3,12,0,0]
Explanation: All non-zero elements are moved to the front, zeros to the end.
```

### Example 2:
```
Input: nums = [0]
Output: [0]
Explanation: Single zero element stays in place.
```

### Example 3:
```
Input: nums = [1,2,3]
Output: [1,2,3]
Explanation: No zeros, array remains unchanged.
```

---

## Approach/Intuition

**Key Insight:** Use two pointers - one to iterate through array, another to track position where next non-zero should be placed.

**Strategy:**
- Keep a pointer `lastNonZeroFoundAt` that marks the position where the next non-zero element should go
- Iterate through array with another pointer
- When we find a non-zero element, swap it with element at `lastNonZeroFoundAt`
- This automatically pushes zeros to the end while maintaining order

**Why it works:** All non-zero elements maintain their relative order as they're placed sequentially from left to right. Zeros naturally accumulate at the end.

---

## Algorithm Steps

1. Initialize pointer `lastNonZeroFoundAt` to 0
2. Iterate through array with index `i`
3. If `nums[i]` is non-zero:
   - Swap `nums[i]` with `nums[lastNonZeroFoundAt]`
   - Increment `lastNonZeroFoundAt`
4. After loop, all non-zeros are at front, zeros at end

---

## Java Solution

```java
class Solution {
    public void moveZeroes(int[] nums) {
        int lastNonZeroFoundAt = 0;  // Position for next non-zero element

        // Move all non-zero elements to front
        for (int i = 0; i < nums.length; i++) {
            if (nums[i] != 0) {
                // Swap current element with position at lastNonZeroFoundAt
                int temp = nums[lastNonZeroFoundAt];
                nums[lastNonZeroFoundAt] = nums[i];
                nums[i] = temp;

                lastNonZeroFoundAt++;
            }
        }
    }
}
```

**Alternative Approach (Two Pass):**
```java
class Solution {
    public void moveZeroes(int[] nums) {
        int insertPos = 0;

        // First pass: move all non-zeros to front
        for (int num : nums) {
            if (num != 0) {
                nums[insertPos++] = num;
            }
        }

        // Second pass: fill remaining positions with zeros
        while (insertPos < nums.length) {
            nums[insertPos++] = 0;
        }
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Single pass through the array
- Each element is visited once
- Swap operation is O(1)

**Space Complexity:** O(1)
- Only using constant extra space (two pointers)
- In-place modification of array

---

## Additional Notes

- **Edge Cases:**
  - Array with no zeros
  - Array with all zeros
  - Single element array
  - All zeros except one element

- **Common Mistakes:**
  - Creating a new array (violates in-place requirement)
  - Not maintaining relative order of non-zero elements
  - Using extra space

- **Optimization:**
  - The one-pass solution with swap is optimal
  - Two-pass solution is easier to understand but makes two iterations
  - Both are O(n) time and O(1) space

- **Similar Problems:**
  - Remove Element
  - Move All Balls to Each Side
