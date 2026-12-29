# Minimum Window Substring

## Problem Description

Given two strings `s` and `t`, return the minimum window substring of `s` such that every character in `t` (including duplicates) is included in the window. If there is no such substring, return the empty string `""`.

**Constraints:**
- 1 <= s.length, t.length <= 10^5
- `s` and `t` consist of uppercase and lowercase English letters

---

## Examples

### Example 1:
```
Input: s = "ADOBECODEBANC", t = "ABC"
Output: "BANC"
Explanation: The minimum window substring "BANC" includes 'A', 'B', and 'C' from t.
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
Explanation: Both 'a's from t must be included, but s only has one 'a', so no valid window exists.
```

---

## Approach/Intuition

- Use a **sliding window** with two pointers, `left` and `right`, expanding and contracting over `s`.
- Track the required character counts from `t` in a hash map, and how many of these requirements are currently satisfied.
- Expand `right` until the window contains all required characters (with correct multiplicities).
- Once valid, try to shrink from `left` as much as possible while remaining valid, recording the smallest valid window found.

**Key Insight:** Every window expansion happens at most n times, and every contraction happens at most n times, so despite the nested-looking loop, total work is O(n) — this is the classic "variable-size sliding window" pattern.

---

## Algorithm Steps

1. If `t.length() > s.length()`, return `""`.
2. Build a frequency map `need` for characters in `t`.
3. Initialize `windowCounts` map, `have = 0`, `required = need.size()`, and result tracking variables (`resultLength = infinity`, `resultLeft = 0`).
4. Expand `right` from 0 to n-1:
   - Add `s[right]` to `windowCounts`.
   - If `s[right]` is in `need` and `windowCounts[s[right]] == need[s[right]]`, increment `have`.
   - While `have == required` (window is valid):
     - Update the result if this window is smaller than the best found so far.
     - Try shrinking: remove `s[left]` from `windowCounts`; if it drops below `need[s[left]]`, decrement `have`.
     - Move `left++`.
5. Return the smallest window found, or `""` if none was found.

---

## Java Solution

```java
class Solution {
    public String minWindow(String s, String t) {
        if (s.length() < t.length()) {
            return "";
        }

        Map<Character, Integer> need = new HashMap<>();
        for (char c : t.toCharArray()) {
            need.put(c, need.getOrDefault(c, 0) + 1);
        }

        Map<Character, Integer> windowCounts = new HashMap<>();
        int have = 0;
        int required = need.size();

        int resultLength = Integer.MAX_VALUE;
        int resultLeft = 0;
        int left = 0;

        for (int right = 0; right < s.length(); right++) {
            char c = s.charAt(right);
            windowCounts.put(c, windowCounts.getOrDefault(c, 0) + 1);

            if (need.containsKey(c) && windowCounts.get(c).intValue() == need.get(c).intValue()) {
                have++;
            }

            // Try to shrink the window while it's still valid
            while (have == required) {
                if (right - left + 1 < resultLength) {
                    resultLength = right - left + 1;
                    resultLeft = left;
                }

                char leftChar = s.charAt(left);
                windowCounts.put(leftChar, windowCounts.get(leftChar) - 1);
                if (need.containsKey(leftChar) && windowCounts.get(leftChar) < need.get(leftChar)) {
                    have--;
                }

                left++;
            }
        }

        return resultLength == Integer.MAX_VALUE ? "" : s.substring(resultLeft, resultLeft + resultLength);
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(|s| + |t|)
- Building the `need` map takes O(|t|). The sliding window over `s` does O(1) amortized work per character since `left` and `right` each move forward at most n times total.

**Space Complexity:** O(|s| + |t|)
- In the worst case, `need` and `windowCounts` each hold up to the size of the character set present in `t` and the window, respectively (bounded by the alphabet size, effectively O(1) for fixed alphabets, but O(k) in general).

---

## Additional Notes

- **Edge Cases:**
  - `t` longer than `s` (immediately return `""`).
  - `t` has duplicate characters (must be tracked via exact counts, not just presence).
  - No valid window exists (return `""`).
  - `s == t` (the entire string is the answer).
- **Common Mistakes:**
  - Using a `Set` instead of counting exact character frequencies, which fails when `t` has duplicate characters.
  - Forgetting to update `resultLength`/`resultLeft` **before** shrinking the window (must record the valid window first, then try to shrink).
- **Alternative Approaches:**
  - Fixed-size array of 128 (ASCII) counters instead of `HashMap` for a constant-factor speedup.
