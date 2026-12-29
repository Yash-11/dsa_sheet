# First Unique Character in a String

## Problem Description

Given a string `s`, find the first non-repeating character in it and return its index. If it does not exist, return `-1`.

**Constraints:**
- 1 <= s.length <= 10^5
- `s` consists of only lowercase English letters

---

## Examples

### Example 1:
```
Input: s = "leetcode"
Output: 0
Explanation: 'l' appears only once and is the first such character.
```

### Example 2:
```
Input: s = "loveleetcode"
Output: 2
Explanation: 'v' at index 2 is the first character that doesn't repeat.
```

### Example 3:
```
Input: s = "aabb"
Output: -1
Explanation: Every character repeats.
```

---

## Approach/Intuition

- Count the frequency of every character in one pass using a fixed-size array (26 lowercase letters).
- In a second pass, scan the string left to right and return the index of the first character whose frequency is exactly 1.

**Key Insight:** Two linear passes (count, then find) keep this at O(n) time while avoiding the O(n²) cost of repeatedly scanning for duplicates of each character.

---

## Algorithm Steps

1. Create an `int[26]` frequency array.
2. First pass: for each character in `s`, increment its count.
3. Second pass: iterate `s` again, and return the index `i` where `count[s[i] - 'a'] == 1`.
4. If no such character is found, return `-1`.

---

## Java Solution

```java
class Solution {
    public int firstUniqChar(String s) {
        int[] count = new int[26];

        // First pass: count frequency of each character
        for (char c : s.toCharArray()) {
            count[c - 'a']++;
        }

        // Second pass: find first character with frequency 1
        for (int i = 0; i < s.length(); i++) {
            if (count[s.charAt(i) - 'a'] == 1) {
                return i;
            }
        }

        return -1;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Two linear passes over the string of length n; each is O(n), so total is O(n).

**Space Complexity:** O(1)
- Fixed-size array of 26 counters regardless of input size.

---

## Additional Notes

- **Edge Cases:**
  - Single character string (always returns index 0).
  - All characters repeat (returns -1).
  - All characters are unique (returns 0, since the first character qualifies).
- **Common Mistakes:**
  - Using a `HashMap` and relying on iteration order to find the "first" unique character — Java's `HashMap` does not guarantee insertion order, so this can give wrong results unless a `LinkedHashMap` is used.
  - Forgetting the second pass and trying to track "first unique" during the counting pass itself (impossible without knowing final counts first).
- **Alternative Approaches:**
  - Use a `LinkedHashMap<Character, Integer>` to preserve insertion order while counting, then iterate it to find the first entry with count 1.
