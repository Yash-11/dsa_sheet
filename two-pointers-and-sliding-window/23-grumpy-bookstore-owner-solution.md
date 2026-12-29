# Grumpy Bookstore Owner

## Problem Description

There is one bookstore owner that has a store open for `n` minutes. Every minute, some number of customers enter the store. You are given an integer array `customers` of length `n`, where `customers[i]` is the number of customers that enter the store at the start of the `i`th minute and all those customers leave after the end of that minute.

On some minutes, the bookstore owner is **grumpy**. You are given a binary array `grumpy` where `grumpy[i]` is `1` if the bookstore owner is grumpy during the `i`th minute, and `0` otherwise.

When the bookstore owner is grumpy, the customers of that minute are **not satisfied**, otherwise, they are satisfied.

The bookstore owner knows a secret technique to keep themselves **not grumpy** for `minutes` consecutive minutes, but can only use it **once**.

Return the **maximum** number of customers that can be satisfied throughout the day.

**Constraints:**
- `n == customers.length == grumpy.length`
- 1 <= minutes <= n <= 2 * 10^4
- 0 <= customers[i] <= 1000
- `grumpy[i]` is either 0 or 1

---

## Examples

### Example 1:
```
Input: customers = [1,0,1,2,1,1,7,5], grumpy = [0,1,0,1,0,1,0,1], minutes = 3
Output: 16
Explanation: The bookstore owner keeps themselves not grumpy for the last 3 minutes.
The maximum number of customers that can be satisfied = 1 + 1 + 1 + 1 + 1 + 1 + 7 + 5 = 16.
```

### Example 2:
```
Input: customers = [1], grumpy = [0], minutes = 1
Output: 1
Explanation: The owner is never grumpy, so all 1 customer is already satisfied. Using the technique changes nothing.
```

### Example 3:
```
Input: customers = [4,10,10], grumpy = [1,1,0], minutes = 2
Output: 24
Explanation: Base satisfied customers (grumpy=0 minutes only) = 10 (minute 2).
Using the technique on minutes [0,1] adds 4 + 10 = 14 previously-lost customers.
Total = 10 + 14 = 24.
```

---

## Approach/Intuition

Split the problem into two parts:

1. **Customers that are already satisfied no matter what** — every minute where `grumpy[i] == 0`. Sum these up first; this is a fixed **baseline** that the secret technique cannot improve (using it during a non-grumpy minute wastes it).
2. **Customers that are currently lost because the owner is grumpy** — every minute where `grumpy[i] == 1`. The secret technique, applied to a contiguous window of `minutes` length, converts every grumpy minute *inside that window* into a satisfied one, recovering `customers[i]` for each such `i`.

Since the technique can only be used **once**, on a **fixed-length contiguous window**, the problem reduces to: *find the contiguous window of size `minutes` that recovers the maximum extra customers from currently-grumpy minutes*. That is exactly a **fixed-size sliding window maximum-sum** problem — identical in spirit to "Maximum Sum Subarray of Size K" but restricted to only the "grumpy" customers as the values being summed.

**Key Insight:** Precompute the baseline (non-grumpy) satisfied total once. Then slide a window of size `minutes` over the array, tracking the sum of `customers[i]` for grumpy minutes only inside the window (`extra`). Track the maximum `extra` seen across all windows. The final answer is `baseline + maxExtra`.

**Why this works:** The baseline is a constant that doesn't depend on where we place the window (non-grumpy customers are already counted regardless), so maximizing the *total* is equivalent to maximizing the *extra recovered from the window*, which is a straightforward fixed-size sliding window maximum-sum computation.

---

## Algorithm Steps

1. Initialize `baseline = 0` (customers already satisfied when `grumpy[i] == 0`).
2. Iterate through the array once: for every `i` where `grumpy[i] == 0`, add `customers[i]` to `baseline`.
3. Build the first window `[0, minutes - 1]`: compute `windowExtra` as the sum of `customers[i]` for indices in this window where `grumpy[i] == 1` (i.e., customers who would be recovered if the technique were applied here).
4. Set `maxExtra = windowExtra`.
5. Slide the window across the rest of the array, from `right = minutes` to `n - 1`:
   - If `grumpy[right] == 1`, add `customers[right]` to `windowExtra` (new grumpy minute enters window).
   - Let `left = right - minutes`. If `grumpy[left] == 1`, subtract `customers[left]` from `windowExtra` (old grumpy minute leaves window).
   - Update `maxExtra = max(maxExtra, windowExtra)`.
6. Return `baseline + maxExtra`.

---

## Java Solution

**Sliding Window (Optimal)**
```java
class Solution {
    public int maxSatisfied(int[] customers, int[] grumpy, int minutes) {
        int n = customers.length;

        // Step 1: baseline satisfied customers (minutes the owner is already not grumpy)
        int baseline = 0;
        for (int i = 0; i < n; i++) {
            if (grumpy[i] == 0) {
                baseline += customers[i];
            }
        }

        // Step 2: sum of customers lost to grumpiness within the first window
        int windowExtra = 0;
        for (int i = 0; i < minutes; i++) {
            if (grumpy[i] == 1) {
                windowExtra += customers[i];
            }
        }

        int maxExtra = windowExtra;

        // Step 3: slide the window across the rest of the array
        for (int right = minutes; right < n; right++) {
            // Character/minute entering the window on the right
            if (grumpy[right] == 1) {
                windowExtra += customers[right];
            }

            // Minute leaving the window on the left
            int left = right - minutes;
            if (grumpy[left] == 1) {
                windowExtra -= customers[left];
            }

            maxExtra = Math.max(maxExtra, windowExtra);
        }

        // Total satisfied = always-satisfied baseline + best recovery window
        return baseline + maxExtra;
    }
}
```

**Brute Force: Try Every Possible Window Position from Scratch**
```java
class Solution {
    public int maxSatisfied(int[] customers, int[] grumpy, int minutes) {
        int n = customers.length;
        int best = 0;

        // Try applying the technique starting at every valid position
        for (int start = 0; start + minutes <= n; start++) {
            int total = 0;
            for (int i = 0; i < n; i++) {
                boolean inTechniqueWindow = (i >= start && i < start + minutes);
                // Satisfied if not grumpy, OR the technique is active this minute
                if (grumpy[i] == 0 || inTechniqueWindow) {
                    total += customers[i];
                }
            }
            best = Math.max(best, total);
        }

        return best;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Computing the baseline is one O(n) pass.
- Building the first window is O(minutes), and sliding across the rest is O(n - minutes).
- Total: O(n), a single overall linear pass (the brute force above is O(n · minutes) or effectively O(n²) in the worst case, since it recomputes the full array sum for every window start).

**Space Complexity:** O(1)
- Only a constant number of running totals (`baseline`, `windowExtra`, `maxExtra`) are used, regardless of input size.

---

## Additional Notes

- **Edge Cases:**
  - `minutes == n` (technique covers the entire day) — `maxExtra` is simply the sum of all grumpy-minute customers
  - `minutes == 1` — the technique can only ever save a single minute; the window degenerates to picking the single largest `customers[i]` among grumpy minutes
  - Owner is never grumpy (`grumpy` is all zeros) — `maxExtra = 0`, technique changes nothing, answer equals the full customer sum
  - Owner is always grumpy — `baseline = 0`, answer is purely the best possible window sum

- **Common Mistakes:**
  - Forgetting to separate "baseline satisfied" from "extra recoverable" and instead trying to directly track a "total satisfied" sliding window, which incorrectly re-adds/removes non-grumpy customers who are unaffected by window position
  - Adding `customers[right]` / `customers[left]` unconditionally instead of only when `grumpy[...] == 1` — double counts customers who were already satisfied
  - Off-by-one on the `left = right - minutes` boundary, causing the window to be the wrong size

- **Visualization:**
  ```
  customers = [1,0,1,2,1,1,7,5]
  grumpy    = [0,1,0,1,0,1,0,1]
  minutes = 3

  baseline (grumpy=0 minutes: idx 0,2,4,6) = 1+1+1+7 = 10

  window [0,1,2]: grumpy minutes inside = idx1(0) -> extra=0
  slide -> window [1,2,3]: idx1(0)+idx3(2) -> extra=2
  slide -> window [2,3,4]: idx3(2) -> extra=2
  slide -> window [3,4,5]: idx3(2)+idx5(1) -> extra=3
  slide -> window [4,5,6]: idx5(1) -> extra=1
  slide -> window [5,6,7]: idx5(1)+idx7(5) -> extra=6  <- max!

  maxExtra = 6, answer = baseline + maxExtra = 10 + 6 = 16
  ```

- **Alternative Approaches:**
  - Brute force recomputation per window: O(n · minutes), correct but far slower for large inputs
  - Prefix sums of the "grumpy-only" customer array, then query each window's sum in O(1) after O(n) preprocessing — functionally equivalent to the sliding window but with slightly more bookkeeping

- **Similar Problems:**
  - Maximum Sum Subarray of Size K
  - Maximum Points You Can Obtain from Cards
  - Minimum Size Subarray Sum
  - Max Consecutive Ones III

- **Follow-up:**
  - What if the technique could be used more than once (e.g., `k` times, non-overlapping)? (Becomes a more general "maximum sum of k non-overlapping windows" DP problem)
  - What if `minutes` could vary and we needed the best window size too? (Would require trying all window sizes, losing the O(n) single-pass property)
