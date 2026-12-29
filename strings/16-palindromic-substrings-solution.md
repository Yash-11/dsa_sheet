# Palindromic Substrings (Count All)

## Problem Description

Given a string `s`, return the number of palindromic substrings in it. A substring is a contiguous sequence of characters within the string. A string is a palindrome when it reads the same backward as forward.

**Constraints:**
- 1 <= s.length <= 1000
- `s` consists of lowercase English letters

---

## Examples

### Example 1:
```
Input: s = "abc"
Output: 3
Explanation: Three palindromic strings: "a", "b", "c".
```

### Example 2:
```
Input: s = "aaa"
Output: 6
Explanation: Six palindromic strings: "a", "a", "a", "aa", "aa", "aaa".
```

---

## Approach/Intuition

**Optimal Approach (Expand Around Center):**
- Just like in "Longest Palindromic Substring," every palindrome has a center — either a single character (odd length) or a gap between two characters (even length).
- For each of the `2n - 1` possible centers, expand outward while characters match, **counting** every valid expansion as one palindromic substring (instead of just tracking the longest one).

**Key Insight:** Counting palindromes and finding the longest palindrome use the exact same "expand around center" mechanism — the only difference is what you do at each successful expansion (increment a counter vs. update a max-length tracker).

---

## Algorithm Steps

1. Initialize `count = 0`.
2. For each index `i` from 0 to n-1:
   - Expand around center `(i, i)` for odd-length palindromes, incrementing `count` for each valid expansion.
   - Expand around center `(i, i+1)` for even-length palindromes, incrementing `count` for each valid expansion.
3. Return `count`.

---

## Java Solution

```java
class Solution {
    public int countSubstrings(String s) {
        int count = 0;

        for (int i = 0; i < s.length(); i++) {
            count += expandAroundCenter(s, i, i);       // Odd length palindromes
            count += expandAroundCenter(s, i, i + 1);   // Even length palindromes
        }

        return count;
    }

    // Expands outward from center(s), counting each valid palindrome found
    private int expandAroundCenter(String s, int left, int right) {
        int count = 0;

        while (left >= 0 && right < s.length() && s.charAt(left) == s.charAt(right)) {
            count++;
            left--;
            right++;
        }

        return count;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n²)
- There are `2n - 1` centers, and each expansion takes up to O(n) in the worst case (e.g., a string of all identical characters).

**Space Complexity:** O(1)
- Only a constant number of variables are used, no extra data structures.

---

## Additional Notes

- **Edge Cases:**
  - Single character string (answer is 1).
  - All identical characters, e.g. `"aaaa"` (answer is 10, since every substring is a palindrome).
  - No repeated characters (answer equals `n`, one per single character).
- **Common Mistakes:**
  - Forgetting to check both odd and even center cases.
  - Off-by-one errors in the boundary conditions of the while loop.
- **Alternative Approaches:**
  - **Dynamic Programming:** `dp[i][j]` = true if `s[i..j]` is a palindrome, built from smaller substrings; O(n²) time and O(n²) space (more space than expand-around-center).
  - **Manacher's Algorithm:** Can compute palindrome counts in O(n) time using precomputed palindrome radii, though extracting the total count requires an additional summation step.
