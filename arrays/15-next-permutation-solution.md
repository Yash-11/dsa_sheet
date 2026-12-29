# Next Permutation

## Problem Description

A permutation of an array of integers is an arrangement of its members into a sequence or linear order. The next permutation of an array of integers is the next lexicographically greater permutation of its integer. If such arrangement is not possible, the array must be rearranged as the lowest possible order (sorted in ascending order). The replacement must be in-place and use only constant extra memory.

**Constraints:**
- 1 <= nums.length <= 100
- 0 <= nums[i] <= 100

---

## Examples

### Example 1:
```
Input: nums = [1,2,3]
Output: [1,3,2]
```

### Example 2:
```
Input: nums = [3,2,1]
Output: [1,2,3]
Explanation: [3,2,1] is the largest permutation, so next is the smallest [1,2,3]
```

### Example 3:
```
Input: nums = [1,1,5]
Output: [1,5,1]
```

### Example 4:
```
Input: nums = [1,3,2]
Output: [2,1,3]
```

---

## Approach/Intuition

**Key Insight:** To find next permutation, we need to:
1. Find rightmost position where order breaks (smaller number before larger)
2. Swap with next larger number
3. Reverse the suffix to get smallest arrangement

**Pattern Recognition:**
- In `[1,3,2]`, the pivot is 1 (at index 0), next larger is 2
- Swap to get `[2,3,1]`, then reverse suffix to get `[2,1,3]`

**Algorithm Logic:**
From right to left, find first decreasing element (pivot). This is where we need to make a change. Find smallest element larger than pivot from the right, swap them, then reverse everything after pivot.

---

## Algorithm Steps

1. **Find pivot:** From right to left, find first index i where `nums[i] < nums[i+1]`
   - If no such index exists, array is in descending order (largest permutation)

2. **Find successor:** From right to left, find first index j where `nums[j] > nums[i]`

3. **Swap:** Swap `nums[i]` and `nums[j]`

4. **Reverse suffix:** Reverse elements from index `i+1` to end

5. **Edge case:** If no pivot found, reverse entire array

---

## Java Solution

```java
class Solution {
    public void nextPermutation(int[] nums) {
        int n = nums.length;

        // Step 1: Find the pivot (first decreasing element from right)
        int i = n - 2;
        while (i >= 0 && nums[i] >= nums[i + 1]) {
            i--;
        }

        // Step 2: If pivot exists, find element to swap with
        if (i >= 0) {
            int j = n - 1;
            while (j >= 0 && nums[j] <= nums[i]) {
                j--;
            }
            // Step 3: Swap pivot with successor
            swap(nums, i, j);
        }

        // Step 4: Reverse the suffix (elements after pivot)
        reverse(nums, i + 1, n - 1);
    }

    private void swap(int[] nums, int i, int j) {
        int temp = nums[i];
        nums[i] = nums[j];
        nums[j] = temp;
    }

    private void reverse(int[] nums, int start, int end) {
        while (start < end) {
            swap(nums, start, end);
            start++;
            end--;
        }
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Finding pivot: O(n)
- Finding successor: O(n)
- Swapping: O(1)
- Reversing: O(n)
- Total: O(n)

**Space Complexity:** O(1)
- In-place modifications
- Only using constant extra variables

---

## Additional Notes

- **Edge Cases:**
  - Largest permutation (descending order) → return smallest
  - Single element array
  - All same elements
  - Already in ascending order

- **Common Mistakes:**
  - Not reversing the suffix after swap
  - Using >= instead of > in comparisons
  - Not handling the case when array is in descending order

- **Step-by-step Example:**
  ```
  nums = [1, 3, 5, 4, 2]

  Step 1: Find pivot
  i=2: nums[2]=5 >= nums[3]=4 ✗
  i=1: nums[1]=3 < nums[2]=5 ✓ (pivot found at i=1)

  Step 2: Find successor (rightmost element > 3)
  j=4: nums[4]=2 <= 3 ✗
  j=3: nums[3]=4 > 3 ✓ (successor found at j=3)

  Step 3: Swap nums[1] and nums[3]
  [1, 4, 5, 3, 2]

  Step 4: Reverse from i+1 to end
  Reverse [5, 3, 2] → [2, 3, 5]
  Final: [1, 4, 2, 3, 5]
  ```

- **Intuition Behind Reversal:**
  - After swapping, suffix is in descending order
  - We want the smallest possible arrangement
  - Reversing descending order gives ascending (smallest)

- **Similar Problems:**
  - Previous Permutation
  - Permutations
  - Permutation Sequence
  - Next Greater Element

- **Follow-up:**
  - Find the kth permutation
  - Find previous permutation (reverse the logic)
