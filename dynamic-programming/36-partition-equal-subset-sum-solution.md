# Partition Equal Subset Sum

## Problem Description

Given a non-empty array `nums` containing **only positive integers**, find if the array can be partitioned into two subsets such that the sum of elements in both subsets is equal.

**Constraints:**
- 1 <= nums.length <= 200
- 1 <= nums[i] <= 100

---

## Examples

### Example 1:
```
Input: nums = [1,5,11,5]
Output: true
Explanation: Array can be partitioned as [1, 5, 5] and [11]
```

### Example 2:
```
Input: nums = [1,2,3,5]
Output: false
Explanation: Cannot partition into two equal sum subsets
```

---

## Approach/Intuition

**Key Insight:** This is a disguised **0/1 Knapsack** problem!

**Transformation:**
```
Partition into equal sums → Find subset with sum = totalSum / 2

If totalSum is odd: impossible to partition
If totalSum is even: find subset with sum = target
```

**Why it works:**
```
If we can find subset A with sum = totalSum/2
Then remaining elements (subset B) also sum = totalSum/2
Therefore, equal partition exists
```

**Recurrence Relation:**
```
dp[i][j] = can we make sum j using first i elements?

dp[i][j] = dp[i-1][j]  (don't take element i)
           OR
           dp[i-1][j-nums[i]]  (take element i, if nums[i] <= j)
```

---

## Algorithm Steps

**Bottom-Up DP:**
1. Calculate totalSum
2. If totalSum is odd, return false
3. Set target = totalSum / 2
4. Create dp[n+1][target+1] boolean array
5. Base case: dp[i][0] = true (sum 0 always possible)
6. For each element and sum:
   - Include or exclude element
7. Return dp[n][target]

**Space Optimized (1D):**
1. Use single dp array of size target+1
2. Process elements one by one
3. Update dp array from right to left

---

## Java Solution

**Approach 1: 2D DP**
```java
class Solution {
    public boolean canPartition(int[] nums) {
        int totalSum = 0;
        for (int num : nums) {
            totalSum += num;
        }

        // Odd sum cannot be partitioned equally
        if (totalSum % 2 != 0) {
            return false;
        }

        int target = totalSum / 2;
        int n = nums.length;

        // dp[i][j] = can make sum j using first i elements
        boolean[][] dp = new boolean[n + 1][target + 1];

        // Base case: sum 0 is always possible (take nothing)
        for (int i = 0; i <= n; i++) {
            dp[i][0] = true;
        }

        // Fill DP table
        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= target; j++) {
                // Don't take current element
                dp[i][j] = dp[i - 1][j];

                // Take current element (if possible)
                if (nums[i - 1] <= j) {
                    dp[i][j] = dp[i][j] || dp[i - 1][j - nums[i - 1]];
                }
            }
        }

        return dp[n][target];
    }
}
```

**Approach 2: Space Optimized (1D Array)**
```java
class Solution {
    public boolean canPartition(int[] nums) {
        int totalSum = 0;
        for (int num : nums) {
            totalSum += num;
        }

        if (totalSum % 2 != 0) {
            return false;
        }

        int target = totalSum / 2;

        // dp[j] = can we make sum j?
        boolean[] dp = new boolean[target + 1];
        dp[0] = true;  // sum 0 is always possible

        // Process each element
        for (int num : nums) {
            // Go backwards to avoid using same element twice
            for (int j = target; j >= num; j--) {
                dp[j] = dp[j] || dp[j - num];
            }
        }

        return dp[target];
    }
}
```

**Approach 3: Using HashSet**
```java
class Solution {
    public boolean canPartition(int[] nums) {
        int totalSum = 0;
        for (int num : nums) {
            totalSum += num;
        }

        if (totalSum % 2 != 0) {
            return false;
        }

        int target = totalSum / 2;

        // Set of all possible sums
        Set<Integer> possibleSums = new HashSet<>();
        possibleSums.add(0);

        for (int num : nums) {
            Set<Integer> newSums = new HashSet<>();

            for (int sum : possibleSums) {
                newSums.add(sum + num);
            }

            possibleSums.addAll(newSums);

            // Early termination
            if (possibleSums.contains(target)) {
                return true;
            }
        }

        return possibleSums.contains(target);
    }
}
```

**Approach 4: Bitset (Super Fast)**
```java
class Solution {
    public boolean canPartition(int[] nums) {
        int totalSum = 0;
        for (int num : nums) {
            totalSum += num;
        }

        if (totalSum % 2 != 0) {
            return false;
        }

        int target = totalSum / 2;

        // Use BitSet for extreme optimization
        BitSet dp = new BitSet(target + 1);
        dp.set(0);

        for (int num : nums) {
            // Shift and OR - represents adding num to all possible sums
            BitSet next = (BitSet) dp.clone();
            next.or(dp.get(0, target + 1 - num).shiftedLeftBy(num));
            dp = next;

            if (dp.get(target)) {
                return true;
            }
        }

        return dp.get(target);
    }
}
```

---

## Complexity Analysis

**2D DP:**
- **Time Complexity:** O(n × sum)
  - n = array length
  - sum = total sum / 2
- **Space Complexity:** O(n × sum)
  - 2D DP table

**1D DP (Optimized):**
- **Time Complexity:** O(n × sum)
- **Space Complexity:** O(sum)
  - Single DP array

**HashSet:**
- **Time Complexity:** O(n × sum)
  - Each element can create up to sum new sums
- **Space Complexity:** O(sum)
  - Store all possible sums

---

## Additional Notes

- **Edge Cases:**
  - Single element (cannot partition)
  - Two equal elements
  - All elements equal
  - Large sum values

- **Common Mistakes:**
  - Not checking if sum is odd first
  - Going forward instead of backward in 1D DP (uses element twice)
  - Integer overflow for very large sums

- **Why Backward in 1D DP:**
  ```
  Forward (WRONG):
  dp[j] uses dp[j-num] which might already be updated
  Can use same element multiple times!

  Backward (CORRECT):
  dp[j] uses dp[j-num] which is from previous iteration
  Each element used at most once
  ```

- **DP Table Example:**
  ```
  nums = [1,5,11,5], target = 11

        0  1  2  3  4  5  6  7  8  9  10 11
  []    T  F  F  F  F  F  F  F  F  F  F  F
  [1]   T  T  F  F  F  F  F  F  F  F  F  F
  [1,5] T  T  F  F  F  T  T  F  F  F  F  F
  [1,5,11] T T  F  F  F  T  T  F  F  F  F  T
  [1,5,11,5] T T F  F  F  T  T  F  F  F  T  T

  dp[4][11] = true ✓
  ```

- **Step-by-step (1D DP):**
  ```
  nums = [1,5,11,5], target = 11

  Initial: [T,F,F,F,F,F,F,F,F,F,F,F]

  After 1:  [T,T,F,F,F,F,F,F,F,F,F,F]
  After 5:  [T,T,F,F,F,T,T,F,F,F,F,F]
  After 11: [T,T,F,F,F,T,T,F,F,F,F,T]
  After 5:  [T,T,F,F,F,T,T,F,F,F,T,T]

  dp[11] = true ✓
  ```

- **Connection to 0/1 Knapsack:**
  ```
  Classic Knapsack:
  - Items with weights and values
  - Maximize value under weight limit

  This Problem:
  - Items are array elements
  - "Weight" and "value" are both the element value
  - Find if we can exactly fill "capacity" (target)
  ```

- **Why This is 0/1 Knapsack:**
  ```
  0/1 = Each element used at most once
  vs Unbounded = Each element can be used unlimited times

  Here: Each array element used 0 or 1 times
  Hence: 0/1 Knapsack variant
  ```

- **Similar Problems:**
  - Target Sum
  - Subset Sum Problem
  - Last Stone Weight II
  - Coin Change (unbounded knapsack)
  - 0/1 Knapsack

- **Follow-up Questions:**
  - Print the actual partition? (backtrack through DP table)
  - Partition into k subsets with equal sum? (harder, recursive backtracking)
  - Minimize difference instead of equal? (slight DP modification)

- **Interview Tips:**
  - Immediately recognize as subset sum problem
  - Explain transformation: equal partition → subset sum = total/2
  - Show space optimization from 2D to 1D
  - Explain why we go backward in 1D version
  - Walk through small example with DP table

- **Real-world Applications:**
  - Load balancing (distribute tasks evenly)
  - Resource allocation
  - Fair division problems
  - Partitioning data for parallel processing

- **Optimization Tricks:**
  ```
  1. Early termination: if dp[target] becomes true
  2. Sort array descending: large elements first might find solution faster
  3. If any element > target: return false immediately
  4. Use BitSet for massive speedup (bit-level operations)
  ```

- **Mathematical Insight:**
  ```
  This is NP-complete problem (subset sum)
  No known polynomial time algorithm for general case
  DP is pseudo-polynomial: O(n × sum), depends on sum value
  ```
