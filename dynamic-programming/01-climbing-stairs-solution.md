# Climbing Stairs

## Problem Description

You are climbing a staircase. It takes `n` steps to reach the top. Each time you can either climb 1 or 2 steps. In how many distinct ways can you climb to the top?

**Constraints:**
- 1 <= n <= 45

---

## Examples

### Example 1:
```
Input: n = 2
Output: 2
Explanation: Two ways to climb to the top.
1. 1 step + 1 step
2. 2 steps
```

### Example 2:
```
Input: n = 3
Output: 3
Explanation: Three ways to climb to the top.
1. 1 step + 1 step + 1 step
2. 1 step + 2 steps
3. 2 steps + 1 step
```

---

## Approach/Intuition

**Key Insight:** This is Fibonacci in disguise!

**Recurrence Relation:**
```
To reach step n, you can come from:
- step (n-1) by taking 1 step
- step (n-2) by taking 2 steps

Therefore: ways(n) = ways(n-1) + ways(n-2)
```

**Base Cases:**
```
ways(1) = 1  (only one way: one 1-step)
ways(2) = 2  (two ways: 1+1 or 2)
```

**This is exactly the Fibonacci sequence!**
```
n:     1  2  3  4  5  6  7
ways:  1  2  3  5  8  13 21
fib:   1  1  2  3  5  8  13
```

---

## Algorithm Steps

**Top-Down (Recursion + Memoization):**
1. If n <= 2, return n
2. Use memo array to store computed results
3. If not computed: ways[n] = ways[n-1] + ways[n-2]
4. Return ways[n]

**Bottom-Up (Tabulation):**
1. Create dp array of size n+1
2. dp[1] = 1, dp[2] = 2
3. For i from 3 to n: dp[i] = dp[i-1] + dp[i-2]
4. Return dp[n]

**Space Optimized:**
1. Keep only last two values
2. Update them as we go

---

## Java Solution

**Approach 1: Bottom-Up DP (Tabulation)**
```java
class Solution {
    public int climbStairs(int n) {
        if (n <= 2) return n;

        int[] dp = new int[n + 1];
        dp[1] = 1;  // Base case
        dp[2] = 2;  // Base case

        for (int i = 3; i <= n; i++) {
            dp[i] = dp[i - 1] + dp[i - 2];
        }

        return dp[n];
    }
}
```

**Approach 2: Space Optimized (O(1) Space)**
```java
class Solution {
    public int climbStairs(int n) {
        if (n <= 2) return n;

        int prev2 = 1;  // ways(n-2)
        int prev1 = 2;  // ways(n-1)

        for (int i = 3; i <= n; i++) {
            int current = prev1 + prev2;
            prev2 = prev1;
            prev1 = current;
        }

        return prev1;
    }
}
```

**Approach 3: Top-Down (Recursion + Memoization)**
```java
class Solution {
    private int[] memo;

    public int climbStairs(int n) {
        memo = new int[n + 1];
        return helper(n);
    }

    private int helper(int n) {
        if (n <= 2) return n;

        if (memo[n] != 0) return memo[n];

        memo[n] = helper(n - 1) + helper(n - 2);
        return memo[n];
    }
}
```

**Approach 4: Pure Recursion (Not Recommended - TLE)**
```java
class Solution {
    public int climbStairs(int n) {
        if (n <= 2) return n;
        return climbStairs(n - 1) + climbStairs(n - 2);
    }
}
```

**Approach 5: Mathematical (Fibonacci Formula)**
```java
class Solution {
    public int climbStairs(int n) {
        double sqrt5 = Math.sqrt(5);
        double phi = (1 + sqrt5) / 2;
        double psi = (1 - sqrt5) / 2;

        // Fibonacci formula: fib(n) = (phi^n - psi^n) / sqrt5
        // Since ways(n) = fib(n+1)
        return (int) Math.round((Math.pow(phi, n + 1) - Math.pow(psi, n + 1)) / sqrt5);
    }
}
```

---

## Complexity Analysis

**Bottom-Up DP:**
- **Time Complexity:** O(n)
  - Single loop from 3 to n
- **Space Complexity:** O(n)
  - DP array of size n+1

**Space Optimized:**
- **Time Complexity:** O(n)
- **Space Complexity:** O(1)
  - Only two variables

**Top-Down (Memoization):**
- **Time Complexity:** O(n)
  - Each state computed once
- **Space Complexity:** O(n)
  - Memo array + recursion stack

**Pure Recursion:**
- **Time Complexity:** O(2^n)
  - Exponential - recomputes same states
- **Space Complexity:** O(n)
  - Recursion stack depth

**Mathematical:**
- **Time Complexity:** O(log n)
  - Power computation
- **Space Complexity:** O(1)

---

## Additional Notes

- **Edge Cases:**
  - n = 1 → 1 way
  - n = 2 → 2 ways
  - Large n (up to 45)

- **Common Mistakes:**
  - Starting DP from index 0 instead of 1
  - Off-by-one errors in base cases
  - Integer overflow (not an issue until n > 45)

- **Visualization:**
  ```
  n = 4:

  Step 4: Can come from step 3 or step 2
          ↓ 1-step        ↓ 2-steps
  Step 3: 3 ways    Step 2: 2 ways
  Total: 3 + 2 = 5 ways

  All paths to step 4:
  1. 1+1+1+1
  2. 1+1+2
  3. 1+2+1
  4. 2+1+1
  5. 2+2
  ```

- **Why It's Fibonacci:**
  ```
  n=1: 1 way
  n=2: 2 ways = F(3)
  n=3: 3 ways = F(4)
  n=4: 5 ways = F(5)
  n=5: 8 ways = F(6)

  ways(n) = F(n+1) where F is Fibonacci
  ```

- **DP State Definition:**
  ```
  dp[i] = number of ways to reach step i

  Recurrence:
  dp[i] = dp[i-1] + dp[i-2]

  Base cases:
  dp[1] = 1
  dp[2] = 2
  ```

- **Step-by-step Example (n=5):**
  ```
  dp[1] = 1
  dp[2] = 2
  dp[3] = dp[2] + dp[1] = 2 + 1 = 3
  dp[4] = dp[3] + dp[2] = 3 + 2 = 5
  dp[5] = dp[4] + dp[3] = 5 + 3 = 8
  ```

- **Extensions:**
  ```
  Q: What if you can climb 1, 2, or 3 steps?
  A: ways(n) = ways(n-1) + ways(n-2) + ways(n-3)

  Q: What if you can climb k steps?
  A: ways(n) = sum of ways(n-i) for i from 1 to k

  Q: What if some steps are broken?
  A: Skip those steps in recurrence
  ```

- **Similar Problems:**
  - Fibonacci Number
  - Min Cost Climbing Stairs
  - House Robber (similar DP pattern)
  - Jump Game

- **Why This is the "Hello World" of DP:**
  ```
  1. Simple recurrence relation
  2. Clear optimal substructure
  3. Overlapping subproblems
  4. Can be solved multiple ways
  5. Great for learning DP concepts
  ```

- **Interview Tips:**
  - Start with recurrence relation
  - Explain the Fibonacci connection
  - Show space optimization (O(1) space)
  - Walk through small example (n=4)
  - Mention pure recursion has exponential time (show you know pitfalls)

- **Follow-up Questions:**
  - Space optimize? → Use two variables
  - Handle very large n? → Matrix exponentiation or formula
  - Count paths with specific constraints? → Modify recurrence

- **Real-world Application:**
  - Path counting in graphs
  - Combinatorics problems
  - Resource allocation
  - Game theory (number of moves)
