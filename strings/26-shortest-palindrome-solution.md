# Shortest Palindrome (KMP Based)

## Problem Description

Given a string `s`, you can convert it to a palindrome by adding characters in front of it. Find and return the shortest palindrome you can find by performing this transformation.

**Constraints:**
- 0 <= s.length <= 5 * 10^4
- `s` consists of lowercase English letters only

---

## Examples

### Example 1:
```
Input: s = "aacecaaa"
Output: "aaacecaaa"
Explanation: Adding one "a" in front makes the whole string a palindrome: "aaacecaaa".
```

### Example 2:
```
Input: s = "abcd"
Output: "dcbabcd"
Explanation: The longest palindromic prefix of "abcd" is just "a", so we prepend the reverse of the remaining suffix "bcd" -> "dcb", giving "dcb" + "abcd" = "dcbabcd".
```

---

## Approach/Intuition

- We only need to find the **longest palindromic prefix** of `s`. Everything after that prefix (call it the "remainder") must be mirrored and prepended to make the whole string a palindrome.
- Naively checking every prefix for being a palindrome is O(n²). Instead, use the **KMP failure function (LPS array)** trick:
  - Build the string `combined = s + '#' + reverse(s)`.
  - Compute the LPS (longest proper prefix-suffix) array of `combined`.
  - `lps[last index]` gives the length of the longest prefix of `s` that is also a suffix of `reverse(s)` — which is exactly the longest palindromic prefix of `s`.
- Once we know this length `L`, the characters `s[L..n-1]` need to be reversed and prepended to `s`.

**Key Insight:** A prefix of `s` is a palindrome if and only if it equals a suffix of `reverse(s)` of the same length. The KMP LPS array applied to `s + '#' + reverse(s)` finds the longest such match in O(n), avoiding brute-force palindrome checks.

---

## Algorithm Steps

1. If `s` is empty or already a palindrome, return `s` as-is (optional early exit; the general algorithm handles this too).
2. Compute `rev = reverse(s)`.
3. Build `combined = s + '#' + rev`.
4. Compute the LPS array of `combined` using the standard KMP construction.
5. Let `palindromeLength = lps[combined.length() - 1]` — the length of the longest palindromic prefix of `s`.
6. Let `remainder = s.substring(palindromeLength)` (the non-palindromic suffix).
7. Return `reverse(remainder) + s`.

---

## Java Solution

```java
class Solution {
    public String shortestPalindrome(String s) {
        if (s == null || s.length() <= 1) {
            return s;
        }

        String rev = new StringBuilder(s).reverse().toString();
        String combined = s + "#" + rev;

        int[] lps = buildLPS(combined);

        // Length of the longest palindromic prefix of s
        int palindromeLength = lps[combined.length() - 1];

        String remainder = s.substring(palindromeLength);
        String toPrepend = new StringBuilder(remainder).reverse().toString();

        return toPrepend + s;
    }

    // Builds the Longest Proper Prefix-Suffix (LPS) array
    private int[] buildLPS(String pattern) {
        int m = pattern.length();
        int[] lps = new int[m];
        int len = 0;
        int i = 1;

        while (i < m) {
            if (pattern.charAt(i) == pattern.charAt(len)) {
                len++;
                lps[i] = len;
                i++;
            } else if (len != 0) {
                len = lps[len - 1];
            } else {
                lps[i] = 0;
                i++;
            }
        }

        return lps;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Reversing `s`, building `combined`, and computing its LPS array are all O(n) (the combined string has length `2n + 1`).

**Space Complexity:** O(n)
- The `combined` string and `lps` array each take O(n) space.

---

## Additional Notes

- **Edge Cases:**
  - Empty string (return `""`).
  - Single character string (already a palindrome, return as-is).
  - String that is already a palindrome (the whole string is its own longest palindromic prefix, so nothing is prepended).
  - String with no palindromic prefix longer than 1 character (e.g., `"abcd"`).
- **Common Mistakes:**
  - Using the separator character incorrectly or omitting it — without a separator between `s` and `reverse(s)`, the LPS computation can produce incorrect overlap lengths that "bleed" across the two halves.
  - Confusing which part to reverse and prepend — it's the remainder **after** the palindromic prefix, reversed, not the whole string.
- **Alternative Approaches:**
  - **Brute force:** For each possible prefix length from `n` down to `0`, check if that prefix is a palindrome; the first one found is the longest. O(n²) time.
  - **Manacher's Algorithm:** Can also find the longest palindromic prefix in O(n) by finding the longest palindrome centered such that it starts at index 0.
  - **Rolling hash (Rabin-Karp style):** Compare forward and backward hashes of `s` to binary-search or scan for the longest palindromic prefix in O(n) average time.
