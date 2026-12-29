# Coin Change (Minimum Coins)

## Problem Description

You are given an integer array `coins` representing coins of different denominations and an integer `amount` representing a total amount of money. Return the fewest number of coins that you need to make up that amount. If that amount of money cannot be made up by any combination of the coins, return `-1`. You may assume that you have an infinite number of each kind of coin.

**Constraints:**
- 1 <= coins.length <= 12
- 1 <= coins[i] <= 2^31 - 1
- 0 <= amount <= 10^4

---

## Examples

### Example 1:
```
Input: coins = [1,2,5], amount = 11
Output: 3
Explanation: 11 = 5 + 5 + 1 (3 coins)
```

### Example 2:
```
Input: coins = [2], amount = 3
Output: -1
Explanation: Cannot make amount 3 with only coin 2
```

### Example 3:
```
Input: coins = [1], amount = 0
Output: 0
Explanation: 0 amount needs 0 coins
```

---

## Approach/Intuition

**Key Insight:** For each amount, try all coins and take minimum.

**Recurrence Relation:**
```
dp[amount] = min number of coins to make amount

For each coin:
  If coin <= amount:
    dp[amount] = min(dp[amount], 1 + dp[amount - coin])
```

**Base Case:**
```
dp[0] = 0  (0 coins needed for amount 0)
```

**Example Walkthrough:**
```
coins = [1,2,5], amount = 11

dp[0] = 0
dp[1] = 1 (one 1-coin)
dp[2] = 1 (one 2-coin)
dp[3] = 2 (1+2 or 1+1+1, choose min = 2)
...
dp[11] = 3 (5+5+1)
```

---

## Algorithm Steps

**Bottom-Up DP:**
1. Create dp array of size amount+1
2. Initialize all to infinity (or amount+1)
3. Set dp[0] = 0 (base case)
4. For each amount from 1 to target:
   - For each coin:
     - If coin <= amount:
       - dp[amount] = min(dp[amount], 1 + dp[amount-coin])
5. Return dp[amount] if valid, else -1

---

## Java Solution

**Approach 1: Bottom-Up DP**
```java
class Solution {
    public int coinChange(int[] coins, int amount) {
        // dp[i] = minimum coins needed to make amount i
        int[] dp = new int[amount + 1];

        // Initialize with impossible value
        Arrays.fill(dp, amount + 1);

        // Base case
        dp[0] = 0;

        // Fill DP table
        for (int i = 1; i <= amount; i++) {
            for (int coin : coins) {
                if (coin <= i) {
                    // Try using this coin
                    dp[i] = Math.min(dp[i], 1 + dp[i - coin]);
                }
            }
        }

        // Return result
        return dp[amount] > amount ? -1 : dp[amount];
    }
}
```

**Approach 2: Top-Down (Recursion + Memoization)**
```java
class Solution {
    private int[] memo;

    public int coinChange(int[] coins, int amount) {
        memo = new int[amount + 1];
        Arrays.fill(memo, -2);  // -2 means not computed
        int result = helper(coins, amount);
        return result == Integer.MAX_VALUE ? -1 : result;
    }

    private int helper(int[] coins, int amount) {
        if (amount == 0) return 0;
        if (amount < 0) return Integer.MAX_VALUE;

        if (memo[amount] != -2) {
            return memo[amount];
        }

        int minCoins = Integer.MAX_VALUE;

        for (int coin : coins) {
            int result = helper(coins, amount - coin);
            if (result != Integer.MAX_VALUE) {
                minCoins = Math.min(minCoins, 1 + result);
            }
        }

        memo[amount] = minCoins;
        return minCoins;
    }
}
```

**Approach 3: BFS (Level-order for shortest path)**
```java
class Solution {
    public int coinChange(int[] coins, int amount) {
        if (amount == 0) return 0;

        Queue<Integer> queue = new LinkedList<>();
        boolean[] visited = new boolean[amount + 1];

        queue.offer(0);
        visited[0] = true;
        int level = 0;

        while (!queue.isEmpty()) {
            int size = queue.size();
            level++;

            for (int i = 0; i < size; i++) {
                int current = queue.poll();

                for (int coin : coins) {
                    int next = current + coin;

                    if (next == amount) {
                        return level;
                    }

                    if (next < amount && !visited[next]) {
                        visited[next] = true;
                        queue.offer(next);
                    }
                }
            }
        }

        return -1;
    }
}
```

---

## Complexity Analysis

**Bottom-Up DP:**
- **Time Complexity:** O(amount × n)
  - amount iterations
  - n coins to check each time
- **Space Complexity:** O(amount)
  - DP array

**Top-Down (Memoization):**
- **Time Complexity:** O(amount × n)
  - Each state computed once
  - n coins per state
- **Space Complexity:** O(amount)
  - Memo array + recursion stack

**BFS:**
- **Time Complexity:** O(amount × n)
- **Space Complexity:** O(amount)
  - Queue and visited array

---

## Additional Notes

- **Edge Cases:**
  - amount = 0 → return 0
  - No solution possible → return -1
  - Single coin type
  - Coin value equals amount

- **Common Mistakes:**
  - Not initializing dp with large value
  - Returning dp[amount] when it's still infinity
  - Not checking if coin <= amount
  - Integer overflow (use amount+1, not Integer.MAX_VALUE)

- **DP Table Example (coins=[1,2,5], amount=11):**
  ```
  Amount:  0  1  2  3  4  5  6  7  8  9  10 11
  dp:      0  1  1  2  2  1  2  2  3  3  2  3

  dp[6] = min(dp[6-1]+1, dp[6-2]+1, dp[6-5]+1)
        = min(dp[5]+1, dp[4]+1, dp[1]+1)
        = min(2, 3, 2) = 2
  ```

- **Step-by-step for amount=11:**
  ```
  dp[11]:
    Try coin 1: 1 + dp[10] = 1 + 2 = 3
    Try coin 2: 1 + dp[9] = 1 + 3 = 4
    Try coin 5: 1 + dp[6] = 1 + 2 = 3

  dp[11] = min(3, 4, 3) = 3
  ```

- **Why Initialize with amount+1:**
  ```
  Maximum possible coins = amount (all 1-coins)
  So amount+1 is impossible value
  Safe for comparison without overflow
  ```

- **Reconstructing Solution:**
  ```java
  // Track which coin was used
  int[] parent = new int[amount + 1];

  // During DP update:
  if (1 + dp[i - coin] < dp[i]) {
      dp[i] = 1 + dp[i - coin];
      parent[i] = coin;
  }

  // Reconstruct path:
  List<Integer> coins = new ArrayList<>();
  int curr = amount;
  while (curr > 0) {
      coins.add(parent[curr]);
      curr -= parent[curr];
  }
  ```

- **Comparison with Greedy:**
  ```
  Greedy (always take largest): DOESN'T WORK

  Example: coins = [1, 3, 4], amount = 6
  Greedy: 4 + 1 + 1 = 3 coins
  Optimal: 3 + 3 = 2 coins ✓

  DP is necessary for optimal solution
  ```

- **Similar Problems:**
  - Coin Change II (count combinations)
  - Perfect Squares
  - Minimum Cost For Tickets
  - Minimum Falling Path Sum

- **Classic Unbounded Knapsack Pattern:**
  ```
  This is unbounded knapsack:
  - Unlimited supply of each coin
  - Minimize number of items (coins)
  - Reach exact capacity (amount)
  ```

- **Follow-up Questions:**
  - Count number of ways? (Coin Change II)
  - Limited supply of each coin? (0/1 Knapsack variant)
  - Print the actual coins used? (backtrack with parent array)

- **Interview Tips:**
  - Explain recurrence clearly: min(1 + dp[amount-coin])
  - Mention why greedy fails
  - Show DP table for small example
  - Discuss initialization (amount+1 vs Integer.MAX_VALUE)
  - Can mention BFS as alternative (treats as shortest path problem)

- **Optimization:**
  ```
  Sort coins in descending order:
  - Try larger coins first
  - Might find solution faster
  - Doesn't change complexity though
  ```

- **Why BFS Works:**
  ```
  Treat as shortest path problem:
  - Nodes: amounts from 0 to target
  - Edges: adding a coin
  - Find shortest path from 0 to amount
  - BFS gives shortest path = minimum coins
  ```
