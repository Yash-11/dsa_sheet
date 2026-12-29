# Stock Buy and Sell II (multiple transactions)

## Problem Description

You are given an integer array `prices` where `prices[i]` is the price of a stock on day `i`. On each day you may buy and/or sell the stock any number of times, but you can hold at most one share at a time (you must sell before buying again). Find the maximum profit achievable.

**Constraints:**
- 1 <= prices.length <= 3 * 10^4
- 0 <= prices[i] <= 10^4

---

## Examples

### Example 1:
```
Input: prices = [7,1,5,3,6,4]
Output: 7
Explanation: Buy on day 2 (price=1), sell on day 3 (price=5), profit=4. Buy on day 4 (price=3), sell on day 5 (price=6), profit=3. Total = 7.
```

### Example 2:
```
Input: prices = [1,2,3,4,5]
Output: 4
Explanation: Buy on day 1, sell on day 5, profit=4 (equivalent to accumulating every daily gain).
```

---

## Approach/Intuition

**Greedy Insight:** Since we can make unlimited transactions, the maximum profit is simply the sum of every positive day-to-day price difference.

- Whenever `prices[i] > prices[i-1]`, it's profitable to have "bought" the day before and "sold" today — conceptually, we capture every upward price movement.
- This works because any complex multi-day rise can be decomposed into a sequence of consecutive one-day gains, and summing all positive consecutive differences equals the profit from buying at each local minimum and selling at each local maximum.

**Key Insight:** No need to explicitly track buy/sell days — just accumulate all positive adjacent differences.

---

## Algorithm Steps

1. Initialize `profit = 0`.
2. For each day `i` from `1` to `n-1`:
   - If `prices[i] > prices[i-1]`, add `prices[i] - prices[i-1]` to `profit`.
3. Return `profit`.

---

## Java Solution

```java
class Solution {
    public int maxProfit(int[] prices) {
        int profit = 0;

        for (int i = 1; i < prices.length; i++) {
            // Capture every positive price movement
            if (prices[i] > prices[i - 1]) {
                profit += prices[i] - prices[i - 1];
            }
        }

        return profit;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Single pass through the prices array.

**Space Complexity:** O(1)
- Only a running profit variable is used.

---

## Additional Notes

- **Edge Cases:**
  - Strictly decreasing prices → profit is 0 (never buy).
  - Single day → no transaction possible, profit is 0.
  - Constant prices → profit is 0.

- **Common Mistakes:**
  - Trying to explicitly track "buy" and "sell" indices, which is unnecessary and more error-prone than the greedy sum-of-positive-differences approach.
  - Confusing this with the single-transaction version (Best Time to Buy and Sell Stock I), which requires tracking a single minimum price instead of summing all gains.

- **Alternative Approaches:**
  - Dynamic Programming with `hold`/`notHold` states per day: `hold = max(hold, notHold - price)`, `notHold = max(notHold, hold + price)` — same O(n) time, generalizes better to variants with transaction fees or cooldowns.
