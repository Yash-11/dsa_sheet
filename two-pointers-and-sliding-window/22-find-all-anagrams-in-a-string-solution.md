# Find All Anagrams in a String

## Problem Description

Given two strings `s` and `p`, return an array of all the start indices of `p`'s anagrams in `s`. You may return the answer in **any order**.

An **anagram** is a word or phrase formed by rearranging the letters of a different word or phrase, typically using all the original letters exactly once.

**Constraints:**
- 1 <= s.length, p.length <= 3 * 10^4
- `s` and `p` consist of lowercase English letters

---

## Examples

### Example 1:
```
Input: s = "cbaebabacd", p = "abc"
Output: [0,6]
Explanation: The substring with start index 0 is "cba", which is an anagram of "abc".
The substring with start index 6 is "bac", which is an anagram of "abc".
```

### Example 2:
```
Input: s = "abab", p = "ab"
Output: [0,1,2]
Explanation: The substring with start index 0 is "ab", which is an anagram of "ab".
The substring with start index 1 is "ba", which is an anagram of "ab".
The substring with start index 2 is "ab", which is an anagram of "ab".
```

### Example 3:
```
Input: s = "a", p = "ab"
Output: []
Explanation: p is longer than s, so no window of s can ever match p's length. No anagrams exist.
```

---

## Approach/Intuition

This is a **fixed-size sliding window** problem: every anagram of `p` found in `s` must have exactly `p.length()` characters, so the window size never changes — it only slides.

**Key Insight:** Two strings are anagrams of each other if and only if they contain the exact same multiset of characters. Since the alphabet is fixed (lowercase English letters), we can represent "the multiset of characters in the current window" as a 26-length frequency array and compare it to the frequency array of `p`. If the two arrays are equal, the window is an anagram of `p`.

**Strategy:**
1. Build a frequency array `need[26]` for `p`.
2. Slide a window of size `p.length()` across `s`, maintaining a frequency array `window[26]` for the characters currently inside the window.
3. As the window slides one step to the right: add the new character entering on the right, remove the character leaving on the left, so the update is O(1) instead of recomputing the whole window from scratch.
4. Whenever `window` equals `need`, the current window's start index is part of the answer.

**Why this is efficient:** Comparing two 26-length arrays is O(26) = O(1) (constant, independent of input size), so instead of re-sorting or re-hashing each substring (which would cost O(k log k) or O(k) per window), each slide step costs O(1) amortized, giving O(n) overall.

---

## Algorithm Steps

1. If `s.length() < p.length()`, return an empty list immediately (no window can fit).
2. Build `need[26]`: frequency of each character in `p`.
3. Build `window[26]`: frequency of each character in the first `p.length()` characters of `s`.
4. If `window` equals `need`, record index `0` as a match.
5. Slide the window from index `p.length()` to `s.length() - 1`:
   - Let `right` be the current index; add `s.charAt(right)` to `window`.
   - Let `left = right - p.length()`; remove `s.charAt(left)` from `window` (it has left the window).
   - If `window` equals `need`, record the new window's start index (`right - p.length() + 1`) as a match.
6. Return the list of recorded start indices.

---

## Java Solution

**Fixed-Size Sliding Window with Frequency Arrays (Optimal)**
```java
import java.util.ArrayList;
import java.util.List;

class Solution {
    public List<Integer> findAnagrams(String s, String p) {
        List<Integer> result = new ArrayList<>();
        int sLen = s.length();
        int pLen = p.length();

        // p can't fit inside s at all
        if (sLen < pLen) {
            return result;
        }

        int[] need = new int[26];   // target frequency (from p)
        int[] window = new int[26]; // current window frequency (from s)

        // Initialize need[] and the first window of size pLen
        for (int i = 0; i < pLen; i++) {
            need[p.charAt(i) - 'a']++;
            window[s.charAt(i) - 'a']++;
        }

        // Check the very first window
        if (matches(need, window)) {
            result.add(0);
        }

        // Slide the window one character at a time
        for (int right = pLen; right < sLen; right++) {
            // Character entering the window on the right
            window[s.charAt(right) - 'a']++;

            // Character leaving the window on the left
            int left = right - pLen;
            window[s.charAt(left) - 'a']--;

            // Window now spans [left + 1, right]
            if (matches(need, window)) {
                result.add(left + 1);
            }
        }

        return result;
    }

    // Compare two 26-length frequency arrays for equality — O(26) = O(1)
    private boolean matches(int[] need, int[] window) {
        for (int i = 0; i < 26; i++) {
            if (need[i] != window[i]) {
                return false;
            }
        }
        return true;
    }
}
```

**Optimized: Track a Running "Mismatch Count" Instead of Comparing Arrays**
```java
import java.util.ArrayList;
import java.util.List;

class Solution {
    public List<Integer> findAnagrams(String s, String p) {
        List<Integer> result = new ArrayList<>();
        int sLen = s.length();
        int pLen = p.length();
        if (sLen < pLen) return result;

        int[] diff = new int[26]; // need[c] - window[c]
        for (int i = 0; i < pLen; i++) {
            diff[p.charAt(i) - 'a']++;
        }

        // "mismatches" = number of letters whose diff[c] != 0
        int mismatches = 0;
        for (int count : diff) {
            if (count != 0) mismatches++;
        }

        for (int right = 0; right < sLen; right++) {
            int rightChar = s.charAt(right) - 'a';

            // Adding s[right] to the window decreases diff[rightChar] by 1
            if (diff[rightChar] == 0) mismatches++;
            diff[rightChar]--;
            if (diff[rightChar] == 0) mismatches--;

            int left = right - pLen;
            if (left >= 0) {
                int leftChar = s.charAt(left) - 'a';
                // Removing s[left] from the window increases diff[leftChar] by 1
                if (diff[leftChar] == 0) mismatches++;
                diff[leftChar]++;
                if (diff[leftChar] == 0) mismatches--;
            }

            if (right >= pLen - 1 && mismatches == 0) {
                result.add(right - pLen + 1);
            }
        }

        return result;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- `n = s.length()`. Building the initial window and sliding across the rest of `s` each take O(n) total work (each character enters and leaves the window exactly once).
- The first solution's per-window comparison costs O(26), which is a constant, so the overall time is O(26n) = O(n).
- The optimized "mismatch count" version drops even that constant factor, doing true O(1) work per slide step.

**Space Complexity:** O(1)
- The frequency arrays are fixed size 26 (bounded by the lowercase English alphabet), independent of input size.
- The output list is not counted as auxiliary space since it's the required return value (it can hold up to O(n) indices in the worst case, e.g., `s = "aaaa...", p = "a"`).

---

## Additional Notes

- **Edge Cases:**
  - `p` longer than `s` — no anagram is possible, return an empty list
  - `s` and `p` of equal length — at most one possible match (index 0)
  - `p` has repeated characters (e.g., `p = "aab"`) — frequency arrays naturally handle duplicates correctly
  - No anagrams exist anywhere in `s` — return an empty list, not `null`

- **Common Mistakes:**
  - Recomputing/sorting each window from scratch instead of incrementally sliding — turns an O(n) algorithm into O(n · k log k)
  - Off-by-one errors when computing the "character leaving the window" index (`left = right - pLen`, not `right - pLen + 1`)
  - Forgetting the length check (`s.length() < p.length()`), which can lead to negative indices
  - Using a `HashMap<Character, Integer>` instead of a fixed `int[26]` array — works but is noticeably slower due to boxing/hashing overhead

- **Visualization:**
  ```
  s = "cbaebabacd", p = "abc"   (need: a=1,b=1,c=1)

  window "cba" (0..2): a=1,b=1,c=1 -> matches! index 0
  slide -> window "bae" (1..3): a=1,b=1,e=1 -> no match
  slide -> window "aeb" (2..4): no match
  ...
  slide -> window "bac" (6..8): a=1,b=1,c=1 -> matches! index 6

  Output: [0, 6]
  ```

- **Alternative Approaches:**
  - Sort each window of length `p.length()` and compare to sorted `p`: O(n · k log k), much slower
  - HashMap-based frequency comparison: same O(n) time class as the array approach but slower in practice
  - This problem is a direct generalization of **Permutation in String** (#21 in this folder) — that problem only needs a boolean "does any anagram exist", while this one needs *all* starting indices; the sliding window technique is identical

- **Similar Problems:**
  - Permutation in String
  - Minimum Window Substring
  - Longest Substring Without Repeating Characters
  - Group Anagrams

- **Follow-up:**
  - What if the alphabet includes uppercase letters or Unicode? (Use a `HashMap<Character, Integer>` instead of a fixed-size array, or a larger fixed array sized to the alphabet)
  - What if you needed to find anagrams of multiple pattern strings simultaneously? (Precompute frequency signatures for each pattern and check the window against each)
