# Minimum Window Subsequence

## Problem Description

Given strings `s1` and `s2`, return the minimum contiguous substring `part` of `s1`, so that `s2` is a **subsequence** of `part`. If there is no such window in `s1` that covers all characters in `s2`, return the empty string `""`. If there are multiple such minimum-length windows, return the one with the **left-most starting index**.

A string `A` is a subsequence of a string `B` if `A` can be obtained from `B` by deletion of some (possibly zero) characters of `B` **without disturbing the relative positions of the remaining characters**. (For example, `"ace"` is a subsequence of `"abcde"` while `"aec"` is not.)

**Constraints:**
- 1 <= s1.length <= 2 * 10^4
- 1 <= s2.length <= 100
- `s1` and `s2` consist of lowercase English letters

---

## Examples

### Example 1:
```
Input: s1 = "abcdebdde", s2 = "bde"
Output: "bcde"
Explanation: "bcde" is the answer because it occurs before "bdde" which has the same length.
"deb" is not a smaller window because the elements of s2 in the window must occur in order.
```

### Example 2:
```
Input: s1 = "jmeqksfrsdcmsiwvaovztaqenprpvnbstl", s2 = "u"
Output: ""
Explanation: s2's only character 'u' never appears in s1, so no window can contain it as a subsequence.
```

### Example 3:
```
Input: s1 = "abcdebdde", s2 = "aed"
Output: "abcdebd"
Explanation: 'a' only occurs once in s1, at index 0, so every valid window must start at index 0.
The earliest 'e' after that is at index 4, and the earliest 'd' after that 'e' is at index 6.
So the shortest window containing "aed" as a subsequence is s1[0..6] = "abcdebd" (length 7).
```

---

## Approach/Intuition

**This problem looks similar to Minimum Window Substring (#24 in this folder) but is fundamentally different.** In #24, the window must contain the same *multiset* of characters as `t`, in **any order** (an anagram/permutation relationship — order doesn't matter, only counts). Here, the window must contain `s2` as a **subsequence** — the characters of `s2` must appear **in the same relative order** inside the window, though not necessarily consecutively. A frequency-counting approach (need/have maps) cannot express an order constraint, so the technique from #24 does not directly apply here.

**Key Insight — Two-Pass / Expand-then-Contract Technique:**

1. **Forward pass (find a window's right end):** Use two pointers, `i` scanning `s1` and `j` scanning `s2`. Advance `i` through `s1`; whenever `s1.charAt(i) == s2.charAt(j)`, advance `j` as well. When `j` reaches the end of `s2`, we've found the **earliest** index `i` such that `s1[start..i]` contains `s2` as a subsequence, for whatever `start` we began scanning from. This `i` is a *candidate window end*.

2. **Backward pass (shrink the window's left end):** Starting from this `i`, walk backward matching `s2` **in reverse**: decrement `j` from the end of `s2`, and decrement a pointer `k` from `i`, matching characters until `j` runs out. The point where the match completes going backward is the **tightest possible left boundary** for a window ending at `i` — because we greedily consumed the *rightmost* occurrence of each character of `s2` walking backward, any character of `s1` further left than this new `k` is not needed for this particular window ending at `i`.

3. **Record and continue:** The window `[k, i]` is now the shortest possible window that ends at `i`. Compare its length to the best found so far. Then, to search for potentially even shorter windows, resume the **forward** scan from `k + 1` (not `i + 1`) — this is crucial, because a shorter/better window might start matching again from just after where this one began.

**Why the two-pass approach is correct and efficient:** The forward pass finds *some* valid window quickly (greedily matching left-to-right, which finds the earliest valid end for a given start — greedy matching of a subsequence always succeeds in the fewest characters possible for its start). The backward pass then tightens the *left* boundary optimally for that particular end index (greedily matching right-to-left finds the latest possible start for a given end, again minimizing the window). Combining forward-greedy-end with backward-greedy-start for each window yields the true minimum for that end position, and scanning all possible end positions (each forward-restart point strictly increases, since `k >= start`) covers the whole string in overall linear passes.

**Distinguishing from #24 one more time:**
| | Minimum Window Substring (#24) | Minimum Window Subsequence (#27) |
|---|---|---|
| Relationship required | `t`'s characters present with correct multiplicity, **any order** | `s2`'s characters present **in order** (true subsequence) |
| Technique | need/have frequency maps + `formed` counter | Two-pointer forward match + backward greedy shrink |
| Window validity check | O(1) via counters | Requires actually matching characters in sequence |

---

## Algorithm Steps

1. Initialize `bestLen = Integer.MAX_VALUE`, `bestStart = -1`.
2. Set `i = 0` (pointer into `s1`).
3. While `i < s1.length()`:
   - **Forward match:** set `j = 0` (pointer into `s2`). While `i < s1.length()` and `j < s2.length()`: if `s1.charAt(i) == s2.charAt(j)`, increment `j`; always increment `i`.
   - If `j < s2.length()` after this loop, `s2` was never fully matched — break out, no more windows are possible.
   - Otherwise, a full match ended at index `i - 1`. Set `end = i - 1`.
   - **Backward match:** set `k = end`, `j = s2.length() - 1`. While `j >= 0`: if `s1.charAt(k) == s2.charAt(j)`, decrement `j`; always decrement `k`.
   - After the loop, the tightened window is `[k + 1, end]`.
   - If `end - (k + 1) + 1 < bestLen`, update `bestLen = end - k`, `bestStart = k + 1`.
   - **Resume forward scanning from `k + 2`** (i.e., set `i = k + 2`) to look for a possibly shorter window further along.
4. If `bestStart == -1`, return `""`. Otherwise return `s1.substring(bestStart, bestStart + bestLen)`.

---

## Java Solution

**Two-Pointer Forward Match + Backward Shrink (Optimal)**
```java
class Solution {
    public String minWindow(String s1, String s2) {
        int n = s1.length();
        int m = s2.length();

        int bestLen = Integer.MAX_VALUE;
        int bestStart = -1;

        int i = 0;
        while (i < n) {
            // ---- Forward pass: find the earliest end where s2 is fully matched ----
            int j = 0;
            while (i < n && j < m) {
                if (s1.charAt(i) == s2.charAt(j)) {
                    j++;
                }
                i++;
            }

            // s2 was not fully matched in the remainder of s1 -- no more windows possible
            if (j < m) {
                break;
            }

            // Full match found; window currently ends at index i - 1
            int end = i - 1;

            // ---- Backward pass: shrink the left boundary as tightly as possible ----
            int k = end;
            j = m - 1;
            while (j >= 0) {
                if (s1.charAt(k) == s2.charAt(j)) {
                    j--;
                }
                k--;
            }
            // k has been decremented one step past the true start; true start is k + 1
            int start = k + 1;

            // Record if this window is shorter than the best found so far
            if (end - start + 1 < bestLen) {
                bestLen = end - start + 1;
                bestStart = start;
            }

            // Resume the forward search just past the tightened start,
            // since a shorter window might begin matching again from there
            i = start + 1;
        }

        return bestStart == -1 ? "" : s1.substring(bestStart, bestStart + bestLen);
    }
}
```

**Brute Force: Check Every Substring for the Subsequence Property**
```java
class Solution {
    public String minWindow(String s1, String s2) {
        String best = "";

        for (int start = 0; start < s1.length(); start++) {
            for (int end = start; end < s1.length(); end++) {
                String candidate = s1.substring(start, end + 1);
                if (isSubsequence(s2, candidate)) {
                    if (best.isEmpty() || candidate.length() < best.length()) {
                        best = candidate;
                    }
                    break; // no need to extend further once s2 fits; shorter is better
                }
            }
        }

        return best;
    }

    private boolean isSubsequence(String s2, String candidate) {
        int j = 0;
        for (int i = 0; i < candidate.length() && j < s2.length(); i++) {
            if (candidate.charAt(i) == s2.charAt(j)) {
                j++;
            }
        }
        return j == s2.length();
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n · m)
- `n = s1.length()`, `m = s2.length()`. In the worst case (e.g., `s1` is `m` copies of the same repeated pattern), the forward and backward passes can each scan up to O(n) characters, and this can be repeated up to O(n) times as `i` resets to `start + 1` after each found window, giving a worst-case bound of O(n · m). In practice, since `i` (via `start + 1`) always makes meaningful forward progress and `m <= 100` is small per constraints, this performs well.
- The brute force is O(n² · m) — far worse, since it re-validates the subsequence property from scratch for many overlapping substrings.

**Space Complexity:** O(1)
- Only a constant number of index pointers (`i`, `j`, `k`, `end`, `start`, `bestLen`, `bestStart`) are used, no auxiliary data structures. (The final `substring` call allocates O(bestLen) for the answer, which is the required output.)

---

## Additional Notes

- **Edge Cases:**
  - `s2` never appears as a subsequence anywhere in `s1` (e.g., contains a character not in `s1` at all) — return `""`
  - `s2` appears exactly once, using all of `s1` — the whole string is the answer
  - `s1 == s2` — the answer is `s1` itself
  - Multiple minimum-length windows exist — must return the **left-most** one; the algorithm naturally does this because it processes windows left to right and only updates `best*` on a **strict** improvement (`<`, not `<=`)
  - `s2` longer than `s1` — no subsequence match is possible, forward pass never fully matches, return `""`

- **Common Mistakes:**
  - Confusing this with Minimum Window Substring (#24) and trying to apply a frequency-map/`formed`-counter approach — that technique ignores order and will produce wrong (too-short or invalid) windows here
  - Forgetting the **backward shrink** pass entirely and just using the forward-matched window as-is — this window is valid but not necessarily *minimal*, since the forward pass may have consumed unnecessary leading characters
  - Resuming the forward scan from `i + 1` instead of `start + 1` after finding a window — this misses potentially shorter windows and can also redundantly rescan, hurting correctness and efficiency
  - Off-by-one errors converting between the backward pointer `k` (which ends up one position before the true start) and the actual `start = k + 1`

- **Visualization:**
  ```
  s1 = "abcdebdde", s2 = "bde"

  Forward pass from i=0: match b(idx1), d(idx3), e(idx4) -> j reaches end at i=5 (end=4)
    Window so far: s1[0..4] = "abcde"

  Backward pass from k=4 (char 'e'), j=2('e'): match, k=3,j=1
    k=3 (char 'd'), j=1('d'): match, k=2,j=0
    k=2 (char 'c'), j=0('b'): no match, k=1
    k=1 (char 'b'), j=0('b'): match, k=0,j=-1 -> done
  start = k + 1 = 1
  Window [1,4] = "bcde", length 4 -> bestLen=4, bestStart=1

  Resume forward search at i = start + 1 = 2
  Forward pass from i=2: scan for 'b','d','e' in order starting at index 2.
    Next 'b' found at idx5, next 'd' found at idx6, next 'e' found at idx8.
    j completes (matched all of s2) at i=9, so end = 8.
  Window end=8. Backward pass from k=8('e'), j=2('e'): match, k=7,j=1
    k=7('d'), j=1('d'): match, k=6,j=0
    k=6('d'), j=0('b'): no match, k=5
    k=5('b'), j=0('b'): match, k=4,j=-1 done
  start = k + 1 = 5, window[5,8] = "bdde", length 4.
  4 is NOT strictly less than the current bestLen (4), so bestStart stays at 1 ("bcde").
  This matches the problem's own explanation: "bcde" wins because it occurs before "bdde",
  which has the same length.

  Resume forward search at i = start + 1 = 6: no further 'b' occurs after index 6,
  so s2 can no longer be fully matched — the scan terminates.

  Final answer: "bcde" (bestStart=1, bestLen=4)
  ```

- **Alternative Approaches:**
  - Brute force substring + subsequence check: O(n² · m), too slow for `n` up to 2 * 10^4
  - Dynamic programming: `dp[i][j]` = the starting index in `s1` of the shortest window ending at `i` that makes `s2[0..j]` a subsequence; fill left to right. This achieves O(n · m) time and O(n · m) space (or O(m) with rolling optimization), trading some space for a more uniform/predictable running time than the two-pointer approach's worst case

- **Similar Problems:**
  - Minimum Window Substring
  - Is Subsequence
  - Number of Matching Subsequences
  - Shortest Way to Form String

- **Follow-up:**
  - What if you needed to find windows for many different `s2` queries against the same `s1`? (Precompute, for each position and character, the next occurrence index — enables O(m log n) per query via binary jumping)
  - What if `s2` could contain wildcard characters that match anything? (Adjust the character-comparison step in both passes to treat the wildcard as an automatic match)
