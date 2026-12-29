# First Missing Positive

## Problem Description

Given an unsorted integer array `nums`, return the smallest missing positive integer. You must implement an algorithm that runs in `O(n)` time and uses `O(1)` auxiliary space.

**Constraints:**
- 1 <= nums.length <= 10^5
- -2^31 <= nums[i] <= 2^31 - 1

---

## Examples

### Example 1:
```
Input: nums = [1,2,0]
Output: 3
Explanation: Numbers in range [1, 2] are present, so 3 is the first missing positive.
```

### Example 2:
```
Input: nums = [3,4,-1,1]
Output: 2
Explanation: 1 is present, but 2 is missing.
```

### Example 3:
```
Input: nums = [7,8,9,11,12]
Output: 1
Explanation: The smallest positive integer 1 is missing.
```

---

## Approach/Intuition

**Key Insight:** The answer must be in range [1, n+1] where n is array length.
- If array contains all numbers 1 to n, answer is n+1
- Otherwise, answer is the first missing number in [1, n]

**Strategy (Cycle Sort Technique):**
1. Place each number in its "correct" position: nums[i] = i + 1
2. Numbers outside [1, n] are ignored
3. After placement, find first index where nums[i] != i + 1

**Example:**
```
nums = [3, 4, -1, 1]
After placement: [1, -1, 3, 4]
Index 1: nums[1] = -1 != 2, so answer is 2
```

---

## Algorithm Steps

1. **Placement Phase:**
   - For each position i:
     - While nums[i] is in range [1, n] AND nums[i] != i+1 AND nums[i] != nums[nums[i]-1]:
       - Swap nums[i] with nums[nums[i] - 1]
     - This places nums[i] at its correct position

2. **Search Phase:**
   - For each index i:
     - If nums[i] != i + 1, return i + 1
   - If all positions correct, return n + 1

---

## Java Solution

**Optimal: O(n) Time, O(1) Space**
```java
class Solution {
    public int firstMissingPositive(int[] nums) {
        int n = nums.length;

        // Phase 1: Place each number at its correct position
        for (int i = 0; i < n; i++) {
            // Keep swapping until nums[i] is in correct position or out of range
            while (nums[i] > 0 && nums[i] <= n && nums[nums[i] - 1] != nums[i]) {
                // Swap nums[i] with nums[nums[i] - 1]
                int correctPos = nums[i] - 1;
                int temp = nums[i];
                nums[i] = nums[correctPos];
                nums[correctPos] = temp;
            }
        }

        // Phase 2: Find first missing positive
        for (int i = 0; i < n; i++) {
            if (nums[i] != i + 1) {
                return i + 1;
            }
        }

        // All positions 1 to n are filled correctly
        return n + 1;
    }
}
```

**Alternative: Using Marking (Modifying In-place)**
```java
class Solution {
    public int firstMissingPositive(int[] nums) {
        int n = nums.length;

        // Step 1: Replace negative numbers and zeros with n+1
        for (int i = 0; i < n; i++) {
            if (nums[i] <= 0) {
                nums[i] = n + 1;
            }
        }

        // Step 2: Mark presence by making value at index negative
        for (int i = 0; i < n; i++) {
            int num = Math.abs(nums[i]);
            if (num <= n) {
                nums[num - 1] = -Math.abs(nums[num - 1]);
            }
        }

        // Step 3: Find first positive value
        for (int i = 0; i < n; i++) {
            if (nums[i] > 0) {
                return i + 1;
            }
        }

        return n + 1;
    }
}
```

---

## Complexity Analysis

**Both Approaches:**
- **Time Complexity:** O(n)
  - Cycle sort: Each element swapped at most once to its position
  - Marking: Three passes through array
  - Total: O(n)

- **Space Complexity:** O(1)
  - In-place modification
  - No extra data structures

---

## Additional Notes

- **Edge Cases:**
  - Array with all negatives → return 1
  - Array with 1 element → check if it's 1
  - Array with consecutive 1 to n → return n+1
  - Large numbers beyond n → ignore them

- **Common Mistakes:**
  - Infinite loop in swapping (need proper condition check)
  - Not handling duplicates in cycle sort
  - Forgetting to return n+1 when all [1,n] are present

- **Why Cycle Sort Works:**
  ```
  We want: nums[0]=1, nums[1]=2, ..., nums[n-1]=n

  For each nums[i] in range [1,n]:
    Place it at index nums[i]-1

  Example: nums[i]=3 should go to index 2
  ```

- **Step-by-step Example:**
  ```
  nums = [3, 4, -1, 1]

  i=0: nums[0]=3, swap with nums[2]
       [−1, 4, 3, 1]
  i=0: nums[0]=−1, skip (out of range)

  i=1: nums[1]=4, swap with nums[3]
       [−1, 1, 3, 4]
  i=1: nums[1]=1, swap with nums[0]
       [1, −1, 3, 4]
  i=1: nums[1]=−1, skip

  i=2: nums[2]=3, already at correct position
  i=3: nums[3]=4, already at correct position

  Final: [1, −1, 3, 4]
  Answer: index 1 → return 2
  ```

- **Why Marking Works:**
  ```
  Use sign of nums[i] to indicate if (i+1) is present
  nums[i] < 0 means (i+1) exists in array
  nums[i] > 0 means (i+1) is missing
  ```

- **Similar Problems:**
  - Find Missing Number
  - Find All Numbers Disappeared in Array
  - Missing Element in Sorted Array
  - Find the Duplicate Number

- **Interview Tips:**
  - Start with HashSet approach (O(n) space)
  - Mention sorting doesn't work (O(n log n) time)
  - Then explain in-place marking or cycle sort
  - Emphasize O(1) space constraint
