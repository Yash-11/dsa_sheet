# Longest Repeating Character Replacement

## Problem Description

Given a string `s` consisting of uppercase English letters and an integer `k`, you can choose any character of the string and change it to any other uppercase English letter, at most `k` times. Return the length of the longest substring containing the same letter you can get after performing the above operations.

**Constraints:**
- 1 <= s.length <= 10^5
- `s` consists of only uppercase English letters
- 0 <= k <= s.length

---

## Examples

### Example 1:
```
Input: s = "ABAB", k = 2
Output: 4
Explanation: Replace the two 'A's with 'B's (or vice versa) to get "BBBB" or "AAAA".
```

### Example 2:
```
Input: s = "AABABBA", k = 1
Output: 4
Explanation: Take the window "AABA" (indices 0-3). It has three 'A's and one 'B'.
Replacing that single 'B' with 'A' gives "AAAA", a substring of length 4.
```

---

## Approach/Intuition

- Use a **sliding window** `[left, right]` and track the frequency of each character within the window.
- The number of characters that need replacing to make the whole window a single repeated letter is `windowLength - maxFrequencyInWindow` (replace everything except the most frequent character).
- If this value exceeds `k`, shrink the window from the left.
- Track the maximum valid window size seen.

**Key Insight:** We don't need to shrink `maxFrequency` when the window shrinks — even a "stale" (overestimated) `maxFrequency` value never causes the window to grow incorrectly, because the window only grows when we've found a strictly better `maxFrequency`. This lets the window size be monotonically non-decreasing, giving an O(n) solution instead of O(26n).

---

## Algorithm Steps

1. Create an `int[26]` array `count` to track character frequencies in the window.
2. Initialize `left = 0`, `maxFrequency = 0`, `maxLength = 0`.
3. For `right` from 0 to n-1:
   - Increment `count[s[right] - 'A']`.
   - Update `maxFrequency = max(maxFrequency, count[s[right] - 'A'])`.
   - If `(right - left + 1) - maxFrequency > k`, shrink the window: decrement `count[s[left] - 'A']`, increment `left`.
   - Update `maxLength = max(maxLength, right - left + 1)`.
4. Return `maxLength`.

---

## Java Solution

```java
class Solution {
    public int characterReplacement(String s, int k) {
        int[] count = new int[26];
        int left = 0;
        int maxFrequency = 0;
        int maxLength = 0;

        for (int right = 0; right < s.length(); right++) {
            count[s.charAt(right) - 'A']++;
            maxFrequency = Math.max(maxFrequency, count[s.charAt(right) - 'A']);

            // If replacements needed exceed k, shrink window from the left
            if ((right - left + 1) - maxFrequency > k) {
                count[s.charAt(left) - 'A']--;
                left++;
            }

            maxLength = Math.max(maxLength, right - left + 1);
        }

        return maxLength;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Each character is added to the window once and removed at most once; `maxFrequency` updates are O(1).

**Space Complexity:** O(1)
- Fixed-size array of 26 counters (uppercase English letters only).

---

## Additional Notes

- **Edge Cases:**
  - `k = 0` (no replacements allowed; answer is the longest run of a single repeated character).
  - `k >= s.length()` (the whole string can be made uniform; answer is `s.length()`).
  - String with all identical characters.
- **Common Mistakes:**
  - Trying to accurately recompute `maxFrequency` after shrinking the window (unnecessary — the window size never decreases below its previous maximum because of how the algorithm is structured).
  - Off-by-one errors in the window size formula `right - left + 1`.
- **Alternative Approaches:**
  - A stricter sliding window that actually shrinks and recomputes `maxFrequency` exactly whenever a shrink happens — still O(n) amortized but more complex and unnecessary.
