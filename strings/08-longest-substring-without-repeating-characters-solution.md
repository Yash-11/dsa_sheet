# Longest Substring Without Repeating Characters

## Problem Description

Given a string `s`, find the length of the longest substring without repeating characters.

**Constraints:**
- 0 <= s.length <= 5 * 10^4
- `s` consists of English letters, digits, symbols, and spaces

---

## Examples

### Example 1:
```
Input: s = "abcabcbb"
Output: 3
Explanation: The answer is "abc", with length 3.
```

### Example 2:
```
Input: s = "bbbbb"
Output: 1
Explanation: The answer is "b", with length 1.
```

### Example 3:
```
Input: s = "pwwkew"
Output: 3
Explanation: The answer is "wke", with length 3. Note "pwke" is a subsequence, not a substring.
```

---

## Approach/Intuition

**Brute Force:** Check every substring for uniqueness — O(n³) time.

**Optimal Approach (Sliding Window):**
- Maintain a window `[left, right]` that always contains unique characters.
- Use a hash map to store the most recent index of each character seen.
- As `right` expands, if the character at `right` was seen before **within the current window**, jump `left` to just past its previous occurrence.
- Track the maximum window size (`right - left + 1`) at each step.

**Key Insight:** Instead of shrinking the window one character at a time when a duplicate is found, jump `left` directly to `previousIndex + 1`, making the algorithm strictly O(n).

---

## Algorithm Steps

1. Create a hash map `lastSeen` to store character → most recent index.
2. Initialize `left = 0` and `maxLength = 0`.
3. For `right` from 0 to n-1:
   - Let `c = s[right]`.
   - If `c` is in `lastSeen` and `lastSeen[c] >= left`, move `left = lastSeen[c] + 1`.
   - Update `lastSeen[c] = right`.
   - Update `maxLength = max(maxLength, right - left + 1)`.
4. Return `maxLength`.

---

## Java Solution

```java
class Solution {
    public int lengthOfLongestSubstring(String s) {
        Map<Character, Integer> lastSeen = new HashMap<>();
        int left = 0;
        int maxLength = 0;

        for (int right = 0; right < s.length(); right++) {
            char c = s.charAt(right);

            // If character was seen inside the current window, shrink window
            if (lastSeen.containsKey(c) && lastSeen.get(c) >= left) {
                left = lastSeen.get(c) + 1;
            }

            lastSeen.put(c, right);
            maxLength = Math.max(maxLength, right - left + 1);
        }

        return maxLength;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Each character is visited at most twice (once by `right`, once when `left` jumps past it).

**Space Complexity:** O(min(n, m))
- Where `m` is the size of the character set; the hash map stores at most one entry per distinct character.

---

## Additional Notes

- **Edge Cases:**
  - Empty string (`maxLength` stays 0).
  - String with all identical characters (answer is 1).
  - String with all unique characters (answer is the whole length).
- **Common Mistakes:**
  - Forgetting the `lastSeen.get(c) >= left` check, which can incorrectly move `left` backward using a stale index from outside the current window.
  - Using O(n) space unnecessarily with a `Set` and manually shrinking one step at a time (still correct, but slightly less efficient than the direct jump).
- **Alternative Approaches:**
  - Sliding window with a boolean/int array of size 128 (ASCII) instead of a `HashMap`, for a small constant-factor speedup.
