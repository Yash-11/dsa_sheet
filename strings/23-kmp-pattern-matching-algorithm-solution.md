# KMP Pattern Matching Algorithm

## Problem Description

Given a text string `text` and a pattern string `pattern`, find all starting indices in `text` where `pattern` occurs, using the Knuth-Morris-Pratt (KMP) algorithm, which achieves O(n + m) worst-case time by avoiding re-examination of already-matched characters after a mismatch.

**Constraints:**
- 1 <= pattern.length <= text.length <= 10^5
- `text` and `pattern` consist of lowercase English letters

---

## Examples

### Example 1:
```
Input: text = "ababcababcabc", pattern = "abcabc"
Output: [7]
Explanation: "abcabc" occurs starting at index 7 in text.
```

### Example 2:
```
Input: text = "aaaaa", pattern = "aa"
Output: [0, 1, 2, 3]
Explanation: Overlapping occurrences of "aa" are found at every valid start index.
```

---

## Approach/Intuition

- Naive string matching re-checks characters unnecessarily after a mismatch, causing O(nm) worst case.
- KMP precomputes a **prefix function** (a.k.a. "failure function" or "LPS array" — Longest Proper Prefix which is also a Suffix) for the pattern: `lps[i]` is the length of the longest proper prefix of `pattern[0..i]` that is also a suffix of `pattern[0..i]`.
- When a mismatch occurs while matching, instead of restarting from scratch, use the `lps` array to know how much of the pattern already matches and can be reused, skipping redundant comparisons.

**Key Insight:** The `lps` array captures the pattern's internal self-similarity. On a mismatch at pattern index `j`, we don't need to recheck the already-matched prefix — `lps[j-1]` tells us exactly how many characters of the pattern are still guaranteed to match, so we resume comparing from there instead of index 0.

---

## Algorithm Steps

**Build LPS array:**
1. `lps[0] = 0`. Use `len = 0` (length of previous longest prefix-suffix) and `i = 1`.
2. While `i < m`:
   - If `pattern[i] == pattern[len]`, set `len++`, `lps[i] = len`, `i++`.
   - Else if `len != 0`, set `len = lps[len - 1]` (fall back without advancing `i`).
   - Else, set `lps[i] = 0`, `i++`.

**Search using LPS:**
1. Use two pointers `i` (text) and `j` (pattern), both starting at 0.
2. While `i < n`:
   - If `text[i] == pattern[j]`, increment both `i` and `j`.
   - If `j == m`, record match at `i - j`, then set `j = lps[j - 1]`.
   - Else if `i < n` and `text[i] != pattern[j]`:
     - If `j != 0`, set `j = lps[j - 1]`.
     - Else, increment `i`.

---

## Java Solution

```java
class Solution {
    public List<Integer> kmpSearch(String text, String pattern) {
        List<Integer> result = new ArrayList<>();
        int n = text.length(), m = pattern.length();

        if (m == 0 || m > n) {
            return result;
        }

        int[] lps = buildLPS(pattern);

        int i = 0, j = 0; // i for text, j for pattern

        while (i < n) {
            if (text.charAt(i) == pattern.charAt(j)) {
                i++;
                j++;

                if (j == m) {
                    // Full match found at index i - j
                    result.add(i - j);
                    j = lps[j - 1];
                }
            } else if (j != 0) {
                // Fall back using the LPS array instead of restarting from index 0
                j = lps[j - 1];
            } else {
                i++;
            }
        }

        return result;
    }

    // Builds the Longest Proper Prefix-Suffix (LPS) array for the pattern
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

**Time Complexity:** O(n + m)
- Building the LPS array takes O(m). The search phase takes O(n) — each character in `text` is compared a bounded number of times because `j` never increases without `i` also increasing, and fallback via `lps` only decreases `j`, never re-scanning `text`.

**Space Complexity:** O(m)
- The `lps` array has size equal to the pattern length.

---

## Additional Notes

- **Edge Cases:**
  - Pattern longer than text (no matches, return empty list).
  - Pattern with no internal repetition (e.g., `"abcdef"` — `lps` is all zeros).
  - Highly repetitive pattern (e.g., `"aaaa"`), which stresses the fallback logic the most.
  - Overlapping matches in text (e.g., pattern `"aa"` in `"aaaa"`).
- **Common Mistakes:**
  - Incorrectly building the LPS array — the most common source of bugs in KMP implementations. Off-by-one errors in `len` vs `i` handling are typical.
  - Forgetting to reset `j = lps[j-1]` after a full match, which would miss overlapping matches.
  - Confusing pattern index `j` with text index `i` when falling back after a mismatch.
- **Alternative Approaches:**
  - **Rabin-Karp:** Average-case O(n + m) using rolling hashes, but worst-case O(nm) with hash collisions — KMP guarantees worst-case O(n + m).
  - **Z-Algorithm:** Also O(n + m) worst-case, using a concatenated string `pattern + '#' + text` and a Z-array.
