# Longest Common Subsequence

## Problem Description

Given two strings `text1` and `text2`, return the length of their longest common subsequence. If there is no common subsequence, return 0.

A **subsequence** of a string is a new string generated from the original string with some characters (can be none) deleted without changing the relative order of the remaining characters.

A **common subsequence** of two strings is a subsequence that is common to both strings.

**Constraints:**
- 1 <= text1.length, text2.length <= 1000
- text1 and text2 consist of only lowercase English characters

---

## Examples

### Example 1:
```
Input: text1 = "abcde", text2 = "ace"
Output: 3
Explanation: The longest common subsequence is "ace" with length 3.
```

### Example 2:
```
Input: text1 = "abc", text2 = "abc"
Output: 3
Explanation: The longest common subsequence is "abc" with length 3.
```

### Example 3:
```
Input: text1 = "abc", text2 = "def"
Output: 0
Explanation: There is no common subsequence.
```

---

## Approach/Intuition

**Key Insight:** Compare characters from both strings, make decisions.

**Recurrence Relation:**
```
If text1[i] == text2[j]:
    dp[i][j] = 1 + dp[i-1][j-1]  (match found, extend LCS)

Else:
    dp[i][j] = max(dp[i-1][j], dp[i][j-1])  (skip from either string)
```

**DP State:**
```
dp[i][j] = LCS length of text1[0...i-1] and text2[0...j-1]
```

**Base Cases:**
```
dp[0][j] = 0  (empty text1)
dp[i][0] = 0  (empty text2)
```

---

## Algorithm Steps

1. Create 2D DP table of size (m+1) × (n+1)
2. Initialize first row and column to 0
3. For each i from 1 to m:
   - For each j from 1 to n:
     - If text1[i-1] == text2[j-1]:
       - dp[i][j] = 1 + dp[i-1][j-1]
     - Else:
       - dp[i][j] = max(dp[i-1][j], dp[i][j-1])
4. Return dp[m][n]

---

## Java Solution

**Approach 1: Bottom-Up DP (2D Table)**
```java
class Solution {
    public int longestCommonSubsequence(String text1, String text2) {
        int m = text1.length();
        int n = text2.length();

        // dp[i][j] = LCS length of text1[0..i-1] and text2[0..j-1]
        int[][] dp = new int[m + 1][n + 1];

        // Base cases: first row and column are already 0

        // Fill DP table
        for (int i = 1; i <= m; i++) {
            for (int j = 1; j <= n; j++) {
                if (text1.charAt(i - 1) == text2.charAt(j - 1)) {
                    // Characters match: extend LCS
                    dp[i][j] = 1 + dp[i - 1][j - 1];
                } else {
                    // Characters don't match: take max
                    dp[i][j] = Math.max(dp[i - 1][j], dp[i][j - 1]);
                }
            }
        }

        return dp[m][n];
    }
}
```

**Approach 2: Space Optimized (1D Array)**
```java
class Solution {
    public int longestCommonSubsequence(String text1, String text2) {
        int m = text1.length();
        int n = text2.length();

        // Use rolling array - only need previous row
        int[] prev = new int[n + 1];
        int[] curr = new int[n + 1];

        for (int i = 1; i <= m; i++) {
            for (int j = 1; j <= n; j++) {
                if (text1.charAt(i - 1) == text2.charAt(j - 1)) {
                    curr[j] = 1 + prev[j - 1];
                } else {
                    curr[j] = Math.max(prev[j], curr[j - 1]);
                }
            }
            // Swap arrays
            int[] temp = prev;
            prev = curr;
            curr = temp;
        }

        return prev[n];
    }
}
```

**Approach 3: Top-Down (Recursion + Memoization)**
```java
class Solution {
    private int[][] memo;
    private String text1;
    private String text2;

    public int longestCommonSubsequence(String text1, String text2) {
        this.text1 = text1;
        this.text2 = text2;
        this.memo = new int[text1.length()][text2.length()];

        for (int[] row : memo) {
            Arrays.fill(row, -1);
        }

        return helper(0, 0);
    }

    private int helper(int i, int j) {
        // Base case: reached end of either string
        if (i == text1.length() || j == text2.length()) {
            return 0;
        }

        if (memo[i][j] != -1) {
            return memo[i][j];
        }

        int result;
        if (text1.charAt(i) == text2.charAt(j)) {
            // Match: include and move both pointers
            result = 1 + helper(i + 1, j + 1);
        } else {
            // No match: try skipping from either string
            result = Math.max(helper(i + 1, j), helper(i, j + 1));
        }

        memo[i][j] = result;
        return result;
    }
}
```

**Approach 4: Reconstructing the LCS**
```java
class Solution {
    public String getLCS(String text1, String text2) {
        int m = text1.length();
        int n = text2.length();
        int[][] dp = new int[m + 1][n + 1];

        // Fill DP table (same as approach 1)
        for (int i = 1; i <= m; i++) {
            for (int j = 1; j <= n; j++) {
                if (text1.charAt(i - 1) == text2.charAt(j - 1)) {
                    dp[i][j] = 1 + dp[i - 1][j - 1];
                } else {
                    dp[i][j] = Math.max(dp[i - 1][j], dp[i][j - 1]);
                }
            }
        }

        // Backtrack to reconstruct LCS
        StringBuilder lcs = new StringBuilder();
        int i = m, j = n;

        while (i > 0 && j > 0) {
            if (text1.charAt(i - 1) == text2.charAt(j - 1)) {
                lcs.append(text1.charAt(i - 1));
                i--;
                j--;
            } else if (dp[i - 1][j] > dp[i][j - 1]) {
                i--;
            } else {
                j--;
            }
        }

        return lcs.reverse().toString();
    }
}
```

---

## Complexity Analysis

**2D DP:**
- **Time Complexity:** O(m × n)
  - Fill m×n table
- **Space Complexity:** O(m × n)
  - 2D DP table

**Space Optimized:**
- **Time Complexity:** O(m × n)
- **Space Complexity:** O(n)
  - Two 1D arrays

**Top-Down:**
- **Time Complexity:** O(m × n)
  - Each state computed once
- **Space Complexity:** O(m × n)
  - Memo table + recursion stack

---

## Additional Notes

- **Edge Cases:**
  - Empty strings
  - No common characters
  - One string is subsequence of other
  - Identical strings

- **Common Mistakes:**
  - Index confusion (dp[i][j] vs text[i-1])
  - Not initializing base cases
  - Confusing subsequence with substring

- **DP Table Example:**
  ```
  text1 = "abcde"
  text2 = "ace"

      ""  a  c  e
  ""   0  0  0  0
  a    0  1  1  1
  b    0  1  1  1
  c    0  1  2  2
  d    0  1  2  2
  e    0  1  2  3

  LCS = "ace" with length 3
  ```

- **Step-by-step for "abcde" and "ace":**
  ```
  Compare 'a' and 'a': match → 1 + dp[0][0] = 1
  Compare 'b' and 'c': no match → max(dp[1][1], dp[0][2]) = 1
  Compare 'c' and 'c': match → 1 + dp[1][1] = 2
  Compare 'd' and 'e': no match → max(dp[3][2], dp[2][3]) = 2
  Compare 'e' and 'e': match → 1 + dp[3][2] = 3
  ```

- **Why This Recurrence Works:**
  ```
  Case 1: Characters match
    - Include this character in LCS
    - Add 1 to LCS of remaining strings

  Case 2: Characters don't match
    - Try skipping current char from text1
    - Try skipping current char from text2
    - Take maximum of both options
  ```

- **Subsequence vs Substring:**
  ```
  Subsequence: Can skip characters (maintains order)
  "ace" is subsequence of "abcde" ✓

  Substring: Must be contiguous
  "ace" is NOT substring of "abcde" ✗
  ```

- **Similar Problems:**
  - Longest Common Substring (variant: must be contiguous)
  - Edit Distance (Levenshtein distance)
  - Shortest Common Supersequence
  - Longest Palindromic Subsequence
  - Uncrossed Lines

- **Applications:**
  - Diff tools (comparing files)
  - DNA sequence alignment
  - Spell checkers
  - Version control systems
  - Plagiarism detection

- **Follow-up Questions:**
  - Print the actual LCS? (backtrack through DP table)
  - Longest common substring? (reset to 0 on mismatch)
  - Count all LCS of given length? (different DP state)

- **Interview Tips:**
  - Draw the DP table for small example
  - Explain both match and mismatch cases clearly
  - Mention space optimization
  - Can show how to reconstruct actual sequence
  - Emphasize this is classic 2D DP

- **Optimization Notes:**
  ```
  - If m >> n, process smaller string on inner loop
  - Can optimize to O(min(m,n)) space
  - For very long strings, use Hirschberg's algorithm (O(min(m,n)) space)
  ```

- **Related Algorithms:**
  ```
  - LCS is basis for diff algorithm
  - Used in bioinformatics (sequence alignment)
  - Smith-Waterman (local alignment)
  - Needleman-Wunsch (global alignment)
  ```
