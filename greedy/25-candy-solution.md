# Candy

## Problem Description

There are `n` children standing in a line. Each child is assigned a rating value given in the integer array `ratings`.

You are giving candies to these children subjected to the following requirements:
- Each child must have at least one candy.
- Children with a higher rating get more candies than their **neighbors**.

Return the minimum number of candies you need to have to distribute the candies to the children.

**Constraints:**
- n == ratings.length
- 1 <= n <= 2 * 10^4
- 0 <= ratings[i] <= 2 * 10^4

---

## Examples

### Example 1:
```
Input: ratings = [1,0,2]
Output: 5
Explanation: You can allocate to the first, second and third child with 2, 1, 2 candies respectively.
```

### Example 2:
```
Input: ratings = [1,2,2]
Output: 4
Explanation: You can allocate to the first, second and third child with 1, 2, 1 candies respectively.
The third child gets 1 candy because it satisfies the above two conditions.
Note that the 2nd child gets 2 candies because it has a higher rating than its neighbor (the 1st child),
but the 3rd child does NOT need more candies than the 2nd child since their ratings are equal.
```

### Example 3:
```
Input: ratings = [1,3,4,5,2]
Output: 11
Explanation: One valid allocation is [1,2,3,4,1].
Ratings strictly increase from index 0 to 3, so candies must strictly increase too: 1,2,3,4.
Index 4 has a lower rating than index 3, so it only needs 1 (less than its left neighbor's 4 is satisfied
trivially since the rule only requires MORE candies for the HIGHER-rated neighbor).
```

---

## Approach/Intuition

**Greedy — Two-Pass Scan** is the classic optimal technique for this problem.

**Key Insight:** The constraint "a child with a higher rating than a neighbor must get more candies than that neighbor" is a **local, pairwise** constraint that must hold simultaneously with both the left neighbor and the right neighbor. A single left-to-right pass can only satisfy the constraint relative to the left neighbor; a single right-to-left pass can only satisfy it relative to the right neighbor. So we need **two passes**, and then combine them by taking the **maximum** of what each pass independently requires at every position.

**Why greedy works (exchange argument):**
- **Left-to-right pass:** If `ratings[i] > ratings[i-1]`, child `i` must have strictly more candies than child `i-1`. The cheapest way to guarantee this is `candies[i] = candies[i-1] + 1` — giving even one more candy than strictly necessary would only increase the total without helping satisfy any other constraint, so this is optimal for the left-side requirement alone.
- **Right-to-left pass:** Symmetrically, if `ratings[i] > ratings[i+1]`, child `i` needs `candies[i] = candies[i+1] + 1` to satisfy the right-side requirement, again using the minimal increment.
- **Combining:** Each child's final candy count must satisfy *both* the left constraint and the right constraint simultaneously. Since both are independently minimal lower bounds, taking `candies[i] = max(leftPass[i], rightPass[i])` is the smallest value that satisfies both — and it can be shown this never violates the other pass's already-satisfied relations (if `leftPass[i] < rightPass[i]`, then `ratings[i] > ratings[i+1]` was the binding constraint and `ratings[i] <= ratings[i-1]` was not binding, so raising `candies[i]` up to `rightPass[i]` doesn't break the left relation, because that relation was `>=` not a tight equality requirement — it only required "more than," which raising the value further still satisfies).
- This proves the two-pass max-combine approach yields the true minimum total.

**Strategy:**
1. Initialize every child with 1 candy (the baseline requirement).
2. Left-to-right pass: whenever `ratings[i] > ratings[i-1]`, set `candies[i] = candies[i-1] + 1`.
3. Right-to-left pass: whenever `ratings[i] > ratings[i+1]`, set `candies[i] = max(candies[i], candies[i+1] + 1)`.
4. Sum all values in `candies` for the answer.

---

## Algorithm Steps

1. Let `n = ratings.length`. If `n == 0`, return `0`; if `n == 1`, return `1`.
2. Create an array `candies` of size `n`, initialize every entry to `1`.
3. **Left-to-right pass:** for `i` from `1` to `n - 1`:
   - If `ratings[i] > ratings[i - 1]`, set `candies[i] = candies[i - 1] + 1`.
4. **Right-to-left pass:** for `i` from `n - 2` down to `0`:
   - If `ratings[i] > ratings[i + 1]`, set `candies[i] = Math.max(candies[i], candies[i + 1] + 1)`.
5. Sum all elements of `candies` and return the total.

---

## Java Solution

```java
class Solution {
    public int candy(int[] ratings) {
        int n = ratings.length;
        if (n <= 1) {
            return n;   // 0 or 1 child needs 0 or 1 candy respectively
        }

        int[] candies = new int[n];
        Arrays.fill(candies, 1);   // every child gets at least 1 candy

        // Left-to-right pass: satisfy the "higher rating than LEFT neighbor" rule
        for (int i = 1; i < n; i++) {
            if (ratings[i] > ratings[i - 1]) {
                candies[i] = candies[i - 1] + 1;
            }
        }

        // Right-to-left pass: satisfy the "higher rating than RIGHT neighbor" rule
        // Combine with the left pass by taking the max at each position
        for (int i = n - 2; i >= 0; i--) {
            if (ratings[i] > ratings[i + 1]) {
                candies[i] = Math.max(candies[i], candies[i + 1] + 1);
            }
        }

        // Sum up the minimum candies required
        int total = 0;
        for (int c : candies) {
            total += c;
        }
        return total;
    }
}
```

**Space-optimized O(1) extra space approach (single pass with slope/run tracking)**

This variant tracks the length of the current increasing run (`up`) and decreasing run (`down`) using the triangular-number formula `1+2+...+k = k*(k+1)/2` to compute candies for an entire run at once, adding `max(up, down)` once for the shared peak between an increasing run and the decreasing run that follows it.

```java
class Solution {
    public int candy(int[] ratings) {
        int n = ratings.length;
        if (n <= 1) {
            return n;
        }

        int candies = 1;     // candies given to the first child
        int up = 0;           // length of the current increasing run
        int down = 0;         // length of the current decreasing run
        int oldSlope = 0;     // slope of the previous step: 1, -1, or 0

        for (int i = 1; i < n; i++) {
            int newSlope = Integer.compare(ratings[i], ratings[i - 1]);

            // A run "ends" when an increasing run flattens out, or a
            // decreasing run flattens/reverses into an increase.
            // At that point, settle the candies owed for the up/down run
            // just completed (the peak between them is counted once, via max).
            if ((oldSlope > 0 && newSlope == 0) || (oldSlope < 0 && newSlope >= 0)) {
                candies += triangular(up) + triangular(down) + Math.max(up, down);
                up = 0;
                down = 0;
            }

            if (newSlope > 0) {
                up++;
            } else if (newSlope < 0) {
                down++;
            } else {
                candies++;   // flat: this child just needs 1 candy
            }

            oldSlope = newSlope;
        }

        // Settle the final run after the loop ends
        candies += triangular(up) + triangular(down) + Math.max(up, down);
        return candies;
    }

    // Sum of 1 + 2 + ... + k, i.e., total EXTRA candies for a run of length k
    // (each child in the run gets one more candy than the previous)
    private int triangular(int k) {
        return k * (k + 1) / 2;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Two linear passes over the `ratings` array (left-to-right and right-to-left), each O(n).
- Final summation is also O(n).
- Total: O(n).

**Space Complexity:** O(n)
- The `candies` array requires O(n) extra space.
- The single-pass slope-tracking variant reduces this to O(1) extra space, at the cost of trickier logic.

---

## Additional Notes

- **Edge Cases:**
  - All ratings equal, e.g. `[5,5,5,5]`: every child gets exactly 1 candy, total = `n`.
  - Strictly increasing ratings, e.g. `[1,2,3,4]`: total = `1+2+3+4 = 10`.
  - Strictly decreasing ratings, e.g. `[4,3,2,1]`: total = `4+3+2+1 = 10`.
  - Single child: total = `1`.
  - A "peak" in the middle, e.g. `[1,2,3,2,1]`, requires care that the peak's candy count satisfies both its increasing left-neighbor relation and decreasing right-neighbor relation (handled automatically by the max-combine in the two-pass approach).

- **Common Mistakes:**
  - Only doing a single left-to-right pass — this fails to satisfy the "higher rating than right neighbor" requirement for descending sequences.
  - Using `>=` instead of `>` when comparing ratings — the problem only requires *strictly higher* ratings to get *strictly more* candies; equal ratings impose no ordering constraint between neighbors.
  - Trying to solve with a naive greedy single pass without the max-combine step — this under-counts candies at "peak" positions where a child is higher than both neighbors.
  - Off-by-one errors in the right-to-left loop bounds (should start at `n - 2`, not `n - 1`).

- **Visualization:**
  ```
  ratings = [1, 3, 4, 5, 2]

  Left-to-right pass (increasing -> +1 from left neighbor):
  candies = [1, 2, 3, 4, 1]   (index 4: 2 < 5, so no change, stays 1)

  Right-to-left pass (increasing to the left -> max with right neighbor + 1):
  index 3: ratings[3]=5 > ratings[4]=2 -> candies[3] = max(4, 1+1) = 4  (no change)
  index 2: ratings[2]=4 < ratings[3]=5 -> no change
  index 1: ratings[1]=3 < ratings[2]=4 -> no change
  index 0: ratings[0]=1 < ratings[1]=3 -> no change

  Final candies = [1, 2, 3, 4, 1] -> sum = 11
  ```

- **Alternative Approaches:**
  - The O(1) space "slope counting" technique (peak/valley run-length tracking) achieves the same result without an auxiliary array, but is significantly more error-prone to implement correctly (as hinted by the tricky peak-correction logic above) — most interview settings accept the clearer two-pass O(n) space solution.
  - A stack-based single pass can also work but offers no real advantage over the two-pass approach.

- **Similar Problems:**
  - Trapping Rain Water (also uses a similar "combine left pass and right pass with max" pattern)
  - Problem #08 in this folder, "Candy Distribution" — a simpler introductory version of this same idea (often solved with just the two-pass technique on smaller constraints, without needing the full rigor of this LeetCode Hard variant).
  - Product of Array Except Self (same left/right combination pattern)

- **Follow-up:**
  - What if candies could be distributed in fractional amounts? (Changes nothing structurally, just changes the data type used.)
  - What if the children were arranged in a circle instead of a line? (The wrap-around neighbor relation breaks the simple two-pass approach and requires more careful handling, e.g., iterating twice around or using a modified difference-array technique.)
