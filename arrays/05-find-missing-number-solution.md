# Find Missing Number in Array (1 to N)

## Problem Description

Given an array `nums` containing `n` distinct numbers in the range `[0, n]`, return the only number in the range that is missing from the array.

**Constraints:**
- n == nums.length
- 1 <= n <= 10^4
- 0 <= nums[i] <= n
- All numbers in nums are unique

---

## Examples

### Example 1:
```
Input: nums = [3,0,1]
Output: 2
Explanation: n = 3 since there are 3 numbers, so all numbers are in the range [0,3].
2 is the missing number since it does not appear in nums.
```

### Example 2:
```
Input: nums = [0,1]
Output: 2
Explanation: n = 2 since there are 2 numbers, so all numbers are in the range [0,2].
2 is the missing number.
```

### Example 3:
```
Input: nums = [9,6,4,2,3,5,7,0,1]
Output: 8
Explanation: n = 9, numbers in range [0,9], 8 is missing.
```

---

## Approach/Intuition

There are multiple approaches to solve this problem:

**Approach 1: Sum Formula**
- Sum of numbers from 0 to n = n * (n + 1) / 2
- Calculate expected sum
- Calculate actual sum of array elements
- Missing number = expected sum - actual sum

**Approach 2: XOR**
- XOR of a number with itself is 0
- XOR all numbers from 0 to n with all array elements
- Duplicate numbers cancel out, leaving only the missing number

**Approach 3: HashSet**
- Add all array elements to a set
- Check which number from 0 to n is not in set

---

## Algorithm Steps

**Using Sum Formula:**
1. Calculate n (length of array)
2. Calculate expected sum: `n * (n + 1) / 2`
3. Calculate actual sum of array elements
4. Return `expectedSum - actualSum`

**Using XOR:**
1. Initialize result = n
2. XOR result with all indices and array values
3. Return result

---

## Java Solution

**Approach 1: Sum Formula (Recommended)**
```java
class Solution {
    public int missingNumber(int[] nums) {
        int n = nums.length;

        // Expected sum of numbers from 0 to n
        int expectedSum = n * (n + 1) / 2;

        // Calculate actual sum of array
        int actualSum = 0;
        for (int num : nums) {
            actualSum += num;
        }

        // Missing number is the difference
        return expectedSum - actualSum;
    }
}
```

**Approach 2: XOR (Handles Overflow)**
```java
class Solution {
    public int missingNumber(int[] nums) {
        int result = nums.length;  // Start with n

        // XOR all indices and values
        for (int i = 0; i < nums.length; i++) {
            result ^= i ^ nums[i];
        }

        return result;
    }
}
```

**Approach 3: HashSet**
```java
class Solution {
    public int missingNumber(int[] nums) {
        Set<Integer> set = new HashSet<>();

        // Add all array elements to set
        for (int num : nums) {
            set.add(num);
        }

        // Find which number from 0 to n is missing
        for (int i = 0; i <= nums.length; i++) {
            if (!set.contains(i)) {
                return i;
            }
        }

        return -1;  // Should never reach here
    }
}
```

---

## Complexity Analysis

**Sum Formula Approach:**
- **Time Complexity:** O(n) - single pass through array
- **Space Complexity:** O(1) - only using constant variables
- **Note:** May overflow for very large n

**XOR Approach:**
- **Time Complexity:** O(n) - single pass through array
- **Space Complexity:** O(1) - only using constant variables
- **Advantage:** No overflow issues

**HashSet Approach:**
- **Time Complexity:** O(n) - two passes (one to build set, one to find missing)
- **Space Complexity:** O(n) - storing all elements in set

---

## Additional Notes

- **Edge Cases:**
  - Array with single element [0] → missing = 1
  - Array with single element [1] → missing = 0
  - Missing number is n (largest)
  - Missing number is 0 (smallest)

- **Common Mistakes:**
  - Integer overflow with sum formula for large n
  - Not considering 0 as a valid number
  - Assuming array is sorted (it's not)

- **Which Approach to Use:**
  - **Sum Formula:** Simple and intuitive, good for interviews
  - **XOR:** Handles overflow, clever bit manipulation
  - **HashSet:** Less optimal but straightforward logic

- **Similar Problems:**
  - Find the Duplicate Number
  - Find All Numbers Disappeared in an Array
  - First Missing Positive
