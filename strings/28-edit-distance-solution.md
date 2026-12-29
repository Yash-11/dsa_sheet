# Edit Distance

## Problem Description

Given two strings `word1` and `word2`, return the minimum number of operations required to convert `word1` to `word2`. You have the following three operations permitted on a word: insert a character, delete a character, or replace a character.

**Constraints:**
- 0 <= word1.length, word2.length <= 500
- `word1` and `word2` consist of lowercase English letters

---

## Examples

### Example 1:
```
Input: word1 = "horse", word2 = "ros"
Output: 3
Explanation:
horse -> rorse (replace 'h' with 'r')
rorse -> rose (remove 'r')
rose -> ros (remove 'e')
```

### Example 2:
```
Input: word1 = "intention", word2 = "execution"
Output: 5
Explanation: intention -> inention -> enention -> exention -> exection -> execution (5 edits total)
```

---

## Approach/Intuition

- Classic **2D dynamic programming** on two strings.
- Define `dp[i][j]` = minimum edit distance between `word1[0..i-1]` and `word2[0..j-1]`.
- Base cases: converting an empty string to a string of length `k` takes `k` insertions (`dp[0][j] = j`), and converting a string of length `k` to empty takes `k` deletions (`dp[i][0] = i`).
- Transition for `dp[i][j]`:
  - If `word1[i-1] == word2[j-1]`, no operation needed for this character: `dp[i][j] = dp[i-1][j-1]`.
  - Otherwise, take the minimum of three options plus 1:
    - **Replace:** `dp[i-1][j-1]` (fix both last characters via replacement)
    - **Delete:** `dp[i-1][j]` (delete last character of `word1`)
    - **Insert:** `dp[i][j-1]` (insert the needed character into `word1`)

**Key Insight:** Each cell `dp[i][j]` only depends on `dp[i-1][j-1]`, `dp[i-1][j]`, and `dp[i][j-1]` — the three "neighboring" subproblems representing match/replace, delete, and insert respectively — making this a textbook grid DP.

---

## Algorithm Steps

1. Let `m = word1.length()`, `n = word2.length()`.
2. Create a 2D array `dp[m+1][n+1]`.
3. Initialize `dp[i][0] = i` for all `i`, and `dp[0][j] = j` for all `j`.
4. For `i` from 1 to m, for `j` from 1 to n:
   - If `word1[i-1] == word2[j-1]`: `dp[i][j] = dp[i-1][j-1]`.
   - Else: `dp[i][j] = 1 + min(dp[i-1][j-1], dp[i-1][j], dp[i][j-1])`.
5. Return `dp[m][n]`.

---

## Java Solution

```java
class Solution {
    public int minDistance(String word1, String word2) {
        int m = word1.length(), n = word2.length();
        int[][] dp = new int[m + 1][n + 1];

        // Base cases: converting to/from an empty string
        for (int i = 0; i <= m; i++) {
            dp[i][0] = i;
        }
        for (int j = 0; j <= n; j++) {
            dp[0][j] = j;
        }

        for (int i = 1; i <= m; i++) {
            for (int j = 1; j <= n; j++) {
                if (word1.charAt(i - 1) == word2.charAt(j - 1)) {
                    // Characters match, no operation needed
                    dp[i][j] = dp[i - 1][j - 1];
                } else {
                    // Take the best of replace, delete, insert, plus 1 for the operation
                    dp[i][j] = 1 + Math.min(dp[i - 1][j - 1],
                                   Math.min(dp[i - 1][j], dp[i][j - 1]));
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
- The full 2D DP table is stored; this can be optimized to O(min(m, n)) using a rolling 1D array since each row only depends on the previous row.

---

## Additional Notes

- **Edge Cases:**
  - One or both strings are empty (answer equals the length of the non-empty string).
  - Identical strings (answer is 0).
  - Completely disjoint strings with no common characters (answer approaches `max(m, n)`).
- **Common Mistakes:**
  - Forgetting the `+1` for the operation cost in the replace/delete/insert branch.
  - Mixing up which DP transition corresponds to insert vs. delete (`dp[i][j-1]` is insert into `word1` — equivalently deleting from `word2`'s perspective — while `dp[i-1][j]` is delete from `word1`).
  - Incorrect base case initialization (should be `i` and `j`, not 0).
- **Alternative Approaches:**
  - **Space-optimized 1D DP:** Since row `i` only depends on row `i-1`, reduce to two 1D arrays (or one array with careful ordering) for O(min(m, n)) space.
  - **Top-down recursion with memoization:** `edit(i, j)` computed recursively and cached by `(i, j)` pair — same time complexity, uses call stack space instead of iteration.
