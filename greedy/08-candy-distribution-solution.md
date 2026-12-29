# Candy Distribution

## Problem Description

There are `n` children standing in a line, each assigned a rating value given in an array `ratings`. You are giving candies to these children subject to the following requirements:

- Each child must get **at least one candy**.
- Children with a **higher rating** get **more candies than their immediate neighbor** (only compared to the child directly to the left and directly to the right).

Return the **minimum number of candies** you need to distribute to satisfy the above requirements.

This is the introductory version of the problem — ratings only need to be compared with **immediate neighbors**, and ties (equal ratings) place no constraint between neighbors. (A harder LeetCode-style variant, "Candy", is covered separately with a more rigorous two-pass proof.)

**Constraints:**
- 1 <= n <= 2 * 10^4
- 0 <= ratings[i] <= 2 * 10^4

---

## Examples

### Example 1:
```
Input: ratings = [1, 0, 2]
Output: 5
Explanation: Distribute candies as [2, 1, 2].
- Child 0 (rating 1) > Child 1 (rating 0) -> 2 > 1 ✓
- Child 2 (rating 2) > Child 1 (rating 0) -> 2 > 1 ✓
Total = 2 + 1 + 2 = 5
```

### Example 2:
```
Input: ratings = [1, 2, 2]
Output: 4
Explanation: Distribute candies as [1, 2, 1].
- Child 1 (rating 2) > Child 0 (rating 1) -> 2 > 1 ✓
- Child 1 and Child 2 have equal ratings (2 == 2), so no ordering
  is required between them; giving child 2 just 1 candy is valid.
Total = 1 + 2 + 1 = 4
```

### Example 3 (edge case):
```
Input: ratings = [1, 3, 4, 5, 2]
Output: 11
Explanation: Distribute candies as [1, 2, 3, 4, 1].
Ratings are strictly increasing for the first four children, so
candies increase 1, 2, 3, 4. The last child has a lower rating
than its left neighbor, so it only needs the minimum, 1.
Total = 1 + 2 + 3 + 4 + 1 = 11
```

---

## Approach/Intuition

Each child's candy count is influenced by **two independent constraints**:
1. Its relationship with the **left** neighbor (must have more candy if rating is higher going left-to-right).
2. Its relationship with the **right** neighbor (must have more candy if rating is higher going right-to-left).

Trying to satisfy both directions in a single pass is error-prone because a child's correct candy count can depend on information from both sides at once. The clean greedy trick is to **split the problem into two independent left-to-right and right-to-left passes**, then combine the results by taking the **maximum** at each position.

**Key Insight (why greedy works):**
- A single left-to-right pass can correctly enforce "if `ratings[i] > ratings[i-1]` then `candies[i] > candies[i-1]`" for every `i`, because by the time we reach index `i`, `candies[i-1]` is already finalized for this direction.
- Symmetrically, a right-to-left pass enforces the mirror constraint against the right neighbor.
- Since both constraints must hold **simultaneously**, and each pass computes the **minimum candies needed to satisfy only its own direction**, taking `max(left[i], right[i])` for each child gives the minimum candies that satisfies **both** directions at once. Taking the max never violates the other direction's constraint because we only ever increase a value that was already valid for that direction (a still-larger count relative to a smaller neighbor value remains larger).
- This is a classic **greedy + two-pass** technique: reduce a bidirectional constraint into two simpler unidirectional greedy sweeps and merge with `max`.

---

## Algorithm Steps

1. If there is only one child, return `1`.
2. Create an array `candies[]` of size `n`, initialize every value to `1` (everyone gets at least one candy).
3. **Left-to-right pass:** for `i` from `1` to `n-1`:
   - If `ratings[i] > ratings[i-1]`, set `candies[i] = candies[i-1] + 1`.
4. **Right-to-left pass:** for `i` from `n-2` down to `0`:
   - If `ratings[i] > ratings[i+1]`, set `candies[i] = max(candies[i], candies[i+1] + 1)`.
5. Sum all values in `candies[]` and return the total.

---

## Java Solution

```java
class Solution {
    public int candy(int[] ratings) {
        int n = ratings.length;
        if (n <= 1) {
            return n; // 0 or 1 child needs 0 or 1 candy respectively
        }

        int[] candies = new int[n];
        Arrays.fill(candies, 1); // every child gets at least 1 candy

        // Left-to-right pass: satisfy the "left neighbor" constraint
        for (int i = 1; i < n; i++) {
            if (ratings[i] > ratings[i - 1]) {
                candies[i] = candies[i - 1] + 1;
            }
        }

        // Right-to-left pass: satisfy the "right neighbor" constraint
        // Merge with the left pass result using max so both constraints hold
        for (int i = n - 2; i >= 0; i--) {
            if (ratings[i] > ratings[i + 1]) {
                candies[i] = Math.max(candies[i], candies[i + 1] + 1);
            }
        }

        // Sum up the total candies distributed
        int total = 0;
        for (int c : candies) {
            total += c;
        }
        return total;
    }
}
```

**Space-Optimized Approach (O(1) extra space)**
```java
class Solution {
    // Avoids the candies[] array by tracking running up/down slope lengths.
    // More subtle to reason about; useful as a follow-up optimization.
    public int candy(int[] ratings) {
        int n = ratings.length;
        if (n <= 1) return n;

        int total = 1;   // candies given to the first child
        int up = 0;       // length of current increasing run (ending here)
        int down = 0;     // length of current decreasing run (ending here)
        int peak = 0;      // candies given at the last peak

        for (int i = 1; i < n; i++) {
            if (ratings[i] > ratings[i - 1]) {
                up++;
                down = 0;
                peak = up + 1;
                total += peak;
            } else if (ratings[i] == ratings[i - 1]) {
                up = 0;
                down = 0;
                peak = 1;
                total += 1;
            } else {
                up = 0;
                down++;
                // If the decreasing run is longer than the last peak,
                // the peak child itself needs one extra candy.
                total += down + (down >= peak ? 1 : 0);
            }
        }
        return total;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Two linear passes over the ratings array (left-to-right and right-to-left), plus a final linear summation.
- Total work is `O(n) + O(n) + O(n) = O(n)`.

**Space Complexity:** O(n)
- The `candies[]` array stores one integer per child.
- The space-optimized alternative achieves O(1) extra space by tracking slope lengths instead of a full array.

---

## Additional Notes

- **Edge Cases:**
  - Single child (`n = 1`) → answer is `1`.
  - All ratings equal → every child gets exactly `1` candy, total = `n`.
  - Strictly increasing ratings → candies form `1, 2, 3, ..., n`.
  - Strictly decreasing ratings → candies form `n, n-1, ..., 1`.

- **Common Mistakes:**
  - Trying to solve it in a single pass without considering both neighbors — this fails on "peak" and "valley" patterns.
  - Using `>=` instead of `>` when comparing ratings — equal ratings do **not** require more candy.
  - Forgetting to take the `max` in the second pass and instead overwriting `candies[i]`, which can violate the left-to-right constraint already established.

- **Alternative Approaches:**
  - The O(1) space slope-tracking method shown above avoids the extra array but is harder to reason about and prove correct — good as a follow-up once the two-pass approach is understood.

- **Similar Problems:**
  - Candy (LeetCode 135 — the stricter/harder variant with a full exchange-argument proof)
  - Trapping Rain Water (also solved via two directional passes merged with max/min)
  - Product of Array Except Self (prefix/suffix pass pattern)

- **Follow-up:**
  - What if candies must be distributed in a circle instead of a line? (Circular neighbor constraints make this significantly harder.)
  - The full LeetCode "Candy" problem (#25 in this series) formalizes this exact two-pass approach with a rigorous correctness proof — worth revisiting after mastering this simpler version.
