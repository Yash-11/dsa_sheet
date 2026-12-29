# Distinct Subsequences

## Problem Description

Given two strings `s` and `t`, return the number of distinct subsequences of `s` which equal `t`. A subsequence is formed by deleting some (possibly zero) characters from `s` without changing the relative order of the remaining characters.

**Constraints:**
- 1 <= s.length, t.length <= 1000
- `s` and `t` consist of English letters

---

## Examples

### Example 1:
```
Input: s = "rabbbit", t = "rabbit"
Output: 3
Explanation: There are 3 ways to form "rabbit" from "rabbbit" by choosing which of the three 'b's to keep:
rabb(b)it, rab(b)bit, ra(b)bbit — each choice of which extra 'b' to drop gives a distinct subsequence match.
```

### Example 2:
```
Input: s = "babgbag", t = "bag"
Output: 5
Explanation: There are 5 distinct subsequences of s equal to "bag".
```

---

## Approach/Intuition

- This is a classic **2D dynamic programming** problem comparing two strings.
- Define `dp[i][j]` = number of distinct subsequences of `s[0..i-1]` that equal `t[0..j-1]`.
- For each character pair `s[i-1]` and `t[j-1]`:
  - If they match, we have two choices: use `s[i-1]` to match `t[j-1]` (carry forward `dp[i-1][j-1]`), OR skip `s[i-1]` entirely and still try to match `t[0..j-1]` using `s[0..i-2]` (carry forward `dp[i-1][j]`). Sum both.
  - If they don't match, `s[i-1]` cannot be used to match `t[j-1]`, so we can only skip it: `dp[i][j] = dp[i-1][j]`.
- Base case: `dp[i][0] = 1` for all `i` (empty `t` has exactly one subsequence match — the empty subsequence). `dp[0][j] = 0` for `j > 0` (can't match a non-empty `t` from an empty `s`).

**Key Insight:** When characters match, we must account for **both** possibilities — using the current character of `s` as part of the match, or not — since we're counting all distinct ways, not just checking feasibility.

---

## Algorithm Steps

1. Let `m = s.length()`, `n = t.length()`.
2. Create a 2D array `dp[m+1][n+1]`.
3. Set `dp[i][0] = 1` for all `i` from 0 to m.
4. For `i` from 1 to m, for `j` from 1 to n:
   - If `s[i-1] == t[j-1]`: `dp[i][j] = dp[i-1][j-1] + dp[i-1][j]`.
   - Else: `dp[i][j] = dp[i-1][j]`.
5. Return `dp[m][n]`.

---

## Java Solution

```java
class Solution {
    public int numDistinct(String s, String t) {
        int m = s.length(), n = t.length();
        int[][] dp = new int[m + 1][n + 1];

        // Base case: empty t matches every prefix of s exactly once
        for (int i = 0; i <= m; i++) {
            dp[i][0] = 1;
        }

        for (int i = 1; i <= m; i++) {
            for (int j = 1; j <= n; j++) {
                if (s.charAt(i - 1) == t.charAt(j - 1)) {
                    // Either use s[i-1] to match t[j-1], or skip s[i-1]
                    dp[i][j] = dp[i - 1][j - 1] + dp[i - 1][j];
                } else {
                    // Characters don't match; must skip s[i-1]
                    dp[i][j] = dp[i - 1][j];
                }
            }
        }

        return dp[m][n];
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(m * n)
- We fill an `(m+1) x (n+1)` table, doing O(1) work per cell.

**Space Complexity:** O(m * n)
- The full 2D DP table is stored; this can be optimized to O(n) using a rolling 1D array since each row only depends on the previous row.

---

## Additional Notes

- **Edge Cases:**
  - `t` is empty (answer is 1 — the empty subsequence).
  - `t` longer than `s` (answer is 0, since no subsequence of `s` can be longer than `s`).
  - `s == t` (answer is 1 — only one way to match exactly).
  - Results can grow very large (counts can exceed `int` range for long strings in theory, but per constraints here it fits in `int`; watch out for overflow in general).
- **Common Mistakes:**
  - Forgetting to add `dp[i-1][j]` when characters match (missing the "skip this character" option), which undercounts.
  - Incorrect base case initialization for `dp[i][0]` or `dp[0][j]`.
  - Off-by-one indexing confusion between the DP table (1-indexed conceptually) and the strings (0-indexed).
- **Alternative Approaches:**
  - **Space-optimized 1D DP:** Since row `i` only depends on row `i-1`, use a single array of size `n+1`, iterating `j` from `n` down to `1` to avoid overwriting values needed later in the same row.
  - **Top-down recursion with memoization:** `count(i, j)` = number of ways to match `t[0..j-1]` using `s[0..i-1]`, memoized on `(i, j)` pairs.
