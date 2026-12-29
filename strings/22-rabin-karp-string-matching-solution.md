# Rabin-Karp String Matching

## Problem Description

Given a text string `text` and a pattern string `pattern`, find all starting indices in `text` where `pattern` occurs, using the Rabin-Karp algorithm, which relies on rolling hash comparisons to avoid re-comparing every character at every position.

**Constraints:**
- 1 <= pattern.length <= text.length <= 10^5
- `text` and `pattern` consist of lowercase English letters

---

## Examples

### Example 1:
```
Input: text = "abcabcabc", pattern = "abc"
Output: [0, 3, 6]
Explanation: "abc" occurs at indices 0, 3, and 6.
```

### Example 2:
```
Input: text = "aaaa", pattern = "aa"
Output: [0, 1, 2]
Explanation: Overlapping occurrences of "aa" are all reported.
```

---

## Approach/Intuition

- Compute a hash of the pattern and a hash of each length-`m` window (`m = pattern.length()`) in `text`.
- Instead of recomputing the window hash from scratch each time (which would be O(m) per window, giving O(nm) total), use a **rolling hash**: the hash of the next window can be derived from the current window's hash in O(1) by removing the contribution of the outgoing character and adding the incoming character.
- When a window's hash matches the pattern's hash, do a direct character-by-character comparison to confirm the match (guards against hash collisions — this is the key correctness step in Rabin-Karp).

**Key Insight:** The "rolling" property of polynomial hashing — `hash(window shifted by 1)` can be computed from `hash(window)` in O(1) using modular arithmetic — is what makes Rabin-Karp average-case O(n + m) instead of O(nm), while still allowing exact verification to handle hash collisions.

---

## Algorithm Steps

1. Let `n = text.length()`, `m = pattern.length()`. If `m > n`, return an empty list.
2. Choose a base (e.g., 26 or 256) and a large prime modulus to reduce collisions.
3. Compute `patternHash` = hash of `pattern`, and `windowHash` = hash of `text[0..m-1]`.
4. Precompute `highestPower = base^(m-1) mod modulus` (needed to remove the leading digit during rolling).
5. For each starting index `i` from 0 to `n - m`:
   - If `windowHash == patternHash`, verify with a direct character comparison of `text[i..i+m-1]` vs `pattern`; if equal, record `i` as a match.
   - If `i < n - m`, roll the hash forward: remove `text[i]`'s contribution, shift, and add `text[i+m]`'s contribution.
6. Return all recorded match indices.

---

## Java Solution

```java
class Solution {
    private static final int BASE = 26;
    private static final long MOD = 1_000_000_007L;

    public List<Integer> rabinKarp(String text, String pattern) {
        List<Integer> result = new ArrayList<>();
        int n = text.length(), m = pattern.length();

        if (m > n) {
            return result;
        }

        long patternHash = 0, windowHash = 0, highestPower = 1;

        // Compute hash of pattern and the first window of text, plus base^(m-1)
        for (int i = 0; i < m; i++) {
            patternHash = (patternHash * BASE + (pattern.charAt(i) - 'a')) % MOD;
            windowHash = (windowHash * BASE + (text.charAt(i) - 'a')) % MOD;
            if (i < m - 1) {
                highestPower = (highestPower * BASE) % MOD;
            }
        }

        for (int i = 0; i <= n - m; i++) {
            // If hashes match, verify with direct comparison (handles collisions)
            if (windowHash == patternHash && text.substring(i, i + m).equals(pattern)) {
                result.add(i);
            }

            // Roll the hash forward to the next window
            if (i < n - m) {
                windowHash = (windowHash - (text.charAt(i) - 'a') * highestPower % MOD + MOD) % MOD;
                windowHash = (windowHash * BASE + (text.charAt(i + m) - 'a')) % MOD;
            }
        }

        return result;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n + m) average case
- Hash computation and rolling are O(1) per step, giving O(n) for scanning `text`, plus O(m) for the initial pattern/window hash. Worst case degrades to O(nm) if there are many hash collisions requiring full string comparisons (rare with a good modulus/base).

**Space Complexity:** O(1)
- Excluding the output list, only a few scalar variables are used (hash values, powers).

---

## Additional Notes

- **Edge Cases:**
  - Pattern longer than text (no matches possible, return empty list).
  - Overlapping matches (e.g., pattern `"aa"` in text `"aaaa"`).
  - Pattern equal to the entire text (single match at index 0).
- **Common Mistakes:**
  - Forgetting to verify with a direct string comparison after a hash match — hash collisions can otherwise produce false positives.
  - Incorrect modular arithmetic when subtracting during the rolling step, leading to negative intermediate values (fixed by adding `MOD` before taking `% MOD` again).
  - Using a small modulus that causes frequent collisions, degrading performance.
- **Alternative Approaches:**
  - **KMP algorithm:** O(n + m) worst-case guaranteed (no collision risk), using a prefix-function table instead of hashing.
  - **Z-Algorithm:** Also achieves O(n + m) worst-case by concatenating `pattern + '#' + text` and scanning the Z-array for full matches.
