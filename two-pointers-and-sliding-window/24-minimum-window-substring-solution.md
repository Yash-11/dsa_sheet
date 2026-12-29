# Minimum Window Substring

## Problem Description

Given two strings `s` and `t` of lengths `m` and `n` respectively, return the **minimum window substring** of `s` such that every character in `t` (**including duplicates**) is included in the window. If there is no such substring, return the empty string `""`.

The testcases will be generated such that the answer is **unique**.

**Constraints:**
- m == s.length
- n == t.length
- 1 <= m, n <= 10^5
- `s` and `t` consist of uppercase and lowercase English letters

---

## Examples

### Example 1:
```
Input: s = "ADOBECODEBANC", t = "ABC"
Output: "BANC"
Explanation: The minimum window substring "BANC" includes 'A', 'B', and 'C' from string t.
```

### Example 2:
```
Input: s = "a", t = "a"
Output: "a"
Explanation: The entire string s is the minimum window.
```

### Example 3:
```
Input: s = "a", t = "aa"
Output: ""
Explanation: Both 'a's from t must be included in the window.
Since the largest window of s only has one 'a', return the empty string.
```

---

## Approach/Intuition

This is the canonical **variable-size sliding window** problem. Unlike Find All Anagrams (fixed window size) or Grumpy Bookstore Owner (fixed window size), here the window must **grow and shrink dynamically**: we expand `right` to find *some* window that satisfies the requirement, then greedily contract `left` to shrink that window as much as possible while it still satisfies the requirement.

**Key Insight:** Use two hash maps (or frequency arrays sized for the alphabet):
- `need`: frequency of each character required by `t`.
- `window`: frequency of each character currently inside the sliding window `[left, right]`.

Rather than comparing the two maps entirely on every step (which would be expensive), maintain a single integer counter `formed`, representing **how many distinct characters currently have their required count fully satisfied** inside the window. When `formed == need.size()` (the number of distinct characters required), the window is valid — it contains at least as many of each required character as `t` does.

**Two-pointer expand/contract strategy:**
1. **Expand** `right` one step at a time, adding `s.charAt(right)` to `window`, and increment `formed` whenever a character's count in `window` first reaches its required count in `need`.
2. **While the window is valid** (`formed == need.size()`), try to **shrink** from the left: record the window if it's the smallest valid one seen so far, then remove `s.charAt(left)` from `window` (decrementing `formed` if that removal drops a required character below its needed count), and advance `left`.
3. Repeat until `right` reaches the end of `s`.

**Why greedy shrinking works:** Once a window `[left, right]` is valid, any larger window starting at the same `left` is also valid but strictly worse (larger), so there's no reason to keep it — we always want to shrink as far as possible before expanding again. This greedy strategy, combined with the fact that `left` and `right` each only move forward (never backward), guarantees every character in `s` is visited a bounded number of times, giving linear time overall.

---

## Algorithm Steps

1. If `t` is empty or longer than `s`, return `""`.
2. Build `need`: a frequency map of characters in `t`. Let `required = need.size()` (number of *distinct* characters needed).
3. Initialize `left = 0`, `formed = 0`, `window` as an empty frequency map, and `bestLen = Integer.MAX_VALUE`, `bestLeft = 0`.
4. For `right` from `0` to `s.length() - 1`:
   - Add `s.charAt(right)` to `window`.
   - If this character is in `need` and `window`'s count for it now exactly equals `need`'s count, increment `formed`.
   - While `formed == required` (window is currently valid):
     - If `right - left + 1 < bestLen`, update `bestLen = right - left + 1` and `bestLeft = left`.
     - Remove `s.charAt(left)` from `window`.
     - If this character is in `need` and `window`'s count for it now drops below `need`'s count, decrement `formed`.
     - Increment `left`.
5. If `bestLen == Integer.MAX_VALUE`, no valid window was found — return `""`.
6. Otherwise return `s.substring(bestLeft, bestLeft + bestLen)`.

---

## Java Solution

**Variable-Size Sliding Window with need/have Maps (Optimal)**
```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    public String minWindow(String s, String t) {
        if (s.length() == 0 || t.length() == 0 || s.length() < t.length()) {
            return "";
        }

        // Frequency of each character required by t
        Map<Character, Integer> need = new HashMap<>();
        for (char c : t.toCharArray()) {
            need.put(c, need.getOrDefault(c, 0) + 1);
        }
        int required = need.size(); // number of DISTINCT characters needed

        // Frequency of each character currently in the window
        Map<Character, Integer> window = new HashMap<>();
        int formed = 0; // number of distinct chars whose need is currently satisfied

        int left = 0;
        int bestLen = Integer.MAX_VALUE;
        int bestLeft = 0;

        for (int right = 0; right < s.length(); right++) {
            char rightChar = s.charAt(right);
            window.put(rightChar, window.getOrDefault(rightChar, 0) + 1);

            // Did this character's count just reach exactly what's needed?
            if (need.containsKey(rightChar) &&
                window.get(rightChar).intValue() == need.get(rightChar).intValue()) {
                formed++;
            }

            // Window is valid: shrink from the left as much as possible
            while (formed == required) {
                if (right - left + 1 < bestLen) {
                    bestLen = right - left + 1;
                    bestLeft = left;
                }

                char leftChar = s.charAt(left);
                window.put(leftChar, window.get(leftChar) - 1);

                // Removing this character breaks the requirement for it
                if (need.containsKey(leftChar) &&
                    window.get(leftChar) < need.get(leftChar)) {
                    formed--;
                }

                left++;
            }
        }

        return bestLen == Integer.MAX_VALUE ? "" : s.substring(bestLeft, bestLeft + bestLen);
    }
}
```

**Brute Force: Check Every Substring**
```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    public String minWindow(String s, String t) {
        Map<Character, Integer> need = new HashMap<>();
        for (char c : t.toCharArray()) {
            need.put(c, need.getOrDefault(c, 0) + 1);
        }

        String best = "";
        for (int i = 0; i < s.length(); i++) {
            for (int j = i; j < s.length(); j++) {
                String candidate = s.substring(i, j + 1);
                if (containsAll(candidate, need) &&
                    (best.isEmpty() || candidate.length() < best.length())) {
                    best = candidate;
                }
            }
        }
        return best;
    }

    private boolean containsAll(String candidate, Map<Character, Integer> need) {
        Map<Character, Integer> count = new HashMap<>();
        for (char c : candidate.toCharArray()) {
            count.put(c, count.getOrDefault(c, 0) + 1);
        }
        for (Map.Entry<Character, Integer> entry : need.entrySet()) {
            if (count.getOrDefault(entry.getKey(), 0) < entry.getValue()) {
                return false;
            }
        }
        return true;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(m + n)
- `m = s.length()`, `n = t.length()`. Building `need` costs O(n).
- `right` advances across `s` exactly once (O(m) total), and `left` also only ever advances forward, never resetting — across the whole algorithm `left` moves at most `m` times total. So despite the nested `while` loop, the total work is O(m) amortized, not O(m²).
- Overall: O(m + n). The brute force above is O(m³) in the worst case (O(m²) substrings, each O(m) to validate).

**Space Complexity:** O(m + n)
- `need` holds up to O(n) distinct characters (bounded by the alphabet size in practice, O(52) for mixed-case letters).
- `window` holds up to O(m) distinct characters in the worst case, again bounded by alphabet size.
- In practice, since the alphabet is fixed (uppercase + lowercase English letters), both maps are bounded by O(1) (at most 52 entries), making the auxiliary space effectively O(1).

---

## Additional Notes

- **Edge Cases:**
  - `t` longer than `s` — no valid window can exist, return `""`
  - `t` has duplicate characters (e.g., `t = "aa"`) — the frequency-count approach correctly requires the window to have *at least* two `'a'`s
  - No valid window exists anywhere in `s` — `bestLen` stays `Integer.MAX_VALUE`, return `""`
  - `s == t` — the entire string is the answer
  - Case sensitivity — `'A'` and `'a'` are different characters per the constraints

- **Common Mistakes:**
  - Comparing the entire `window` and `need` maps on every step instead of tracking a `formed` counter — this turns an O(1) validity check into an O(k) one, degrading overall complexity
  - Incrementing/decrementing `formed` unconditionally instead of only exactly when a count crosses the "exactly equal to needed" boundary (using `==` for increment, `<` for decrement — not `>=`/`<=`, which would double count)
  - Forgetting characters not in `t` still get added to `window` (they're harmless bookkeeping — only characters present in `need` affect `formed`)
  - Not handling the "no answer" case and returning a garbage substring like `s.substring(0, Integer.MAX_VALUE)`

- **Visualization:**
  ```
  s = "ADOBECODEBANC", t = "ABC"   need: A=1,B=1,C=1 (required=3)

  Expand right until window first becomes valid:
  right=0..9 -> window "ADOBECODE" doesn't yet contain B... continue
  right=10 (B) -> window "ADOBECODEB" now has A,B,C(from earlier)... formed=3, valid!
    shrink left: "ADOBECODEB" (len 10) is current best
    left creeps forward while still valid... eventually invalid, formed<3

  Continue expanding right=11 (A), right=12 (N), right=13... etc.
  Eventually window "BANC" (right=12? indices 9..12) is found: formed=3, len=4
    This becomes the new best (4 < 10)

  Final answer: "BANC"
  ```

- **Alternative Approaches:**
  - Brute force substring enumeration + validation: O(m³), far too slow for `m` up to 10^5
  - Using fixed-size `int[128]` arrays instead of `HashMap<Character, Integer>` for `need`/`window` avoids boxing/hashing overhead and is faster in practice while keeping the same O(m + n) complexity

- **Similar Problems:**
  - Find All Anagrams in a String
  - Permutation in String
  - Longest Substring Without Repeating Characters
  - Minimum Window Subsequence (order-sensitive variant — see problem #27)

- **Follow-up:**
  - What if there could be multiple valid answers of the same minimum length? (Return any one — track the first found, as the two-pointer scan naturally does)
  - What if `t` could contain characters outside the standard alphabet (e.g., Unicode)? (Switch `need`/`window` back to `HashMap<Character, Integer>` for generality)
