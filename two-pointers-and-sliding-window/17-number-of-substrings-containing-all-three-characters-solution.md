# Number of Substrings Containing All Three Characters

## Problem Description

Given a string `s` consisting only of characters **a**, **b**, and **c**, return the **number of substrings** containing **at least** one occurrence of all these characters **a**, **b**, and **c**.

**Constraints:**
- 3 <= s.length <= 5 x 10^4
- `s` only consists of `a`, `b`, or `c` characters

---

## Examples

### Example 1:
```
Input: s = "abcabc"
Output: 10
Explanation: The substrings containing at least one occurrence of the characters a, b and c are
"abc", "abca", "abcab", "abcabc", "bca", "bcab", "bcabc", "cab", "cabc" and "abc" (again).
```

### Example 2:
```
Input: s = "aaacb"
Output: 3
Explanation: The substrings containing at least one occurrence of the characters a, b and c are
"aaacb", "aacb" and "acb".
```

### Example 3:
```
Input: s = "abc"
Output: 1
Explanation: The only substring is "abc" itself, and it contains all three characters.
```

---

## Approach/Intuition

The naive approach checks every one of the O(n²) substrings and verifies each one contains all three characters in O(n) — O(n³) total, far too slow for n up to 5×10^4.

**Key Insight — Count "ending at each position" instead of enumerating start/end pairs directly:**

For a fixed right endpoint `right`, imagine sliding the left endpoint. As `left` decreases from `right` toward `0`, the substring `s[left..right]` only ever **gains** characters — it never loses any. So there is some threshold index: once `left` is small enough that `s[left..right]` contains all of a, b, and c, every smaller `left` (all the way down to `0`) *also* keeps the substring valid (a superset of characters is still a superset).

This means: for each `right`, if we can find the **largest** `left` such that `s[left..right]` still contains all three characters, then **every** `left' <= left` also works — contributing `left + 1` valid substrings ending at `right` (choices `0, 1, ..., left`).

**The "last seen index" trick:** To find that threshold `left` in O(1) per position, just track the most recent index at which each of `a`, `b`, and `c` was seen as we scan `right` forward: `lastA`, `lastB`, `lastC`. If all three have appeared at least once by position `right`, then the earliest point where the window `[x, right]` still contains all three characters is `x = min(lastA, lastB, lastC)` — because moving `x` one step past that minimum would drop the character that occurs there. So the count of valid substrings ending at `right` is exactly `min(lastA, lastB, lastC) + 1` (the `+1` converts a 0-indexed position into a count of valid starting positions `0` through that index).

Summing this quantity over every `right` from `0` to `n-1` gives the total count in a single O(n) pass, no explicit shrinking window required.

**Why this differs from the "exactly k" atMost(k) − atMost(k−1) trick:** That trick (used in Count Number of Nice Subarrays) counts subarrays satisfying an *exact count* of some property. Here we want "at least one of each of 3 fixed characters," which has no notion of counting up to a threshold and subtracting — it's naturally an "extend to the left as far as possible" counting problem, which the last-seen-index trick captures directly and more simply.

---

## Algorithm Steps

1. Initialize `lastA = lastB = lastC = -1` (no character seen yet) and `count = 0`
2. Iterate `right` from `0` to `s.length() - 1`:
   - Update `lastA`, `lastB`, or `lastC` to `right`, depending on `s.charAt(right)`
   - If all three of `lastA`, `lastB`, `lastC` are `>= 0` (all characters seen at least once so far):
     - Add `min(lastA, lastB, lastC) + 1` to `count`
   - (If any of the three hasn't been seen yet, no substring ending at `right` can contain all three, so contribute 0)
3. Return `count`

---

## Java Solution

**Last-Seen-Index Trick (Optimal)**
```java
class Solution {
    public int numberOfSubstrings(String s) {
        // Track the most recent index where each character was seen
        int lastA = -1, lastB = -1, lastC = -1;
        int count = 0;

        for (int right = 0; right < s.length(); right++) {
            char c = s.charAt(right);
            if (c == 'a') {
                lastA = right;
            } else if (c == 'b') {
                lastB = right;
            } else { // c == 'c'
                lastC = right;
            }

            // Only count if all three characters have appeared at least once
            if (lastA >= 0 && lastB >= 0 && lastC >= 0) {
                // The smallest of the three "last seen" indices is the furthest
                // left we can push the window's start and still contain all 3
                int minLast = Math.min(lastA, Math.min(lastB, lastC));
                count += minLast + 1; // starting positions 0..minLast are all valid
            }
        }

        return count;
    }
}
```

**Sliding Window with Frequency Counts (Alternative, same idea explicitly)**
```java
class Solution {
    public int numberOfSubstrings(String s) {
        int[] freq = new int[3]; // counts of 'a', 'b', 'c' in current window [left, right]
        int left = 0;
        int count = 0;

        for (int right = 0; right < s.length(); right++) {
            freq[s.charAt(right) - 'a']++;

            // Shrink from the left while the window still has all 3 characters
            // (shrinking further would drop below 1 occurrence of some char)
            while (freq[0] > 0 && freq[1] > 0 && freq[2] > 0) {
                freq[s.charAt(left) - 'a']--;
                left++;
            }

            // After the loop, [left-1, right] is the smallest valid window ending
            // at right (or the window never became valid, in which case left == 0
            // contributes nothing extra). All starts in [0, left-1] are valid.
            count += left;
        }

        return count;
    }
}
```

**Brute Force (for comparison)**
```java
class Solution {
    public int numberOfSubstrings(String s) {
        int n = s.length();
        int count = 0;

        for (int i = 0; i < n; i++) {
            boolean[] seen = new boolean[3];
            for (int j = i; j < n; j++) {
                seen[s.charAt(j) - 'a'] = true;
                if (seen[0] && seen[1] && seen[2]) {
                    count++; // every substring from here to the end of the string
                             // starting at i and ending anywhere >= j also counts,
                             // but simplest brute force just counts this one and continues
                }
            }
        }

        return count;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Both optimal solutions make a single pass over the string, doing O(1) work per character
- The frequency-count variant has a nested `while`, but `left` only ever advances forward across the whole run, so total movement is bounded by O(n)

**Space Complexity:** O(1)
- Only a few integer variables (`lastA`, `lastB`, `lastC` or a fixed-size `int[3]`) are used, independent of string length

---

## Additional Notes

- **Edge Cases:**
  - String of length exactly 3 that is a permutation of "abc" (e.g., `"abc"`, `"cab"`): answer is `1`
  - String where one character never appears — not possible per constraints (`s` only consists of a/b/c and length >= 3, but a test could still have e.g. only 'a' and 'b'): in that case `count` stays `0` since one of `lastA/lastB/lastC` never becomes `>= 0`
  - Long runs of a single repeated character before the others appear

- **Common Mistakes:**
  - Trying to enumerate all substrings directly (O(n²) or O(n³)) — will TLE on the upper constraint of 5×10^4
  - Forgetting the `+1` when converting the minimum last-seen index into a count of valid starting positions
  - In the frequency-count variant, adding `right - left + 1` (window length) instead of `left` (number of valid starts) — this is a subtle but critical difference from "longest substring" style problems

- **Visualization:**
  ```
  s = "abcabc"     indices: 0=a 1=b 2=c 3=a 4=b 5=c

  right=0 'a': lastA=0                     not all seen yet → +0
  right=1 'b': lastB=1                     not all seen yet → +0
  right=2 'c': lastC=2  all seen! min(0,1,2)=0 → count += 1   (count=1)
  right=3 'a': lastA=3  min(3,1,2)=1       → count += 2       (count=3)
  right=4 'b': lastB=4  min(3,4,2)=2       → count += 3       (count=6)
  right=5 'c': lastC=5  min(3,4,5)=3       → count += 4       (count=10)

  Final count = 10 ✓ matches Example 1
  ```

- **Alternative Approaches:**
  - Sliding window with a 3-element frequency array (shown above) — conceptually identical, useful when the "at least one of each" condition generalizes to "at least one of each of K distinct characters" via a `HashMap<Character, Integer>` and tracking how many distinct required characters currently have count > 0
  - Prefix-sum-like accumulation for each right endpoint is the general technique for "count substrings ending at each position satisfying a monotonic-extend condition"

- **Similar Problems:**
  - Count Number of Nice Subarrays (exactly-k technique)
  - Subarrays with K Different Integers (exactly-k technique)
  - Minimum Window Substring
  - Longest Substring Without Repeating Characters

- **Follow-up:**
  - What if the alphabet were larger (say, all of a-z) and we needed at least one of every character present in some target set? (Generalize `lastA/lastB/lastC` to a `HashMap<Character, Integer>` of last-seen indices, and track how many of the target characters currently have a non-negative last-seen index)
  - What if we wanted the count of substrings containing **exactly** one occurrence of each of a, b, c (not "at least")? (A materially different, harder counting problem)
