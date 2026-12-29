# Best Time to Buy and Sell Stock

## Problem Description

You are given an array `prices` where `prices[i]` is the price of a given stock on the ith day. You want to maximize your profit by choosing a single day to buy one stock and choosing a different day in the future to sell that stock. Return the maximum profit you can achieve from this transaction. If you cannot achieve any profit, return 0.

**Constraints:**
- 1 <= prices.length <= 10^5
- 0 <= prices[i] <= 10^4

---

## Examples

### Example 1:
```
Input: prices = [7,1,5,3,6,4]
Output: 5
Explanation: Buy on day 2 (price = 1) and sell on day 5 (price = 6), profit = 6-1 = 5.
Note that buying on day 2 and selling on day 1 is not allowed because you must buy before you sell.
```

### Example 2:
```
Input: prices = [7,6,4,3,1]
Output: 0
Explanation: In this case, no transactions are done and the max profit = 0.
```

---

## Approach/Intuition

**Key Insight:** We want to find the maximum difference between two prices where the smaller price comes before the larger price.

**Strategy:**
- Keep track of the minimum price seen so far (best buying point)
- For each price, calculate profit if we sell at current price (current - minimum)
- Update maximum profit if current profit is higher
- Update minimum price if current price is lower

**Why it works:** We're essentially finding the maximum difference between a valley (buy) and a peak (sell) that comes after it.

---

## Algorithm Steps

1. Initialize `minPrice` to a very large value (or first element)
2. Initialize `maxProfit` to 0
3. For each price in the array:
   - Calculate potential profit: `currentPrice - minPrice`
   - Update `maxProfit` if this profit is greater
   - Update `minPrice` if current price is lower
4. Return `maxProfit`

---

## Java Solution

```java
class Solution {
    public int maxProfit(int[] prices) {
        // Edge case: empty or single element array
        if (prices == null || prices.length == 0) {
            return 0;
        }

        int minPrice = Integer.MAX_VALUE;  // Track minimum price seen so far
        int maxProfit = 0;                 // Track maximum profit

        for (int price : prices) {
            // Update minimum price if current is lower
            if (price < minPrice) {
                minPrice = price;
            }
            // Calculate profit if we sell at current price
            else if (price - minPrice > maxProfit) {
                maxProfit = price - minPrice;
            }
        }

        return maxProfit;
    }
}
```

**Alternative Concise Version:**
```java
class Solution {
    public int maxProfit(int[] prices) {
        int minPrice = Integer.MAX_VALUE;
        int maxProfit = 0;

        for (int price : prices) {
            minPrice = Math.min(minPrice, price);
            maxProfit = Math.max(maxProfit, price - minPrice);
        }

        return maxProfit;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Single pass through the array
- Constant time operations for each element

**Space Complexity:** O(1)
- Only using two variables regardless of input size
- No additional data structures needed

---

## Additional Notes

- **Edge Cases:**
  - Empty array
  - Single element array (no profit possible)
  - Strictly decreasing prices (profit = 0)
  - All same prices (profit = 0)

- **Common Mistakes:**
  - Trying to find global max and min (max might come before min)
  - Using nested loops (O(n²) - inefficient)
  - Not handling the case where no profit is possible

- **Follow-up Questions:**
  - Best Time to Buy and Sell Stock II (multiple transactions allowed)
  - Best Time to Buy and Sell Stock III (at most 2 transactions)
  - Best Time to Buy and Sell Stock IV (at most k transactions)
  - Best Time to Buy and Sell Stock with Cooldown
  - Best Time to Buy and Sell Stock with Transaction Fee
