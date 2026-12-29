# Longest Palindromic Substring

## Problem Description

Given a string `s`, return the longest palindromic substring in `s`.

**Constraints:**
- 1 <= s.length <= 1000
- `s` consists of digits and English letters

---

## Examples

### Example 1:
```
Input: s = "babad"
Output: "bab"
Explanation: "aba" is also a valid answer since both have length 3.
```

### Example 2:
```
Input: s = "cbbd"
Output: "bb"
Explanation: "bb" is the longest palindromic substring.
```

---

## Approach/Intuition

**Brute Force:** Check every substring for being a palindrome — O(n³) time.

**Optimal Approach (Expand Around Center):**
- A palindrome mirrors around its center, which can be a single character (odd-length palindrome) or between two characters (even-length palindrome).
- For every possible center (there are `2n - 1` of them), expand outward while the characters on both sides match.
- Track the longest palindrome found across all centers.

**Key Insight:** There are only `2n - 1` possible centers in a string of length n, and expanding from each center takes at most O(n), giving O(n²) total — much better than checking all O(n²) substrings individually for palindrome-ness (which would be O(n³)).

---

## Algorithm Steps

1. Initialize `start = 0`, `maxLength = 1` (a single character is always a palindrome).
2. For each index `i` from 0 to n-1:
   - Expand around center `i` (odd length) → get length `len1`.
   - Expand around center `(i, i+1)` (even length) → get length `len2`.
   - Take `len = max(len1, len2)`.
   - If `len > maxLength`, update `maxLength` and recompute `start = i - (len - 1) / 2`.
3. Return `s.substring(start, start + maxLength)`.

---

## Java Solution

```java
class Solution {
    public String longestPalindrome(String s) {
        if (s == null || s.length() < 1) {
            return "";
        }

        int start = 0, maxLength = 1;

        for (int i = 0; i < s.length(); i++) {
            int len1 = expandAroundCenter(s, i, i);       // Odd length palindrome
            int len2 = expandAroundCenter(s, i, i + 1);   // Even length palindrome
            int len = Math.max(len1, len2);

            if (len > maxLength) {
                maxLength = len;
                start = i - (len - 1) / 2;
            }
        }

        return s.substring(start, start + maxLength);
    }

    // Expands outward from the given center(s) and returns the palindrome length
    private int expandAroundCenter(String s, int left, int right) {
        while (left >= 0 && right < s.length() && s.charAt(left) == s.charAt(right)) {
            left--;
            right++;
        }
        // Length = right - left - 1 after the loop overshoots by one on each side
        return right - left - 1;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n²)
- There are `2n - 1` centers, and each expansion can take up to O(n) in the worst case (e.g., all identical characters).

**Space Complexity:** O(1)
- Only a constant number of variables are used (excluding the output substring).

---

## Additional Notes

- **Edge Cases:**
  - Single character string (answer is the string itself).
  - Entire string is a palindrome.
  - No repeated characters at all (answer is any single character).
- **Common Mistakes:**
  - Forgetting to check both odd-length and even-length centers.
  - Incorrect center-to-start index math (`start = i - (len - 1) / 2`).
- **Alternative Approaches:**
  - **Dynamic Programming:** `dp[i][j]` = true if `s[i..j]` is a palindrome; O(n²) time and O(n²) space.
  - **Manacher's Algorithm:** Finds the longest palindromic substring in O(n) time using clever reuse of previously computed palindrome radii — the optimal solution for very large inputs.
