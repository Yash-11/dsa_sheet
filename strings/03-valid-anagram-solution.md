# Valid Anagram

## Problem Description

Given two strings `s` and `t`, return `true` if `t` is an anagram of `s`, and `false` otherwise. An anagram is a word formed by rearranging the letters of another, using all the original letters exactly once.

**Constraints:**
- 1 <= s.length, t.length <= 5 * 10^4
- `s` and `t` consist of lowercase English letters

---

## Examples

### Example 1:
```
Input: s = "anagram", t = "nagaram"
Output: true
Explanation: Both strings contain the same letters with the same frequencies.
```

### Example 2:
```
Input: s = "rat", t = "car"
Output: false
Explanation: The letter frequencies differ.
```

---

## Approach/Intuition

**Brute Force:** Sort both strings and compare — O(n log n) time.

**Optimal Approach (Frequency Count):**
- If lengths differ, they can't be anagrams.
- Use a fixed-size array of 26 counters (for lowercase letters).
- Increment the counter for each character in `s`, decrement for each character in `t`.
- If all counters end at zero, the strings are anagrams.

**Key Insight:** Since the alphabet is fixed and small, counting frequencies avoids the O(n log n) cost of sorting.

---

## Algorithm Steps

1. If `s.length() != t.length()`, return `false`.
2. Create an `int[26]` array `count` initialized to zero.
3. For each index `i`, increment `count[s.charAt(i) - 'a']` and decrement `count[t.charAt(i) - 'a']`.
4. After processing both strings, check if every value in `count` is zero.
5. If yes, return `true`; otherwise return `false`.

---

## Java Solution

```java
class Solution {
    public boolean isAnagram(String s, String t) {
        if (s.length() != t.length()) {
            return false;
        }

        int[] count = new int[26];

        for (int i = 0; i < s.length(); i++) {
            count[s.charAt(i) - 'a']++;
            count[t.charAt(i) - 'a']--;
        }

        // If s and t are anagrams, all counts should be zero
        for (int c : count) {
            if (c != 0) {
                return false;
            }
        }

        return true;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Single pass through both strings of length n, plus a constant 26-element scan.

**Space Complexity:** O(1)
- Fixed-size array of 26 integers regardless of input size.

---

## Additional Notes

- **Edge Cases:**
  - Strings of different lengths (return `false` immediately).
  - Strings with all identical characters.
- **Common Mistakes:**
  - Forgetting the early length check, causing index-out-of-bounds issues in some variants.
  - Using a `HashMap<Character, Integer>` when a simple array is faster for lowercase-only inputs.
- **Alternative Approaches:**
  - Sort both strings and compare character by character — O(n log n) time, O(1) or O(n) space depending on sort implementation.
  - Use a `HashMap` for the general Unicode case (when characters aren't limited to lowercase English letters).
