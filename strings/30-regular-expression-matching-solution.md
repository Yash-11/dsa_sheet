# Regular Expression Matching

## Problem Description

Given an input string `s` and a pattern `p`, implement regular expression matching with support for `'.'` and `'*'`, where:
- `'.'` matches any single character.
- `'*'` matches zero or more of the **preceding** element.

The matching should cover the **entire** input string (not partial).

**Constraints:**
- 1 <= s.length <= 20
- 1 <= p.length <= 30
- `s` contains only lowercase English letters
- `p` contains only lowercase English letters, `'.'`, and `'*'`
- It is guaranteed that for each appearance of `'*'`, there will be a previous valid character to match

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
Input: s = "aa", p = "a*"
Output: true
Explanation: '*' means zero or more of the preceding element, 'a'. So "aa" is matched (two a's).
```

### Example 3:
```
Input: s = "ab", p = ".*"
Output: true
Explanation: ".*" means "zero or more of any character", which matches any string, including "ab".
```

---

## Approach/Intuition

- Use **2D dynamic programming** where `dp[i][j]` = true if `s[0..i-1]` matches `p[0..j-1]`.
- Base case: `dp[0][0] = true` (empty matches empty).
- `dp[0][j]` (empty `s`) can be true only if `p[0..j-1]` consists of pairs like `x*` that can all reduce to zero occurrences.
- Transition for `dp[i][j]`, looking at `p[j-1]`:
  - If `p[j-1]` is `'.'` or equals `s[i-1]`: `dp[i][j] = dp[i-1][j-1]` (direct match, carry forward).
  - If `p[j-1] == '*'`: this `'*'` applies to `p[j-2]` (the character before it). Two cases:
    - **Zero occurrences:** ignore `"p[j-2]*"` entirely → `dp[i][j] = dp[i][j-2]`.
    - **One or more occurrences:** if `p[j-2]` matches `s[i-1]` (i.e., `p[j-2] == '.'` or `p[j-2] == s[i-1]`), we can "use" this occurrence and stay on the same `*` pattern to potentially match more → `dp[i][j] = dp[i][j] || dp[i-1][j]`.
  - Otherwise: `dp[i][j] = false`.

**Key Insight:** Unlike wildcard `'*'` (which stands alone), regex `'*'` always pairs with the character immediately before it, so its DP transition must consider "skip the pair entirely" (zero occurrences) and "consume one matching character of `s` while staying on the same pair" (one or more occurrences) — both are needed, combined with OR.

---

## Algorithm Steps

1. Let `m = s.length()`, `n = p.length()`.
2. Create a 2D boolean array `dp[m+1][n+1]`, all `false`.
3. Set `dp[0][0] = true`.
4. For `j` from 1 to n: if `p[j-1] == '*'`, set `dp[0][j] = dp[0][j-2]` (zero occurrences of the pair).
5. For `i` from 1 to m, for `j` from 1 to n:
   - If `p[j-1] == '.' || p[j-1] == s[i-1]`: `dp[i][j] = dp[i-1][j-1]`.
   - Else if `p[j-1] == '*'`:
     - `dp[i][j] = dp[i][j-2]` (zero occurrences).
     - If `p[j-2] == '.' || p[j-2] == s[i-1]`: `dp[i][j] = dp[i][j] || dp[i-1][j]` (one-or-more occurrences).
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

        // Handle patterns like a*, a*b*, a*b*c* matching an empty string
        for (int j = 1; j <= n; j++) {
            if (p.charAt(j - 1) == '*') {
                dp[0][j] = dp[0][j - 2];
            }
        }

        for (int i = 1; i <= m; i++) {
            for (int j = 1; j <= n; j++) {
                char pc = p.charAt(j - 1);

                if (pc == '.' || pc == s.charAt(i - 1)) {
                    // Direct character match ('.' or exact letter match)
                    dp[i][j] = dp[i - 1][j - 1];
                } else if (pc == '*') {
                    char prevPatternChar = p.charAt(j - 2);

                    // Zero occurrences of the preceding element + '*'
                    dp[i][j] = dp[i][j - 2];

                    // One or more occurrences, if the preceding element matches s[i-1]
                    if (prevPatternChar == '.' || prevPatternChar == s.charAt(i - 1)) {
                        dp[i][j] = dp[i][j] || dp[i - 1][j];
                    }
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
  - Pattern that reduces to matching empty string, e.g. `"a*b*c*"` vs `s = ""`.
  - Pattern starting with `'*'` — per constraints, this won't happen since `'*'` always has a valid preceding character, but implementations should still not crash on malformed input.
  - Pattern `".*"` matching any string.
  - Repeated characters, e.g. `s = "aaa"`, `p = "a*a"` (should be true: zero-or-more a's followed by one mandatory a).
- **Common Mistakes:**
  - Forgetting to handle `dp[0][j]` for leading zero-occurrence `'*'` patterns matching an empty string.
  - Only considering the "zero occurrences" case for `'*'` and missing the "one or more" case (or vice versa) — both must be OR'd together.
  - Accessing `p.charAt(j - 2)` without confirming `j >= 2` (guaranteed safe here since the problem guarantees `'*'` always has a preceding character, but worth being careful about in general regex implementations).
- **Alternative Approaches:**
  - **Top-down recursion with memoization:** `isMatch(i, j)` computed recursively and cached — same time complexity, more intuitive to derive but uses call stack space.
  - **Space-optimized 1D DP:** Since row `i` only depends on row `i-1` (and same-row values to the left), use a rolling array of size `n+1`.
