# Z-Algorithm for Pattern Matching

## Problem Description

Given a text string `text` and a pattern string `pattern`, find all starting indices in `text` where `pattern` occurs, using the Z-Algorithm, which computes for every position of a string the length of the longest substring starting there that matches a prefix of the string.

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

- Build a combined string `combined = pattern + '#' + text`, using a separator `'#'` that appears in neither string, to keep the pattern and text search regions distinct.
- Compute the **Z-array** for `combined`, where `Z[i]` = length of the longest substring starting at index `i` that matches a prefix of `combined`.
- Any position `i` in the `text` portion where `Z[i] == pattern.length()` marks a match, because it means the substring starting there matches the entire pattern (the prefix of `combined`).

**Key Insight:** The Z-array is built incrementally using a "Z-box" (a window `[L, R]` known to match a prefix of the string) to avoid recomputing characters that are already known to match — giving O(n) construction. Reading off matches is then a simple O(1)-per-position check against the pattern length.

---

## Algorithm Steps

**Build Z-array:**
1. `Z[0]` is conventionally undefined/unused (or set to 0); initialize `L = 0`, `R = 0`.
2. For `i` from 1 to `len(combined) - 1`:
   - If `i > R`: reset `L = R = i`, then extend `R` while `combined[R - L] == combined[R]`, set `Z[i] = R - L`, and `R--`.
   - Else (`i <= R`): let `k = i - L`.
     - If `Z[k] < R - i + 1`, set `Z[i] = Z[k]`.
     - Else, set `L = i`, extend `R` while `combined[R - L] == combined[R]`, set `Z[i] = R - L`, and `R--`.

**Find matches:**
1. Let `m = pattern.length()`.
2. For each index `i` in the `text` portion of `combined` (i.e., `i > m`, since index `m` is the separator), if `Z[i] == m`, record the match position as `i - m - 1` (offset back into `text`).

---

## Java Solution

```java
class Solution {
    public List<Integer> zAlgorithmSearch(String text, String pattern) {
        List<Integer> result = new ArrayList<>();
        int m = pattern.length(), n = text.length();

        if (m > n) {
            return result;
        }

        String combined = pattern + "#" + text;
        int[] z = buildZArray(combined);

        for (int i = m + 1; i < combined.length(); i++) {
            if (z[i] == m) {
                // Convert index in 'combined' back to index in original 'text'
                result.add(i - m - 1);
            }
        }

        return result;
    }

    // Builds the Z-array for the given string
    private int[] buildZArray(String s) {
        int n = s.length();
        int[] z = new int[n];
        int L = 0, R = 0;

        for (int i = 1; i < n; i++) {
            if (i > R) {
                // Outside current Z-box: compute from scratch
                L = R = i;
                while (R < n && s.charAt(R - L) == s.charAt(R)) {
                    R++;
                }
                z[i] = R - L;
                R--;
            } else {
                int k = i - L;
                if (z[k] < R - i + 1) {
                    // Fully reuse previously computed value
                    z[i] = z[k];
                } else {
                    // Partial reuse: extend beyond the current Z-box
                    L = i;
                    while (R < n && s.charAt(R - L) == s.charAt(R)) {
                        R++;
                    }
                    z[i] = R - L;
                    R--;
                }
            }
        }

        return z;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n + m)
- Building the Z-array for the combined string of length `n + m + 1` takes O(n + m) — each character is visited a bounded number of times due to the Z-box reuse logic. Scanning the Z-array for matches is an additional O(n + m).

**Space Complexity:** O(n + m)
- The `combined` string and its `Z` array both have size `n + m + 1`.

---

## Additional Notes

- **Edge Cases:**
  - Pattern longer than text (no matches, return empty list).
  - Separator character must not appear in either `text` or `pattern` — for lowercase-English-letter-only inputs, `'#'` is a safe choice.
  - Overlapping matches (e.g., pattern `"aa"` in text `"aaaa"`).
- **Common Mistakes:**
  - Forgetting to offset the index correctly when converting a match position in `combined` back to the original `text` index (must subtract `m + 1` for the pattern length plus separator).
  - Choosing a separator that could actually appear in the input strings, causing incorrect Z-values.
  - Mixing up the Z-box reuse condition (`z[k] < R - i + 1` vs `<=`) — off-by-one here is a classic source of bugs.
- **Alternative Approaches:**
  - **KMP algorithm:** O(n + m) worst-case using a prefix-function (LPS array) instead of a Z-array — conceptually different but asymptotically equivalent.
  - **Rabin-Karp:** Average-case O(n + m) using rolling hashes, with worst-case O(nm) risk from hash collisions.
