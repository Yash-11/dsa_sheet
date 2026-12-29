# Minimum Window Substring

## Problem Description

Given two strings `s` and `t` of lengths `m` and `n` respectively, return the minimum window substring of `s` such that every character in `t` (**including duplicates**) is included in the window. If there is no such substring, return the empty string `""`.

The testcases will be generated such that the answer is **unique**.

**Constraints:**
- `m == s.length`
- `n == t.length`
- `1 <= m, n <= 10^5`
- `s` and `t` consist of uppercase and lowercase English letters.

**Follow-up:** Could you find an algorithm that runs in `O(m + n)` time?

---

## Examples

### Example 1:
```
Input: s = "ADOBECODEBANC", t = "ABC"
Output: "BANC"
Explanation: The minimum window substring "BANC" includes 'A', 'B', and 'C' from
string t.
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
Since the largest window of s only has one 'a', return empty string.
```

---

## Approach/Intuition

This is the hardest of the classic **sliding window + hashmap** problems, since the window's validity depends not just on "no duplicates" but on satisfying a full **frequency requirement**: the window must contain at least as many of each character as `t` does.

**Key Insight:** Use a `HashMap<Character, Integer>` called `need` to record how many of each character `t` requires. Use a second map, `windowCount`, to track how many of each required character the current window `[left, right]` currently holds. Additionally maintain a single integer counter, `formed`, tracking how many *distinct* characters in `need` currently have their required count fully satisfied in the window (`windowCount.get(c) == need.get(c)`). The window is fully valid exactly when `formed == need.size()` (all distinct required characters are satisfied), **not** when the total count of matched characters equals `t.length()` — this distinction matters because of duplicate characters in `t`.

**Two-pointer expand/contract strategy:**
- **Expand** `right` one character at a time, updating `windowCount` and `formed` as we include new characters into the window.
- Whenever the window becomes valid (`formed == need.size()`), **contract** from `left` as much as possible while it remains valid, recording the smallest valid window seen so far each time we successfully shrink. Shrinking stops the moment removing `s[left]` would break validity (i.e., that character's count would drop below what's required).

**Why is this O(m + n) and not worse?** Each pointer, `left` and `right`, only ever moves forward, never backward. So across the whole algorithm, `right` advances at most `m` times and `left` advances at most `m` times, giving O(m) total pointer movement (plus O(n) to build the initial `need` map from `t`), rather than re-scanning windows repeatedly.

**Why track `formed` instead of comparing maps directly?** Comparing two hashmaps for equality on every step would be expensive (O(distinct characters) per comparison). By maintaining a running counter of "how many requirements are currently exactly met," we get an O(1) check for window validity at every step.

---

## Algorithm Steps

1. If `t.length() > s.length()`, return `""` immediately (impossible).
2. Build the `need` map: for each character in `t`, increment its required count.
3. Initialize `windowCount` (an empty map for characters currently in the window that are relevant to `t`), `formed = 0`, `left = 0`.
4. Initialize `bestLen = Integer.MAX_VALUE` and `bestLeft = 0` to track the best window found.
5. Iterate `right` from `0` to `s.length() - 1`:
   - Let `c = s.charAt(right)`. If `c` is a character in `need`, increment `windowCount.get(c)`; if this brings `windowCount.get(c)` exactly equal to `need.get(c)`, increment `formed`.
   - While `formed == need.size()` (window is currently valid):
     - If `right - left + 1 < bestLen`, update `bestLen = right - left + 1` and `bestLeft = left`.
     - Let `leftChar = s.charAt(left)`. If `leftChar` is in `need`, decrement `windowCount.get(leftChar)`; if this drops it *below* `need.get(leftChar)`, decrement `formed` (window becomes invalid).
     - Advance `left++`.
6. If `bestLen` was never updated (still `Integer.MAX_VALUE`), return `""`. Otherwise return `s.substring(bestLeft, bestLeft + bestLen)`.

---

## Java Solution

**Sliding Window with Frequency HashMap (Optimal, O(m + n))**
```java
class Solution {
    public String minWindow(String s, String t) {
        if (s.length() < t.length() || t.isEmpty()) {
            return "";
        }

        // Frequency of each character required by t
        Map<Character, Integer> need = new HashMap<>();
        for (char c : t.toCharArray()) {
            need.put(c, need.getOrDefault(c, 0) + 1);
        }

        // Frequency of characters (relevant to t) currently in the window
        Map<Character, Integer> windowCount = new HashMap<>();

        int required = need.size(); // number of distinct chars that must be satisfied
        int formed = 0;             // number of distinct chars currently fully satisfied

        int left = 0;
        int bestLen = Integer.MAX_VALUE;
        int bestLeft = 0;

        for (int right = 0; right < s.length(); right++) {
            char c = s.charAt(right);

            // Expand: include s[right] into the window
            if (need.containsKey(c)) {
                windowCount.put(c, windowCount.getOrDefault(c, 0) + 1);
                if (windowCount.get(c).intValue() == need.get(c).intValue()) {
                    formed++; // this character's requirement is now exactly met
                }
            }

            // Contract: while the window satisfies all requirements, try to shrink it
            while (formed == required) {
                // Record this window if it's the smallest valid one so far
                if (right - left + 1 < bestLen) {
                    bestLen = right - left + 1;
                    bestLeft = left;
                }

                char leftChar = s.charAt(left);
                if (need.containsKey(leftChar)) {
                    windowCount.put(leftChar, windowCount.get(leftChar) - 1);
                    if (windowCount.get(leftChar) < need.get(leftChar)) {
                        formed--; // removing this char breaks the requirement
                    }
                }
                left++; // shrink the window from the left
            }
        }

        return bestLen == Integer.MAX_VALUE ? "" : s.substring(bestLeft, bestLeft + bestLen);
    }
}
```

**Array-Based Frequency Counting (Optimized for English Letters)**
```java
class Solution {
    public String minWindow(String s, String t) {
        if (s.length() < t.length() || t.isEmpty()) {
            return "";
        }

        // 128 covers all standard ASCII (upper/lowercase English letters included)
        int[] need = new int[128];
        int required = 0; // number of distinct characters t requires

        for (char c : t.toCharArray()) {
            if (need[c] == 0) {
                required++; // first time seeing this character
            }
            need[c]++;
        }

        int[] windowCount = new int[128];
        int formed = 0;
        int left = 0;
        int bestLen = Integer.MAX_VALUE;
        int bestLeft = 0;

        for (int right = 0; right < s.length(); right++) {
            char c = s.charAt(right);
            windowCount[c]++;
            if (windowCount[c] == need[c]) {
                formed++;
            }

            while (formed == required) {
                if (right - left + 1 < bestLen) {
                    bestLen = right - left + 1;
                    bestLeft = left;
                }

                char leftChar = s.charAt(left);
                windowCount[leftChar]--;
                if (windowCount[leftChar] < need[leftChar]) {
                    formed--;
                }
                left++;
            }
        }

        return bestLen == Integer.MAX_VALUE ? "" : s.substring(bestLeft, bestLeft + bestLen);
    }
}
```

**Brute Force (For Comparison)**
```java
class Solution {
    public String minWindow(String s, String t) {
        Map<Character, Integer> need = new HashMap<>();
        for (char c : t.toCharArray()) {
            need.put(c, need.getOrDefault(c, 0) + 1);
        }

        String best = "";
        // Try every possible substring start/end pair
        for (int i = 0; i < s.length(); i++) {
            Map<Character, Integer> window = new HashMap<>();
            for (int j = i; j < s.length(); j++) {
                char c = s.charAt(j);
                window.put(c, window.getOrDefault(c, 0) + 1);

                if (containsAll(window, need)) {
                    String candidate = s.substring(i, j + 1);
                    if (best.isEmpty() || candidate.length() < best.length()) {
                        best = candidate;
                    }
                    break; // no need to extend further for this start index
                }
            }
        }
        return best;
    }

    private boolean containsAll(Map<Character, Integer> window, Map<Character, Integer> need) {
        for (Map.Entry<Character, Integer> entry : need.entrySet()) {
            if (window.getOrDefault(entry.getKey(), 0) < entry.getValue()) {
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
- Where `m = s.length()` and `n = t.length()`. Building `need` takes O(n). The sliding window then processes `s` with `right` and `left` each advancing at most `m` times total (never moving backward), and each step does O(1) work (O(128) worst case for the array-based `containsAll`-style checks, which is effectively constant), giving O(m) for the main scan.
- Brute force: O(m^2 * n) in the worst case — O(m^2) substrings to consider (bounded further by the early `break`), each requiring up to O(n) to validate against `need`.

**Space Complexity:** O(m + n) worst case for the hashmap version, O(1) for the array-based version
- `need` and `windowCount` together hold at most O(k) entries where `k` is the number of distinct characters (bounded by the alphabet size, effectively O(1) for English letters, or O(n) in the absolute worst case if every character of `t` were distinct).
- The array-based version uses fixed-size `int[128]` arrays, giving true O(1) auxiliary space regardless of input size.

---

## Additional Notes

- **Edge Cases:**
  - `t` longer than `s` — no valid window can exist; return `""` immediately as a fast-path check.
  - `t` contains duplicate characters (e.g., `t = "aa"`) — the `formed`/`need` counting approach correctly requires the window to have *at least* 2 `'a'`s, not just 1, which naive HashSet-based "contains all characters" approaches would get wrong.
  - No valid window exists at all (e.g., `s = "a", t = "aa"`) — `bestLen` stays `Integer.MAX_VALUE`, so the function returns `""`.
  - The entire string `s` is itself the minimum window (e.g., `s = "a", t = "a"`).
  - Characters in `s` that never appear in `t` — the HashMap version simply skips them via `need.containsKey(c)`. The array version is also safe: since `windowCount[c]` only ever increases starting from `0`, an unrequired character (`need[c] == 0`) becomes `1` after its first increment, which never equals `need[c] == 0`, so it can never falsely contribute to `formed`.

- **Common Mistakes:**
  - Comparing total matched character count to `t.length()` instead of tracking `formed == need.size()` — this fails when `t` has duplicate characters, since total count can reach `t.length()` without every individual character's requirement being satisfied.
  - Forgetting to only decrement `formed` when the count drops *strictly below* the required amount (using `<` not `<=`), which would incorrectly mark a still-valid character as unsatisfied.
  - Trying to shrink the window using a `for` loop with a fixed number of steps rather than a `while (formed == required)` loop, missing the chance to find an even smaller valid window.
  - Rebuilding the `need`/`windowCount` maps from scratch on every window instead of incrementally updating them — this turns an O(m) scan into something much slower.

- **Alternative Approaches:**
  - **Array-based counting:** Since the problem restricts characters to English letters, a fixed-size `int[128]` (or `int[52]` if case matters can be normalized) array replaces the HashMap for both `need` and `windowCount`, avoiding hashing/boxing overhead — same algorithmic complexity but faster in practice.
  - **Brute force:** Check every substring for containing all of `t`'s characters (with correct multiplicities) — О(m^2 * n) or worse, useful only for validating correctness on small inputs.

- **Similar Problems:**
  - Longest Substring Without Repeating Characters
  - Permutation in String
  - Find All Anagrams in a String
  - Substring with Concatenation of All Words
  - Sliding Window Maximum

- **Follow-up:**
  - The problem's own follow-up asks for O(m + n) time — the frequency-map + `formed` counter sliding window achieves exactly this.
  - How would you adapt this to find the minimum window across a *stream* of characters (online algorithm) rather than a fixed string `s`?
  - How would you return *all* minimum-length windows (not just the first found), if there could be ties?
