# Best Time to Buy and Sell Stock II

## Problem Description

You are given an integer array `prices` where `prices[i]` is the price of a given stock on the `i-th` day.

On each day, you may decide to buy and/or sell the stock. You can only hold **at most one** share of the stock at any time. However, you can buy it then immediately sell it on the **same day**.

Find and return the **maximum profit** you can achieve. There is no limit on the number of transactions you can complete.

**Constraints:**
- 1 <= prices.length <= 3 * 10^4
- 0 <= prices[i] <= 10^4

---

## Examples

### Example 1:
```
Input: prices = [7,1,5,3,6,4]
Output: 7
Explanation: Buy on day 2 (price = 1) and sell on day 3 (price = 5), profit = 5 - 1 = 4.
Then buy on day 4 (price = 3) and sell on day 5 (price = 6), profit = 6 - 3 = 3.
Total profit is 4 + 3 = 7.
```

### Example 2:
```
Input: prices = [1,2,3,4,5]
Output: 4
Explanation: Buy on day 1 (price = 1) and sell on day 5 (price = 5), profit = 5 - 1 = 4.
Total profit is 4.
Note that you cannot buy on day 1, buy again on day 2 and sell them later, as you are
engaging multiple transactions at the same time. You must sell before buying again.
```

### Example 3:
```
Input: prices = [7,6,4,3,1]
Output: 0
Explanation: There is no way to make a positive profit, so we never enter a transaction,
and the max profit is 0.
```

---

## Approach/Intuition

This is a **greedy "capture every upward swing"** problem. Since there is no limit on the number of transactions, and we can buy and sell on the same day, the problem reduces to summing up every profitable consecutive price increase.

**Key Insight:** Any price sequence can be decomposed into consecutive "uphill" and "downhill" runs. The maximum profit is achieved by buying at the start of every uphill run and selling at its peak — equivalently, this is the same as summing `prices[i] - prices[i-1]` for every day where the price increased from the previous day.

**Why greedy works (exchange argument):**
- Consider any optimal sequence of buy/sell transactions. Any single transaction that spans multiple days, say buy on day `a` and sell on day `b` (`a < b`), can be decomposed into buying on day `a`, selling on day `a+1`, buying again on day `a+1`, selling on day `a+2`, ..., up through day `b`. Summing these single-day differences `(prices[a+1]-prices[a]) + (prices[a+2]-prices[a+1]) + ... + (prices[b]-prices[b-1])` telescopes exactly to `prices[b] - prices[a]`, the original transaction's profit — so the decomposition never loses profit.
- Therefore, we can always restrict ourselves to only "one-day" transactions without any loss of optimality. A one-day transaction from day `i-1` to day `i` is only worth taking if `prices[i] > prices[i-1]` (positive profit); otherwise, skipping it is at least as good (0 or negative kept out).
- Summing all positive single-day differences gives the maximum achievable total profit.

**Strategy:**
1. Walk through the prices array from day 1 onward.
2. Whenever today's price is higher than yesterday's, add the difference to our running profit (this simulates "buying yesterday, selling today").
3. Return the total accumulated profit.

---

## Algorithm Steps

1. Initialize `totalProfit = 0`.
2. For `i` from `1` to `prices.length - 1`:
   - If `prices[i] > prices[i - 1]`, add `prices[i] - prices[i - 1]` to `totalProfit`.
3. Return `totalProfit`.

---

## Java Solution

```java
class Solution {
    public int maxProfit(int[] prices) {
        int totalProfit = 0;

        // Walk through consecutive days and capture every upward price movement
        for (int i = 1; i < prices.length; i++) {
            if (prices[i] > prices[i - 1]) {
                // "Buy" the day before, "sell" today — capture this uphill segment
                totalProfit += prices[i] - prices[i - 1];
            }
        }

        return totalProfit;
    }
}
```

**Alternative: Explicit Buy/Sell State Tracking (Peak-Valley Approach)**
```java
class Solution {
    public int maxProfit(int[] prices) {
        if (prices.length == 0) return 0;

        int totalProfit = 0;
        int i = 0;
        int n = prices.length;

        while (i < n - 1) {
            // Find the next local valley (buy point)
            while (i < n - 1 && prices[i] >= prices[i + 1]) {
                i++;
            }
            int buy = prices[i];

            // Find the next local peak (sell point)
            while (i < n - 1 && prices[i] <= prices[i + 1]) {
                i++;
            }
            int sell = prices[i];

            totalProfit += sell - buy;
        }

        return totalProfit;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Both approaches make a single linear pass through the `prices` array.

**Space Complexity:** O(1)
- Only a constant number of variables are used to track running profit and indices.

---

## Additional Notes

- **Edge Cases:**
  - Empty or single-element array → profit is 0 (no transactions possible).
  - Strictly decreasing prices → profit is 0 (never buy).
  - Strictly increasing prices → profit equals `prices[n-1] - prices[0]`.
  - All prices equal → profit is 0.

- **Common Mistakes:**
  - Trying to track explicit "buy" and "sell" days and getting confused with overlapping transactions — the single-pass "sum positive differences" trick avoids this complexity entirely.
  - Confusing this problem with "Best Time to Buy and Sell Stock I" (only one transaction allowed), which requires tracking the minimum price seen so far instead of summing differences.
  - Forgetting that buying and selling on the same day is allowed (which is why the greedy same-day-adjacent-difference approach is valid).

- **Alternative Approaches:**
  - **Dynamic Programming:** Track two states per day — `hold` (max profit if holding a stock) and `notHold` (max profit if not holding). Transition: `hold = max(hold, notHold - price)`, `notHold = max(notHold, hold + price)`. This generalizes well to variants of the problem (e.g., with cooldown or transaction fees) but is unnecessary overhead for this specific unlimited-transactions variant.
  - **Peak-Valley:** Explicitly find local minima (buy) and local maxima (sell) pairs, shown above — mathematically equivalent to the greedy sum-of-differences approach.

- **Similar Problems:**
  - Best Time to Buy and Sell Stock (single transaction, DP/greedy with min-tracking)
  - Best Time to Buy and Sell Stock III (at most 2 transactions)
  - Best Time to Buy and Sell Stock IV (at most k transactions)
  - Best Time to Buy and Sell Stock with Cooldown
  - Best Time to Buy and Sell Stock with Transaction Fee

- **Follow-up:**
  - What if each transaction incurred a fixed fee? The greedy "sum every positive difference" approach breaks down, and DP with hold/notHold states becomes necessary.
  - What if there was a cooldown period after selling before you could buy again? Requires a DP state machine with an additional "cooldown" state.
