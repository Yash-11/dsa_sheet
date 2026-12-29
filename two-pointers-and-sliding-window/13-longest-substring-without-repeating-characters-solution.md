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
Explanation: The answer is "abc", with the length of 3
```

### Example 2:
```
Input: s = "bbbbb"
Output: 1
Explanation: The answer is "b", with the length of 1
```

### Example 3:
```
Input: s = "pwwkew"
Output: 3
Explanation: The answer is "wke", with the length of 3
Notice that the answer must be a substring, "pwke" is a subsequence and not a substring
```

---

## Approach/Intuition

**Brute force** would check every possible substring for uniqueness, giving O(n^3) (or O(n^2) with a smarter check), which is too slow for large strings.

**Key Insight:** We can use a **variable-size sliding window** defined by two pointers, `left` and `right`, that always represents a substring with **no repeating characters**. We expand the window by moving `right` forward, and whenever we encounter a character that's already inside the current window, we shrink the window from the left just enough to eliminate the duplicate — not necessarily all the way, just up to (and past) the previous occurrence of that character.

To do this efficiently, we track the **last seen index** of each character using a hashmap (or a fixed-size array of length 128/256 for ASCII). This lets us jump `left` directly to `max(left, lastSeen[char] + 1)` instead of shrinking one step at a time, in O(1) per step.

**Why sliding window works here:** The substring's validity ("no repeating characters") is a property that's easy to maintain incrementally — adding a character can only break the property if it's a duplicate of something already in the window, and we can fix that by moving `left` past the previous occurrence. Since `right` and `left` both only move forward (never backward), the entire scan is O(n).

---

## Algorithm Steps

1. Initialize `left = 0`, `maxLength = 0`, and a hashmap `lastSeen` mapping each character to its most recent index
2. Iterate `right` from `0` to `s.length() - 1`:
   - Let `c = s.charAt(right)`
   - If `c` is in `lastSeen` **and** its last seen index is `>= left` (i.e., it's inside the current window), move `left` to `lastSeen.get(c) + 1` (skip past the duplicate)
   - Update `lastSeen.put(c, right)`
   - Update `maxLength = Math.max(maxLength, right - left + 1)`
3. Return `maxLength`

---

## Java Solution

**Sliding Window with HashMap - O(n)**
```java
class Solution {
    public int lengthOfLongestSubstring(String s) {
        Map<Character, Integer> lastSeen = new HashMap<>();  // char -> most recent index
        int left = 0;
        int maxLength = 0;

        for (int right = 0; right < s.length(); right++) {
            char c = s.charAt(right);

            // If c was seen before AND that occurrence is within the current window,
            // shrink the window by jumping left past the duplicate
            if (lastSeen.containsKey(c) && lastSeen.get(c) >= left) {
                left = lastSeen.get(c) + 1;
            }

            lastSeen.put(c, right);  // record/update the last seen index of c
            maxLength = Math.max(maxLength, right - left + 1);
        }

        return maxLength;
    }
}
```

**Optimized: Sliding Window with Fixed-Size Array (ASCII)**
```java
class Solution {
    public int lengthOfLongestSubstring(String s) {
        int[] lastSeen = new int[128];  // ASCII character set, initialized to 0
        Arrays.fill(lastSeen, -1);       // -1 means "not seen yet"

        int left = 0;
        int maxLength = 0;

        for (int right = 0; right < s.length(); right++) {
            char c = s.charAt(right);

            if (lastSeen[c] >= left) {
                left = lastSeen[c] + 1;
            }

            lastSeen[c] = right;
            maxLength = Math.max(maxLength, right - left + 1);
        }

        return maxLength;
    }
}
```

**Brute Force (for comparison, not optimal)**
```java
class Solution {
    public int lengthOfLongestSubstring(String s) {
        int n = s.length();
        int maxLength = 0;

        for (int i = 0; i < n; i++) {
            Set<Character> seen = new HashSet<>();
            for (int j = i; j < n; j++) {
                if (seen.contains(s.charAt(j))) {
                    break;  // duplicate found, this substring can't extend further
                }
                seen.add(s.charAt(j));
                maxLength = Math.max(maxLength, j - i + 1);
            }
        }

        return maxLength;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Sliding window: each character is visited by `right` exactly once, and `left` only ever moves forward, so total pointer movement is bounded by O(n)
- Brute force: O(n^2) in practice (with early break), O(n^3) without it, since it re-examines substrings from scratch

**Space Complexity:** O(min(n, m))
- Where `m` is the size of the character set (e.g., 128 for ASCII, 26 for lowercase letters)
- The hashmap/array stores at most one entry per distinct character encountered

---

## Additional Notes

- **Edge Cases:**
  - Empty string: answer is `0`
  - String with all identical characters (e.g., `"bbbbb"`): answer is `1`
  - String with all unique characters: answer is the full string length
  - Single character string: answer is `1`

- **Common Mistakes:**
  - Forgetting the `lastSeen.get(c) >= left` check — without it, `left` could incorrectly jump *backward* if a character's last occurrence was before the current window started, corrupting the window
  - Using a `Set` and shrinking the window one character at a time from the left (correct but less efficient — technically still O(n) amortized since each character is added/removed from the set at most once, but the hashmap "jump" approach is simpler and avoids an inner while loop)
  - Off-by-one when computing window length: should be `right - left + 1`, not `right - left`
  - Not resetting/updating `lastSeen` properly, leading to stale index comparisons

- **Visualization:**
  ```
  s = "abcabcbb"

  right=0 ('a'): not seen -> lastSeen={a:0}, left=0, maxLength=1
  right=1 ('b'): not seen -> lastSeen={a:0,b:1}, left=0, maxLength=2
  right=2 ('c'): not seen -> lastSeen={a:0,b:1,c:2}, left=0, maxLength=3
  right=3 ('a'): seen at 0, 0>=left(0) -> left=1
                 lastSeen={a:3,b:1,c:2}, maxLength=max(3, 3-1+1=3)=3
  right=4 ('b'): seen at 1, 1>=left(1) -> left=2
                 lastSeen={a:3,b:4,c:2}, maxLength=max(3, 4-2+1=3)=3
  right=5 ('c'): seen at 2, 2>=left(2) -> left=3
                 lastSeen={a:3,b:4,c:5}, maxLength=max(3, 5-3+1=3)=3
  right=6 ('b'): seen at 4, 4>=left(3) -> left=5
                 lastSeen={a:3,b:6,c:5}, maxLength=max(3, 6-5+1=2)=3
  right=7 ('b'): seen at 6, 6>=left(5) -> left=7
                 lastSeen={a:3,b:7,c:5}, maxLength=max(3, 7-7+1=1)=3

  Result: 3
  ```

- **Alternative Approaches:**
  - Sliding window with `Set<Character>` and one-step shrinking from the left: conceptually simpler but does more pointer movement in the worst case (still amortized O(n))
  - Fixed-size array instead of HashMap: faster in practice for known character sets (ASCII/lowercase letters) due to O(1) array access without hashing overhead

- **Similar Problems:**
  - Longest Substring with At Most Two Distinct Characters
  - Longest Substring with At Most K Distinct Characters
  - Minimum Window Substring
  - Find All Anagrams in a String

- **Follow-up:**
  - What if you needed to return the actual substring, not just its length? (Track `left`/`right` at the point `maxLength` is updated)
  - What if the string were a stream (characters arriving one at a time)? (The sliding window approach adapts naturally since it only needs the current window state)
