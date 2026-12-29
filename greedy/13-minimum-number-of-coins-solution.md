# Minimum Number of Coins (Greedy, Indian Denomination)

## Problem Description

Given a target value `V` and an unlimited supply of coins/notes of the Indian currency denominations `{1, 2, 5, 10, 20, 50, 100, 500, 2000}`, find the **minimum number of coins/notes** needed to make the change for `V`. You may output the actual denominations used or just their count.

This problem assumes the **standard Indian currency system**, whose denominations happen to form a "canonical" coin system — a greedy, largest-denomination-first approach is provably optimal for it. (This greedy approach does **not** generalize to arbitrary denomination sets — see Additional Notes.)

**Constraints:**
- 1 <= V <= 10^9
- Denominations available: `{1, 2, 5, 10, 20, 50, 100, 500, 2000}` (unlimited supply of each)

---

## Examples

### Example 1:
```
Input: V = 70
Output: [50, 20]
Explanation: Using the largest denomination first:
  70 -> take 50, remaining 20
  20 -> take 20, remaining 0
Total coins/notes used = 2.
```

### Example 2:
```
Input: V = 121
Output: [100, 20, 1]
Explanation: 
  121 -> take 100, remaining 21
  21  -> take 20, remaining 1
  1   -> take 1, remaining 0
Total coins/notes used = 3.
```

### Example 3 (edge case, V = 0):
```
Input: V = 0
Output: []
Explanation: No coins are needed to make a value of 0.
Total coins/notes used = 0.
```

---

## Approach/Intuition

Since the Indian currency system is **canonical** (a mathematical property some denomination sets have), the greedy strategy of always picking the **largest denomination that does not exceed the remaining amount** produces the minimum possible count of coins/notes.

**Key Insight (why greedy works here, and why it's special):**
- A denomination system is called **canonical** if the greedy algorithm always produces an optimal (minimum-count) solution for every possible value. The Indian system `{1, 2, 5, 10, 20, 50, 100, 500, 2000}`, much like the US system `{1, 5, 10, 25}`, has this property due to how each denomination relates to the ones below it.
- **Why the greedy choice is safe:** at each step, using the largest available denomination `d <= remaining` can never be worse than using a smaller one, because for canonical systems, any optimal solution can be shown (via exchange argument / case analysis of the specific denominations) to never need more than a bounded, small number of coins of any denomination smaller than the next larger one — using the larger denomination first only reduces the total count needed.
- **Important caveat:** this greedy correctness is a property of the *specific* denomination set, not of greedy algorithms on coin change in general. For arbitrary denominations (e.g., `{1, 3, 4}` for value `6`), the greedy approach can produce a suboptimal answer — see the counterexample and DP alternative below.

---

## Algorithm Steps

1. Create a list of denominations sorted in **descending order**: `[2000, 500, 100, 50, 20, 10, 5, 2, 1]`.
2. Initialize `remaining = V` and an empty result list `coinsUsed`.
3. For each denomination `d` in the sorted list (largest to smallest):
   - While `d <= remaining`:
     - Add `d` to `coinsUsed`.
     - Subtract: `remaining -= d`.
4. Once `remaining == 0`, stop — `coinsUsed` contains the minimum set of denominations, and `coinsUsed.size()` is the minimum count.

---

## Java Solution

```java
import java.util.ArrayList;
import java.util.List;

class Solution {
    // Denominations of Indian currency, sorted descending for greedy selection.
    private static final int[] DENOMINATIONS = {2000, 500, 100, 50, 20, 10, 5, 2, 1};

    public List<Integer> minCoins(int v) {
        List<Integer> coinsUsed = new ArrayList<>();
        int remaining = v;

        // Greedy: always use as many of the largest applicable denomination as possible
        for (int denom : DENOMINATIONS) {
            while (denom <= remaining) {
                coinsUsed.add(denom);
                remaining -= denom;
            }
        }

        return coinsUsed; // coinsUsed.size() gives the minimum count
    }

    // Convenience overload returning just the count, if that's all that's needed
    public int minCoinCount(int v) {
        int remaining = v;
        int count = 0;

        for (int denom : DENOMINATIONS) {
            if (denom <= remaining) {
                int use = remaining / denom;   // how many of this denomination fit
                count += use;
                remaining -= use * denom;
            }
        }

        return count;
    }
}
```

**Why Greedy Fails for Arbitrary Denominations (DP Alternative)**
```java
import java.util.Arrays;

class Solution {
    // General Coin Change (minimum coins) via DP — works for ANY denomination set,
    // including non-canonical ones where greedy fails.
    // Example counterexample: denominations = {1, 3, 4}, V = 6
    //   Greedy: 4 + 1 + 1 = 3 coins
    //   Optimal: 3 + 3 = 2 coins  <-- greedy is WRONG here
    public int minCoinsDP(int[] denominations, int v) {
        int[] dp = new int[v + 1];
        Arrays.fill(dp, Integer.MAX_VALUE - 1); // avoid overflow when adding 1 below
        dp[0] = 0;

        for (int amount = 1; amount <= v; amount++) {
            for (int coin : denominations) {
                if (coin <= amount) {
                    dp[amount] = Math.min(dp[amount], dp[amount - coin] + 1);
                }
            }
        }

        return dp[v] >= Integer.MAX_VALUE - 1 ? -1 : dp[v]; // -1 if V cannot be formed
    }
}
```

---

## Complexity Analysis

**Time Complexity:**
- **Greedy (Indian denomination) approach:** O(D + V/d_min) in the worst case using repeated subtraction (`D` = number of denominations, constant here at 9), or **O(D)** using the division-based `minCoinCount` variant since each denomination is processed in O(1) via `remaining / denom`. In practice, effectively O(1) since there are only 9 fixed denominations.
- **DP approach (general case):** O(V * D) where `D` is the number of denominations — needed because greedy is not guaranteed correct for arbitrary sets.

**Space Complexity:**
- **Greedy approach:** O(V/d_min) in the worst case for the `coinsUsed` list (bounded by the count of coins returned, typically small); O(1) for the count-only variant.
- **DP approach:** O(V) for the `dp[]` array.

---

## Additional Notes

- **Edge Cases:**
  - `V = 0` → no coins needed, empty result.
  - `V` exactly equal to a denomination → single coin used.
  - Very large `V` (up to 10^9) → the greedy division-based `minCoinCount` variant handles this efficiently in O(1) per denomination; the naive while-loop (repeated subtraction) version would be far too slow and should be avoided for large values — use division instead.

- **Common Mistakes:**
  - Assuming greedy coin change **always** works for any denomination set — a very common misconception. It only works for **canonical** systems like the Indian/US currency. Always verify (or be told) that the denomination set is canonical before applying greedy.
  - Using repeated subtraction (`while (denom <= remaining) remaining -= denom`) for huge `V` — this can be slow; prefer `remaining / denom` and `remaining % denom` for O(1) per denomination.
  - Forgetting to sort denominations in descending order if they aren't already provided sorted.

- **Alternative Approaches:**
  - **Dynamic Programming** (shown above) is the general, always-correct solution for the "minimum coins" problem with arbitrary denominations, at the cost of higher time complexity O(V * D) instead of near O(1).
  - **BFS on amounts** (treating each denomination as a graph edge) is another general (non-greedy) technique equivalent in complexity to the DP approach.

- **Similar Problems:**
  - Coin Change (LeetCode 322) — the general, non-canonical version requiring DP
  - Coin Change II (count number of ways, not minimum coins)
  - Fractional Knapsack (also a greedy-by-ratio problem, but for a fundamentally different, always-greedy-correct reason)

- **Follow-up:**
  - How would you determine whether an arbitrary denomination set is canonical (greedy-safe)? (This is a non-trivial research question in combinatorics — no simple universal test exists; specific sets must generally be verified via DP comparison against greedy for a range of values.)
  - What if you needed to also minimize the *number of distinct denominations* used, not just count? (A different, more constrained optimization.)
