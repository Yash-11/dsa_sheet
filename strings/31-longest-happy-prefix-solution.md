# Longest Happy Prefix (KMP)

## Problem Description

A string is called a **happy prefix** if it is a non-empty prefix of the string that is also a suffix of the same string, but is not equal to the entire string itself. Given a string `s`, return the longest happy prefix of `s`. If no such prefix exists, return an empty string `""`.

**Constraints:**
- 1 <= s.length <= 10^5
- `s` consists of lowercase English letters only

---

## Examples

### Example 1:
```
Input: s = "level"
Output: "l"
Explanation: "l" is the longest string that is both a proper prefix and a proper suffix of "level".
("le" is not a suffix, "lev" is not a suffix, etc. Only "l" works among prefixes that are also suffixes.)
```

### Example 2:
```
Input: s = "ababab"
Output: "abab"
Explanation: "ab", "abab" are both proper prefixes and suffixes. "abab" is the longest.
```

### Example 3:
```
Input: s = "leetcodeleet"
Output: "leet"
Explanation: "leet" is the longest string that is both a proper prefix and a proper suffix.
```

---

## Approach/Intuition

- This is *exactly* what the **KMP failure function (LPS array)** computes: `lps[i]` = length of the longest proper prefix of `s[0..i]` that is also a suffix of `s[0..i]`.
- The answer to this problem is simply `lps[n-1]` (the last value of the LPS array built over the entire string `s`), which by definition is the longest proper prefix that is also a suffix — exactly the "happy prefix" definition.
- Extract the first `lps[n-1]` characters of `s` as the answer (or `""` if `lps[n-1] == 0`).

**Key Insight:** "Happy prefix" is just another name for the value computed by the KMP prefix function on the whole string — no separate algorithm is needed once you recognize this connection.

---

## Algorithm Steps

1. Compute the LPS array of `s` using the standard KMP construction.
2. Let `len = lps[s.length() - 1]`.
3. If `len == 0`, return `""`.
4. Otherwise, return `s.substring(0, len)`.

---

## Java Solution

```java
class Solution {
    public String longestPrefix(String s) {
        int n = s.length();
        int[] lps = buildLPS(s);

        int len = lps[n - 1];

        return len == 0 ? "" : s.substring(0, len);
    }

    // Builds the Longest Proper Prefix-Suffix (LPS) array — the KMP failure function
    private int[] buildLPS(String s) {
        int n = s.length();
        int[] lps = new int[n];
        int len = 0;
        int i = 1;

        while (i < n) {
            if (s.charAt(i) == s.charAt(len)) {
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
- Building the LPS array takes a single linear pass over the string.

**Space Complexity:** O(n)
- The `lps` array has size equal to the string length.

---

## Additional Notes

- **Edge Cases:**
  - Single character string (no proper prefix/suffix pair exists other than empty; return `""`).
  - String with no repeating structure (e.g., `"abcdef"`; `lps` is all zeros, return `""`).
  - String where the entire string minus one character repeats (e.g., `"aaaa"` → answer `"aaa"`).
- **Common Mistakes:**
  - Misunderstanding "proper" — the prefix/suffix must not equal the entire string, which is automatically satisfied by the LPS definition (it only considers proper prefixes by construction), but it's a common point of confusion.
  - Off-by-one errors when extracting `s.substring(0, len)`.
  - Rebuilding the LPS array incorrectly (a very common source of bugs in KMP-based solutions) — always double check the fallback logic `len = lps[len - 1]`.
- **Alternative Approaches:**
  - **Z-Algorithm:** Compute the Z-array of `s`, then find the largest `i` such that `Z[i] == n - i` (meaning the suffix starting at `i` matches a prefix of the same length) — equivalent result via a different algorithm.
  - **Rolling hash:** Compare forward and backward hashes of increasingly long prefixes/suffixes to check equality in O(n) average time.
