# Wildcard Matching

## Problem Description

Given an input string `s` and a pattern `p`, implement wildcard pattern matching with support for `'?'` and `'*'`, where:
- `'?'` matches any single character.
- `'*'` matches any sequence of characters (including the empty sequence).

The matching should cover the **entire** input string (not partial).

**Constraints:**
- 0 <= s.length, p.length <= 2000
- `s` contains only lowercase English letters
- `p` contains only lowercase English letters, `'?'`, or `'*'`

---

## Examples

### Example 1:
```
Input: s = "aa", p = "a"
Output: false
Explanation: "a" does not match the entire string "aa".
```

### Example 2:
```
Input: s = "aa", p = "*"
Output: true
Explanation: '*' matches any sequence, including "aa".
```

### Example 3:
```
Input: s = "cb", p = "?a"
Output: false
Explanation: '?' matches 'c', but the second letter 'a' doesn't match 'b'.
```

---

## Approach/Intuition

- Use **2D dynamic programming** where `dp[i][j]` = true if `s[0..i-1]` matches `p[0..j-1]`.
- Base case: `dp[0][0] = true` (empty string matches empty pattern).
- `dp[0][j]` (empty `s` matched against a non-empty prefix of `p`) is true only if that prefix of `p` consists entirely of `'*'` characters (since `'*'` can match zero characters).
- Transition for `dp[i][j]`:
  - If `p[j-1] == '?'` or `p[j-1] == s[i-1]`: `dp[i][j] = dp[i-1][j-1]` (this character matches, carry forward the rest).
  - If `p[j-1] == '*'`: `dp[i][j] = dp[i-1][j] || dp[i][j-1]` — either the `'*'` consumes one character of `s` (`dp[i-1][j]`, and we stay on the same `'*'` to potentially consume more), or the `'*'` matches zero characters (`dp[i][j-1]`, moving past it in the pattern).
  - Otherwise, `dp[i][j] = false`.

**Key Insight:** A `'*'` is the only pattern character that can match a variable-length (including empty) sequence, so its DP transition must consider **both** "consume one more character of s while staying on this `*`" and "the `*` matches nothing, move to the next pattern character."

---

## Algorithm Steps

1. Let `m = s.length()`, `n = p.length()`.
2. Create a 2D boolean array `dp[m+1][n+1]`, all `false` initially.
3. Set `dp[0][0] = true`.
4. For `j` from 1 to n: `dp[0][j] = dp[0][j-1] && p[j-1] == '*'` (only leading `*`s can match an empty string).
5. For `i` from 1 to m, for `j` from 1 to n:
   - If `p[j-1] == '?' || p[j-1] == s[i-1]`: `dp[i][j] = dp[i-1][j-1]`.
   - Else if `p[j-1] == '*'`: `dp[i][j] = dp[i-1][j] || dp[i][j-1]`.
   - Else: `dp[i][j] = false`.
6. Return `dp[m][n]`.

---

## Java Solution

```java
class Solution {
    public boolean isMatch(String s, String p) {
        int m = s.length(), n = p.length();
        boolean[][] dp = new boolean[m + 1][n + 1];

        dp[0][0] = true;

        // Leading '*' characters in p can match an empty s
        for (int j = 1; j <= n; j++) {
            dp[0][j] = dp[0][j - 1] && p.charAt(j - 1) == '*';
        }

        for (int i = 1; i <= m; i++) {
            for (int j = 1; j <= n; j++) {
                char pc = p.charAt(j - 1);

                if (pc == '?' || pc == s.charAt(i - 1)) {
                    // Direct character match (or '?' wildcard)
                    dp[i][j] = dp[i - 1][j - 1];
                } else if (pc == '*') {
                    // '*' matches one more char of s (stay on '*'), or matches empty (move past '*')
                    dp[i][j] = dp[i - 1][j] || dp[i][j - 1];
                } else {
                    dp[i][j] = false;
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
- The full 2D DP table is stored; this can be optimized to O(n) using a rolling 1D array.

---

## Additional Notes

- **Edge Cases:**
  - Empty `s` and/or empty `p` (handled by base cases).
  - Pattern of all `'*'` characters (matches any string, including empty).
  - Pattern with no wildcards at all (degenerates to exact string equality, requiring equal lengths).
  - Consecutive `'*'` characters in the pattern (should behave the same as a single `'*'`).
- **Common Mistakes:**
  - Forgetting the special base-case row `dp[0][j]` for leading `'*'`s matching an empty string.
  - Mixing up the two cases for `'*'`: `dp[i-1][j]` (consume a character of `s`) vs. `dp[i][j-1]` (consume the `'*'` itself, matching zero characters) — swapping these breaks correctness.
  - Treating `'*'` as matching exactly one character like `'?'`, which is incorrect (it should match zero or more).
- **Alternative Approaches:**
  - **Greedy with backtracking:** Use two pointers and remember the last `'*'` position to backtrack to when a mismatch occurs; achieves O(m + n) average time with O(1) space in many cases, though worst case can still be O(mn).
  - **Space-optimized 1D DP:** Since row `i` only depends on row `i-1` and the current row up to `j-1`, use a single rolling array.
