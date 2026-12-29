# House Robber

## Problem Description

You are a professional robber planning to rob houses along a street. Each house has a certain amount of money stashed. The only constraint stopping you from robbing each of them is that adjacent houses have security systems connected and **it will automatically contact the police if two adjacent houses were broken into on the same night**.

Given an integer array `nums` representing the amount of money of each house, return the maximum amount of money you can rob tonight **without alerting the police**.

**Constraints:**
- 1 <= nums.length <= 100
- 0 <= nums[i] <= 400

---

## Examples

### Example 1:
```
Input: nums = [1,2,3,1]
Output: 4
Explanation: Rob house 1 (money = 1) and then rob house 3 (money = 3).
Total = 1 + 3 = 4.
```

### Example 2:
```
Input: nums = [2,7,9,3,1]
Output: 12
Explanation: Rob house 1 (money = 2), rob house 3 (money = 9) and rob house 5 (money = 1).
Total = 2 + 9 + 1 = 12.
```

---

## Approach/Intuition

**Key Insight:** At each house, make a choice: rob it or skip it.

**Decision at house i:**
- **Rob house i:** Can't rob house i-1, so max = nums[i] + max(houses 0 to i-2)
- **Skip house i:** Can rob house i-1, so max = max(houses 0 to i-1)

**Recurrence Relation:**
```
dp[i] = max(nums[i] + dp[i-2], dp[i-1])
        ↑                      ↑
    rob current            skip current
```

**Base Cases:**
```
dp[0] = nums[0]              (only one house)
dp[1] = max(nums[0], nums[1]) (choose better of first two)
```

---

## Algorithm Steps

**Bottom-Up DP:**
1. Handle edge cases (0, 1, or 2 houses)
2. Create dp array
3. Set base cases: dp[0] and dp[1]
4. For each house i from 2 to n-1:
   - dp[i] = max(nums[i] + dp[i-2], dp[i-1])
5. Return dp[n-1]

**Space Optimized:**
1. Keep only last two values (prev2, prev1)
2. Update them as we go
3. Current = max(nums[i] + prev2, prev1)

---

## Java Solution

**Approach 1: Bottom-Up DP**
```java
class Solution {
    public int rob(int[] nums) {
        int n = nums.length;

        if (n == 1) return nums[0];
        if (n == 2) return Math.max(nums[0], nums[1]);

        int[] dp = new int[n];
        dp[0] = nums[0];
        dp[1] = Math.max(nums[0], nums[1]);

        for (int i = 2; i < n; i++) {
            // Rob current or skip current
            dp[i] = Math.max(nums[i] + dp[i - 2], dp[i - 1]);
        }

        return dp[n - 1];
    }
}
```

**Approach 2: Space Optimized (O(1) Space)**
```java
class Solution {
    public int rob(int[] nums) {
        int n = nums.length;

        if (n == 1) return nums[0];

        int prev2 = nums[0];                    // dp[i-2]
        int prev1 = Math.max(nums[0], nums[1]); // dp[i-1]

        if (n == 2) return prev1;

        for (int i = 2; i < n; i++) {
            int current = Math.max(nums[i] + prev2, prev1);
            prev2 = prev1;
            prev1 = current;
        }

        return prev1;
    }
}
```

**Approach 3: Even More Optimized**
```java
class Solution {
    public int rob(int[] nums) {
        int rob = 0;    // Max if we rob current house
        int notRob = 0; // Max if we don't rob current house

        for (int num : nums) {
            int newRob = notRob + num;     // Rob current, add to previous "not rob"
            int newNotRob = Math.max(rob, notRob); // Don't rob current, take max

            rob = newRob;
            notRob = newNotRob;
        }

        return Math.max(rob, notRob);
    }
}
```

**Approach 4: Top-Down (Recursion + Memoization)**
```java
class Solution {
    private int[] memo;

    public int rob(int[] nums) {
        memo = new int[nums.length];
        Arrays.fill(memo, -1);
        return helper(nums, nums.length - 1);
    }

    private int helper(int[] nums, int i) {
        if (i < 0) return 0;
        if (i == 0) return nums[0];

        if (memo[i] != -1) return memo[i];

        // Rob current or skip current
        memo[i] = Math.max(nums[i] + helper(nums, i - 2),
                           helper(nums, i - 1));
        return memo[i];
    }
}
```

---

## Complexity Analysis

**Bottom-Up DP:**
- **Time Complexity:** O(n)
  - Single pass through array
- **Space Complexity:** O(n)
  - DP array

**Space Optimized:**
- **Time Complexity:** O(n)
- **Space Complexity:** O(1)
  - Only two/three variables

**Top-Down:**
- **Time Complexity:** O(n)
  - Each state computed once
- **Space Complexity:** O(n)
  - Memo array + recursion stack

---

## Additional Notes

- **Edge Cases:**
  - Single house
  - Two houses (choose max)
  - All houses have same value
  - Houses with 0 value

- **Common Mistakes:**
  - Not handling n=1 and n=2 separately
  - Forgetting to take max of first two houses for dp[1]
  - Index out of bounds errors

- **Decision Tree (nums = [2,7,9,3,1]):**
  ```
  House 0 (2): Rob it → max = 2
  House 1 (7): Skip 0, rob 1 → max = 7
  House 2 (9): Rob 0 and 2 → max = 2+9=11 vs skip 2 → max = 7
               Choose 11
  House 3 (3): Rob 1 and 3 → 7+3=10 vs skip 3 → 11
               Choose 11
  House 4 (1): Rob 2 and 4 → 11+1=12 vs skip 4 → 11
               Choose 12
  ```

- **DP Table for [2,7,9,3,1]:**
  ```
  i:     0   1   2   3   4
  nums:  2   7   9   3   1
  dp:    2   7   11  11  12

  dp[2] = max(9+2, 7) = 11
  dp[3] = max(3+7, 11) = 11
  dp[4] = max(1+11, 11) = 12
  ```

- **Why This Pattern is Important:**
  ```
  "Take or skip" with constraints is very common:
  - House Robber II (circular)
  - House Robber III (binary tree)
  - Delete and Earn
  - Paint House
  - Best Time to Buy and Sell Stock with Cooldown
  ```

- **Visualization of Choice:**
  ```
  For house i, two options:

  Option 1: Rob it
  [... i-2] + nums[i]  [skip i-1]

  Option 2: Skip it
  [... i-1]

  Take maximum of both options
  ```

- **State Transition:**
  ```
  State: dp[i] = maximum money robbed from houses 0 to i

  Transition:
  - If rob house i: can't rob i-1, use dp[i-2]
  - If skip house i: can use dp[i-1]

  dp[i] = max(nums[i] + dp[i-2], dp[i-1])
  ```

- **Similar Problems:**
  - House Robber II (houses in circle)
  - House Robber III (houses in binary tree)
  - Delete and Earn
  - Maximum Sum of Non-Adjacent Elements
  - Paint House (multiple choices per state)

- **Follow-up Questions:**
  - What if houses are in a circle? (House Robber II)
  - What if houses form a binary tree? (House Robber III)
  - What if you can rob k non-adjacent houses? (modify recurrence)
  - Minimize instead of maximize? (same approach, use min)

- **Interview Tips:**
  - Start with recurrence relation
  - Explain the "rob or skip" decision clearly
  - Show space optimization
  - Walk through example with DP table
  - Mention this is a classic "take or skip with constraint" pattern

- **Real-world Applications:**
  - Resource allocation with conflicts
  - Task scheduling with dependencies
  - Investment portfolio selection
  - Gene sequence selection

- **Extension to K Steps Apart:**
  ```java
  // Can't rob houses within k distance
  dp[i] = max(nums[i] + dp[i-k-1], dp[i-1])
  ```

- **Why Space Optimization Works:**
  ```
  We only ever look back 2 steps
  Don't need to store entire history
  prev2 and prev1 are sufficient
  ```
