# Maximum Subarray (Kadane's Algorithm)

## Problem Description

Given an integer array `nums`, find the subarray with the largest sum, and return its sum.

**Constraints:**
- 1 <= nums.length <= 10^5
- -10^4 <= nums[i] <= 10^4

---

## Examples

### Example 1:
```
Input: nums = [-2,1,-3,4,-1,2,1,-5,4]
Output: 6
Explanation: The subarray [4,-1,2,1] has the largest sum 6.
```

### Example 2:
```
Input: nums = [1]
Output: 1
Explanation: The subarray [1] has the largest sum 1.
```

### Example 3:
```
Input: nums = [5,4,-1,7,8]
Output: 23
Explanation: The subarray [5,4,-1,7,8] has the largest sum 23.
```

---

## Approach/Intuition

**Kadane's Algorithm** - Dynamic Programming approach:

**Key Insight:** At each position, we decide whether to:
1. Extend the existing subarray by including current element
2. Start a new subarray from current element

**Decision:** Include current element in existing subarray if `currentSum + nums[i] > nums[i]`, otherwise start fresh.

**Simplified:** Keep running sum. If it becomes negative, reset to 0 and start over.

**Why it works:** A negative sum will only decrease any future subarray sum, so it's better to start fresh.

---

## Algorithm Steps

1. Initialize `maxSum` to first element (or negative infinity)
2. Initialize `currentSum` to 0
3. For each element in array:
   - Add element to `currentSum`
   - Update `maxSum` if `currentSum` is greater
   - If `currentSum` becomes negative, reset to 0
4. Return `maxSum`

---

## Java Solution

**Kadane's Algorithm (Optimal)**
```java
class Solution {
    public int maxSubArray(int[] nums) {
        int maxSum = nums[0];      // Track maximum sum found
        int currentSum = 0;        // Current subarray sum

        for (int num : nums) {
            currentSum += num;          // Add current element

            // Update max if current sum is greater
            if (currentSum > maxSum) {
                maxSum = currentSum;
            }

            // Reset if current sum becomes negative
            if (currentSum < 0) {
                currentSum = 0;
            }
        }

        return maxSum;
    }
}
```

**Alternative: Standard DP Approach**
```java
class Solution {
    public int maxSubArray(int[] nums) {
        int maxSum = nums[0];
        int currentSum = nums[0];

        for (int i = 1; i < nums.length; i++) {
            // Either extend previous subarray or start new
            currentSum = Math.max(nums[i], currentSum + nums[i]);
            maxSum = Math.max(maxSum, currentSum);
        }

        return maxSum;
    }
}
```

**Divide and Conquer (O(n log n))**
```java
class Solution {
    public int maxSubArray(int[] nums) {
        return maxSubArrayHelper(nums, 0, nums.length - 1);
    }

    private int maxSubArrayHelper(int[] nums, int left, int right) {
        if (left == right) return nums[left];

        int mid = left + (right - left) / 2;

        int leftMax = maxSubArrayHelper(nums, left, mid);
        int rightMax = maxSubArrayHelper(nums, mid + 1, right);
        int crossMax = maxCrossingSum(nums, left, mid, right);

        return Math.max(Math.max(leftMax, rightMax), crossMax);
    }

    private int maxCrossingSum(int[] nums, int left, int mid, int right) {
        int sum = 0;
        int leftSum = Integer.MIN_VALUE;

        for (int i = mid; i >= left; i--) {
            sum += nums[i];
            leftSum = Math.max(leftSum, sum);
        }

        sum = 0;
        int rightSum = Integer.MIN_VALUE;

        for (int i = mid + 1; i <= right; i++) {
            sum += nums[i];
            rightSum = Math.max(rightSum, sum);
        }

        return leftSum + rightSum;
    }
}
```

---

## Complexity Analysis

**Kadane's Algorithm:**
- **Time Complexity:** O(n)
  - Single pass through array
  - Constant time operations per element

- **Space Complexity:** O(1)
  - Only using two variables
  - No additional data structures

**Divide and Conquer:**
- **Time Complexity:** O(n log n)
- **Space Complexity:** O(log n) - recursion stack

---

## Additional Notes

- **Edge Cases:**
  - All negative numbers (return least negative)
  - Single element array
  - All positive numbers (sum of entire array)
  - Mix of positive and negative

- **Common Mistakes:**
  - Initializing maxSum to 0 (fails when all numbers are negative)
  - Not resetting currentSum when it becomes negative
  - Trying to track subarray indices (different problem variant)

- **To Track Subarray Indices:**
```java
int maxSum = nums[0], currentSum = 0;
int start = 0, end = 0, tempStart = 0;

for (int i = 0; i < nums.length; i++) {
    currentSum += nums[i];

    if (currentSum > maxSum) {
        maxSum = currentSum;
        start = tempStart;
        end = i;
    }

    if (currentSum < 0) {
        currentSum = 0;
        tempStart = i + 1;
    }
}
```

- **Follow-up Questions:**
  - Maximum Product Subarray
  - Maximum Circular Subarray
  - K Concatenation Maximum Sum

- **Real-world Applications:**
  - Stock price analysis (best time to hold stock)
  - Finding most profitable period
  - Signal processing
