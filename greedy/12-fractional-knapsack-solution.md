# Fractional Knapsack

## Problem Description

Given the weights and values of `n` items, in the form of two arrays `weight[]` and `value[]`, and a knapsack with a maximum weight capacity `W`, find the **maximum total value** that can be put into the knapsack.

Unlike the 0/1 Knapsack problem, in the **Fractional Knapsack** you are allowed to break items into smaller pieces — you can take **any fraction** of an item (a real number between 0 and 1 of its weight), not just take it whole or leave it entirely.

**Constraints:**
- 1 <= n <= 10^5
- 1 <= weight[i] <= 10^5
- 1 <= value[i] <= 10^5
- 0 <= W <= 10^5 (knapsack capacity)

---

## Examples

### Example 1:
```
Input: n = 3, W = 50
       weight = [10, 20, 30]
       value  = [60, 100, 120]
Output: 240.00
Explanation: value/weight ratios: item1=6.0, item2=5.0, item3=4.0
Take item1 fully (weight 10, value 60), remaining capacity = 40.
Take item2 fully (weight 20, value 100), remaining capacity = 20.
Take 20/30 (2/3) of item3: value = 120 * (20/30) = 80.
Total value = 60 + 100 + 80 = 240.00
```

### Example 2:
```
Input: n = 2, W = 10
       weight = [10, 20]
       value  = [60, 100]
Output: 60.00
Explanation: value/weight ratios: item1=6.0, item2=5.0
Item1 has the higher ratio, so it is taken first.
Take item1 fully (weight 10, value 60), remaining capacity = 0.
No capacity remains for item2, so its contribution is 0.
Total value = 60 + 0 = 60.00
```

### Example 3 (capacity exceeds total weight, edge case):
```
Input: n = 2, W = 100
       weight = [10, 20]
       value  = [60, 100]
Output: 160.00
Explanation: Total weight of all items = 30 <= W = 100, so every
item can be taken in full. Total value = 60 + 100 = 160.00, and
20 units of capacity go unused.
```

---

## Approach/Intuition

Because items can be broken into fractions, the problem reduces to a simple resource-allocation question: **"Which items give the most value per unit of weight?"**

**Key Insight (why greedy by value/weight ratio works):**
- Since any item can be split fractionally, there is no combinatorial "does it fit or not" decision like in 0/1 Knapsack — we can always use up capacity optimally by taking from the item with the **best value density** first.
- **Exchange argument:** Suppose an optimal solution takes a fraction of a lower-ratio item while leaving capacity unused on a higher-ratio item (or takes a lower-ratio item instead of more of a higher-ratio one). We could swap some weight from the lower-ratio item for equal weight of the higher-ratio item — this weight-for-weight replacement keeps total weight unchanged but strictly increases (or keeps equal) total value, since the higher-ratio item yields more value per unit weight. Repeating this exchange until no such swap is possible shows the greedy (always prefer higher ratio) solution is optimal.
- Therefore: **sort items by value/weight ratio in descending order**, then greedily fill the knapsack — take items whole while capacity allows, and take a **fraction** of the first item that doesn't fully fit, filling the remaining capacity exactly.
- This greedy strategy is only valid because fractional items are allowed. **0/1 Knapsack cannot use this greedy approach** — see Additional Notes.

---

## Algorithm Steps

1. For each item, compute its value-to-weight ratio: `ratio[i] = value[i] / weight[i]`.
2. **Sort items by ratio in descending order.**
3. Initialize `totalValue = 0.0` and `remainingCapacity = W`.
4. For each item (in ratio-descending order):
   - If `remainingCapacity == 0`, stop (knapsack is full).
   - If `weight[i] <= remainingCapacity`: take the **entire item**.
     - `totalValue += value[i]`
     - `remainingCapacity -= weight[i]`
   - Else: take a **fraction** of the item equal to `remainingCapacity / weight[i]`.
     - `totalValue += value[i] * (remainingCapacity / weight[i])`
     - `remainingCapacity = 0`
5. Return `totalValue`.

---

## Java Solution

```java
import java.util.Arrays;
import java.util.Comparator;

class Solution {
    // Helper class bundling weight and value together for sorting by ratio.
    // Not a strict LeetCode signature since this is a GfG-style problem.
    static class Item {
        int weight;
        int value;

        Item(int weight, int value) {
            this.weight = weight;
            this.value = value;
        }
    }

    public double fractionalKnapsack(int W, int[] weight, int[] value) {
        int n = weight.length;
        Item[] items = new Item[n];
        for (int i = 0; i < n; i++) {
            items[i] = new Item(weight[i], value[i]);
        }

        // Greedy choice: sort by value/weight ratio in descending order.
        // Using double division for ratio comparison; for very large inputs,
        // compare cross-products (v1 * w2 vs v2 * w1) to avoid floating point issues.
        Arrays.sort(items, (a, b) ->
            Double.compare((double) b.value / b.weight, (double) a.value / a.weight)
        );

        double totalValue = 0.0;
        int remainingCapacity = W;

        for (Item item : items) {
            if (remainingCapacity <= 0) {
                break; // knapsack is full
            }

            if (item.weight <= remainingCapacity) {
                // Take the whole item
                totalValue += item.value;
                remainingCapacity -= item.weight;
            } else {
                // Take a fraction of the item to exactly fill remaining capacity
                double fraction = (double) remainingCapacity / item.weight;
                totalValue += item.value * fraction;
                remainingCapacity = 0; // knapsack now full
            }
        }

        return totalValue;
    }
}
```

**Contrast: 0/1 Knapsack (why greedy fails, DP required)**
```java
class Solution01Knapsack {
    // Greedy by ratio does NOT work here because items cannot be split.
    // Must use DP instead. Included only for comparison/understanding.
    public int knapsack01(int W, int[] weight, int[] value) {
        int n = weight.length;
        int[][] dp = new int[n + 1][W + 1];

        for (int i = 1; i <= n; i++) {
            for (int w = 0; w <= W; w++) {
                dp[i][w] = dp[i - 1][w]; // don't take item i-1
                if (weight[i - 1] <= w) {
                    dp[i][w] = Math.max(dp[i][w],
                        dp[i - 1][w - weight[i - 1]] + value[i - 1]); // take item i-1
                }
            }
        }

        return dp[n][W];
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n log n)
- Sorting items by value/weight ratio dominates: `O(n log n)`.
- The single greedy pass to fill the knapsack is `O(n)`.
- Total: `O(n log n)`.

**Space Complexity:** O(n)
- The `Item[]` array holds `n` objects for sorting.
- Can be reduced by sorting index arrays instead of creating new objects, but `O(n)` auxiliary space is typical.

---

## Additional Notes

- **Edge Cases:**
  - `W = 0` → knapsack capacity is zero, total value is `0.0`.
  - `W >= sum(weight[i])` → every item is taken in full; no fractional item is needed.
  - All items have the same ratio → order among them doesn't matter, any selection filling `W` gives the same total value.
  - Single item with `weight > W` → only a fraction of it is taken.

- **Common Mistakes:**
  - Applying this exact greedy strategy to **0/1 Knapsack** — it does NOT work there because items can't be split; 0/1 Knapsack requires DP (see contrast code above). A classic counterexample: items (weight=10,value=60), (weight=20,value=100), (weight=30,value=120), W=50 — greedy-by-ratio in 0/1 setting would still try item1+item2 (weight 30, value 160) leaving capacity 20 wasted since item3 doesn't fit whole, but DP might find a better whole-item combination in other input variations.
  - Sorting by `value` alone or by `weight` alone instead of the `value/weight` ratio — this does not maximize value density.
  - Floating-point precision issues when comparing ratios for very large weight/value ranges — use cross-multiplication (`a.value * b.weight` vs `b.value * a.weight`) for exact integer comparison if precision matters.
  - Forgetting to break out of the loop once `remainingCapacity` reaches 0 — unnecessary extra iterations (not incorrect, just wasteful).

- **Alternative Approaches:**
  - A **max-heap** keyed by ratio can replace full sorting if items arrive in a stream and knapsack filling happens interleaved with insertions, but for a static list, sorting is simplest and equally efficient.

- **Similar Problems:**
  - 0/1 Knapsack (DP — greedy does not apply)
  - Job Sequencing Problem (also profit-density-driven greedy, but with discrete deadline slots)
  - Minimum Cost to Hire K Workers (ratio-based greedy with a heap)

- **Follow-up:**
  - What if multiple knapsacks were available instead of one? (Becomes a more complex bin-packing/allocation problem.)
  - What if items had a minimum required fraction (can't take an arbitrarily small sliver)? (Would need additional constraints handling, likely no longer pure greedy.)
