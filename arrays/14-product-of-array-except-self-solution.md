# Product of Array Except Self

## Problem Description

Given an integer array `nums`, return an array `answer` such that `answer[i]` is equal to the product of all the elements of `nums` except `nums[i]`. The product of any prefix or suffix of `nums` is guaranteed to fit in a 32-bit integer. You must write an algorithm that runs in O(n) time and without using the division operation.

**Constraints:**
- 2 <= nums.length <= 10^5
- -30 <= nums[i] <= 30
- The product of any prefix or suffix fits in a 32-bit integer

**Follow-up:** Can you solve it in O(1) extra space? (Output array doesn't count as extra space)

---

## Examples

### Example 1:
```
Input: nums = [1,2,3,4]
Output: [24,12,8,6]
Explanation:
answer[0] = 2*3*4 = 24
answer[1] = 1*3*4 = 12
answer[2] = 1*2*4 = 8
answer[3] = 1*2*3 = 6
```

### Example 2:
```
Input: nums = [-1,1,0,-3,3]
Output: [0,0,9,0,0]
Explanation:
answer[0] = 1*0*(-3)*3 = 0
answer[1] = (-1)*0*(-3)*3 = 0
answer[2] = (-1)*1*(-3)*3 = 9
answer[3] = (-1)*1*0*3 = 0
answer[4] = (-1)*1*0*(-3) = 0
```

---

## Approach/Intuition

**Key Insight:** Product except self = (product of all elements to the left) × (product of all elements to the right)

**Strategy:**
1. Calculate prefix products (product of all elements before index i)
2. Calculate suffix products (product of all elements after index i)
3. For each index i: `answer[i] = prefix[i] × suffix[i]`

**Optimization:** Instead of using separate arrays for prefix/suffix, we can:
- Use the answer array to store prefix products first
- Then multiply with suffix products in a single pass (from right to left)

**Why it works:**
```
nums    = [1, 2, 3, 4]
prefix  = [1, 1, 2, 6]  (product of elements before i)
suffix  = [24,12,4, 1]  (product of elements after i)
answer  = [24,12,8, 6]  (prefix[i] × suffix[i])
```

---

## Algorithm Steps

1. Create answer array of same length
2. **Left pass:** Calculate prefix products
   - `answer[i]` = product of all elements before i
3. **Right pass:** Multiply by suffix products
   - Maintain running product from right
   - `answer[i] *= rightProduct`
4. Return answer

---

## Java Solution

**Optimal: O(1) Extra Space**
```java
class Solution {
    public int[] productExceptSelf(int[] nums) {
        int n = nums.length;
        int[] answer = new int[n];

        // Left pass: answer[i] = product of all elements to the left
        answer[0] = 1;  // No elements to the left of first element
        for (int i = 1; i < n; i++) {
            answer[i] = answer[i - 1] * nums[i - 1];
        }

        // Right pass: multiply by product of all elements to the right
        int rightProduct = 1;  // No elements to the right of last element
        for (int i = n - 1; i >= 0; i--) {
            answer[i] *= rightProduct;
            rightProduct *= nums[i];
        }

        return answer;
    }
}
```

**Using Prefix and Suffix Arrays (O(n) Space)**
```java
class Solution {
    public int[] productExceptSelf(int[] nums) {
        int n = nums.length;
        int[] prefix = new int[n];
        int[] suffix = new int[n];
        int[] answer = new int[n];

        // Calculate prefix products
        prefix[0] = 1;
        for (int i = 1; i < n; i++) {
            prefix[i] = prefix[i - 1] * nums[i - 1];
        }

        // Calculate suffix products
        suffix[n - 1] = 1;
        for (int i = n - 2; i >= 0; i--) {
            suffix[i] = suffix[i + 1] * nums[i + 1];
        }

        // Calculate answer
        for (int i = 0; i < n; i++) {
            answer[i] = prefix[i] * suffix[i];
        }

        return answer;
    }
}
```

---

## Complexity Analysis

**Optimal Solution:**
- **Time Complexity:** O(n)
  - Left pass: O(n)
  - Right pass: O(n)
  - Total: O(n)

- **Space Complexity:** O(1)
  - Not counting output array (as per problem statement)
  - Only using constant extra variables

**Prefix/Suffix Arrays:**
- **Time Complexity:** O(n)
- **Space Complexity:** O(n) - two additional arrays

---

## Additional Notes

- **Edge Cases:**
  - Array with zeros (handle multiplication)
  - Array with two elements (minimum size)
  - All ones
  - Negative numbers

- **Common Mistakes:**
  - Using division (explicitly forbidden)
  - Using extra O(n) space when O(1) is possible
  - Not handling zeros correctly
  - Off-by-one errors in prefix/suffix calculation

- **Why Division Doesn't Work:**
  - Division approach: Calculate total product, divide by nums[i]
  - Fails when there are zeros in array
  - Problem explicitly forbids division

- **Step-by-step Example:**
  ```
  nums = [1, 2, 3, 4]

  After left pass:
  answer = [1, 1, 2, 6]

  Right pass (rightProduct starts at 1):
  i=3: answer[3] = 6 * 1 = 6,  rightProduct = 1 * 4 = 4
  i=2: answer[2] = 2 * 4 = 8,  rightProduct = 4 * 3 = 12
  i=1: answer[1] = 1 * 12 = 12, rightProduct = 12 * 2 = 24
  i=0: answer[0] = 1 * 24 = 24, rightProduct = 24 * 1 = 24

  Final answer = [24, 12, 8, 6]
  ```

- **Similar Problems:**
  - Trapping Rain Water (similar prefix/suffix pattern)
  - Maximum Product Subarray
  - Range Sum Query - Immutable
