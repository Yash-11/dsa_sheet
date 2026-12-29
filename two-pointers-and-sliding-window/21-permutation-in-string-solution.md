# Permutation in String

## Problem Description

Given two strings `s1` and `s2`, return `true` if `s2` contains a **permutation** of `s1`, or `false` otherwise.

In other words, return `true` if one of `s1`'s permutations is the substring of `s2`.

**Constraints:**
- 1 <= s1.length, s2.length <= 10^4
- `s1` and `s2` consist of lowercase English letters

---

## Examples

### Example 1:
```
Input: s1 = "ab", s2 = "eidbaooo"
Output: true
Explanation: s2 contains one permutation of s1 ("ba").
```

### Example 2:
```
Input: s1 = "ab", s2 = "eidboaoo"
Output: false
Explanation: No substring of s2 is a permutation of s1.
```

### Example 3:
```
Input: s1 = "adc", s2 = "dcda"
Output: true
Explanation: The substring "dca" of s2 (starting at index 1) is a permutation of s1 = "adc".
```

---

## Approach/Intuition

A permutation of `s1` is just any rearrangement of its characters — so asking "does `s2` contain a permutation of `s1`" is really asking: **"does some contiguous substring of `s2`, of the same length as `s1`, have the exact same character frequency counts as `s1`?"** Order doesn't matter, only the multiset of characters.

**Key Insight:** This becomes a **fixed-size sliding window** problem. Since a valid match must be exactly `s1.length()` characters long, we slide a window of that fixed size across `s2`, and at each position check whether the window's character-frequency array matches `s1`'s character-frequency array exactly.

**Why sliding window beats regenerating permutations:** `s1` could have up to 10,000 characters, and the number of distinct permutations of a string is factorial in its length — actually generating and searching for permutations is computationally infeasible. Comparing character frequency counts sidesteps that entirely: two strings of equal length are permutations of each other **if and only if** they have identical character counts.

**Making the comparison O(1) instead of O(26) per step:** Rather than comparing two 26-length frequency arrays from scratch at every window position (which would cost O(26n) overall — still fine here, but avoidable), we can maintain a single integer `matches` that counts how many of the 26 letters currently have equal counts between the window and `s1`. As the window slides by one position (one character leaves on the left, one enters on the right), we only need to update the `matches` counter for the (at most) two letters whose counts just changed, turning each slide into O(1) work.

---

## Algorithm Steps

1. If `s1.length() > s2.length()`, return `false` immediately (`s2` can't possibly contain a same-length-or-longer substring)
2. Build a frequency array `s1Count[26]` for the characters of `s1`
3. Build a frequency array `windowCount[26]` for the first `s1.length()` characters of `s2` (the initial window)
4. Compare `s1Count` and `windowCount`; if they're equal, return `true`
5. Slide the window one character at a time from `s1.length()` to `s2.length() - 1`:
   - Add the new character entering the window on the right to `windowCount`
   - Remove the character leaving the window on the left from `windowCount`
   - Compare `s1Count` and `windowCount`; if they're equal, return `true`
6. If no window ever matched, return `false`

*(The optimized version tracks a `matches` counter incrementally instead of comparing full 26-length arrays at every step — see the Java solution below.)*

---

## Java Solution

**Sliding Window with Incremental Match Counter (Optimal)**
```java
class Solution {
    public boolean checkInclusion(String s1, String s2) {
        int n = s1.length();
        int m = s2.length();

        if (n > m) {
            return false; // s1 can't fit inside a shorter s2
        }

        int[] s1Count = new int[26];
        int[] windowCount = new int[26];

        // Build frequency counts for s1 and the first window of s2
        for (int i = 0; i < n; i++) {
            s1Count[s1.charAt(i) - 'a']++;
            windowCount[s2.charAt(i) - 'a']++;
        }

        // 'matches' tracks how many of the 26 letters currently have equal
        // counts in s1Count and windowCount
        int matches = 0;
        for (int i = 0; i < 26; i++) {
            if (s1Count[i] == windowCount[i]) {
                matches++;
            }
        }

        if (matches == 26) {
            return true; // first window is already a permutation
        }

        // Slide the window across the rest of s2, one character at a time
        for (int right = n; right < m; right++) {
            int addChar = s2.charAt(right) - 'a';
            int removeChar = s2.charAt(right - n) - 'a';

            // Add the new character entering the window
            if (s1Count[addChar] == windowCount[addChar]) {
                matches--; // was matching, about to become unequal
            }
            windowCount[addChar]++;
            if (s1Count[addChar] == windowCount[addChar]) {
                matches++; // just became equal again
            }

            // Remove the character leaving the window
            if (s1Count[removeChar] == windowCount[removeChar]) {
                matches--;
            }
            windowCount[removeChar]--;
            if (s1Count[removeChar] == windowCount[removeChar]) {
                matches++;
            }

            if (matches == 26) {
                return true;
            }
        }

        return false;
    }
}
```

**Sliding Window with Direct Array Comparison (Simpler, still O(26n))**
```java
import java.util.Arrays;

class Solution {
    public boolean checkInclusion(String s1, String s2) {
        int n = s1.length();
        int m = s2.length();

        if (n > m) {
            return false;
        }

        int[] s1Count = new int[26];
        int[] windowCount = new int[26];

        for (int i = 0; i < n; i++) {
            s1Count[s1.charAt(i) - 'a']++;
            windowCount[s2.charAt(i) - 'a']++;
        }

        if (Arrays.equals(s1Count, windowCount)) {
            return true;
        }

        for (int right = n; right < m; right++) {
            windowCount[s2.charAt(right) - 'a']++;             // add new char
            windowCount[s2.charAt(right - n) - 'a']--;          // remove old char

            if (Arrays.equals(s1Count, windowCount)) {
                return true;
            }
        }

        return false;
    }
}
```

**Brute Force (for comparison)**
```java
import java.util.Arrays;

class Solution {
    public boolean checkInclusion(String s1, String s2) {
        int n = s1.length();
        int m = s2.length();
        char[] sortedS1 = s1.toCharArray();
        Arrays.sort(sortedS1);
        String target = new String(sortedS1);

        for (int i = 0; i + n <= m; i++) {
            char[] sub = s2.substring(i, i + n).toCharArray();
            Arrays.sort(sub);
            if (new String(sub).equals(target)) {
                return true;
            }
        }

        return false;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n + m)
- Building the initial frequency arrays takes O(n)
- Sliding the window across the rest of `s2` takes O(m - n) steps, each O(1) with the incremental `matches` counter (or O(26) with direct array comparison, which is still effectively O(1) since 26 is constant)
- Overall: O(n + m), where n = `s1.length()` and m = `s2.length()`
- (The brute-force approach is O(m · n log n) due to sorting each window)

**Space Complexity:** O(1)
- The frequency arrays are fixed size 26 (bounded by the lowercase English alphabet), independent of input length

---

## Additional Notes

- **Edge Cases:**
  - `s1.length() > s2.length()`: immediately `false`, no window can fit
  - `s1` equals `s2`: `true` (a string is trivially a permutation of itself)
  - `s1` is a single character: reduces to checking if that character exists anywhere in `s2`
  - Repeated characters in `s1` (e.g., `s1 = "aab"`): frequency-array comparison naturally handles duplicates correctly, unlike a plain character-set comparison would

- **Common Mistakes:**
  - Using a `HashSet` of characters instead of frequency counts — fails to account for character *counts* (e.g., `"aab"` and `"abb"` have the same character set but are not permutations of each other)
  - Forgetting the `n > m` guard, which could cause an `IndexOutOfBoundsException` when building the initial window
  - In the incremental `matches` version, updating `windowCount` before checking equality (or checking equality before updating), rather than the check-update-check pattern needed to correctly track transitions in/out of a matched state
  - Re-sorting or re-counting the entire window from scratch on every slide instead of incrementally updating counts — correct but unnecessarily slow (O(26n) vs O(n) with the incremental counter, though both pass within constraints here)

- **Visualization:**
  ```
  s1 = "ab", s2 = "eidbaooo"

  s1Count: a=1, b=1

  Initial window s2[0..1] = "ei": windowCount: e=1, i=1  → matches=24 (not 26)
  Slide to s2[1..2] = "id": windowCount: i=1, d=1        → no match
  Slide to s2[2..3] = "db": windowCount: d=1, b=1        → no match
  Slide to s2[3..4] = "ba": windowCount: b=1, a=1        → matches all 26 letters! return true
  ```

- **Alternative Approaches:**
  - Direct array comparison each slide (shown above) — simpler to write and reason about, at the (negligible, constant-factor) cost of comparing 26 elements per slide instead of O(1)
  - Sorting-based brute force — conceptually simple but far too slow for the given constraints (O(m · n log n))

- **Similar Problems:**
  - Find All Anagrams in a String (nearly identical — same fixed-size window/frequency-array technique, but collect all matching start indices instead of returning a boolean)
  - Minimum Window Substring (variable-size window version of matching character frequencies)
  - Longest Substring Without Repeating Characters

- **Follow-up:**
  - What if you needed to return all starting indices where a permutation of `s1` occurs in `s2`, not just whether one exists? (Same algorithm, just collect `right - n + 1` into a result list every time `matches == 26` instead of returning immediately — this is exactly "Find All Anagrams in a String")
  - What if the alphabet were Unicode instead of just lowercase English letters? (Replace the fixed `int[26]` with a `HashMap<Character, Integer>` and track `matches` against the map's key count)
