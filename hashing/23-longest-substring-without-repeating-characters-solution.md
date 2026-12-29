# Longest Substring Without Repeating Characters

## Problem Description

Given a string `s`, find the length of the longest substring without repeating characters.

**Constraints:**
- `0 <= s.length <= 5 * 10^4`
- `s` consists of English letters, digits, symbols, and spaces.

---

## Examples

### Example 1:
```
Input: s = "abcabcbb"
Output: 3
Explanation: The answer is "abc", with the length of 3.
```

### Example 2:
```
Input: s = "bbbbb"
Output: 1
Explanation: The answer is "b", with the length of 1.
```

### Example 3:
```
Input: s = "pwwkew"
Output: 3
Explanation: The answer is "wke", with the length of 3.
Notice that the answer must be a substring, "pwke" is a subsequence and not a substring.
```

---

## Approach/Intuition

This is the canonical **sliding window + hashmap** problem. We want the longest *contiguous* run of characters with no duplicates, and we need to find it in a single pass rather than checking every possible substring.

**Key Insight:** Maintain a window `[left, right]` that always represents a substring with no repeating characters. As we extend `right` one character at a time, if the new character `s[right]` has been seen *before* **and its previous occurrence lies within the current window**, we must shrink the window by moving `left` forward — specifically to just past that previous occurrence — so the window no longer contains a duplicate. At every step, the window `[left, right]` is a valid (duplicate-free) substring, so we track its length and keep the maximum seen.

**Why a hashmap and not just a hashset?** A `HashMap<Character, Integer>` storing "last seen index" of each character lets us jump `left` directly to `lastSeenIndex + 1` in O(1) when a duplicate is found, rather than incrementally removing characters one at a time from a hashset until the duplicate is gone. This makes each character visited at most twice overall (once by `right`, at most once as a target for `left` to jump near), keeping the algorithm strictly O(n) instead of O(n) amortized with a larger constant.

**Why check "within the current window"?** A character might have been seen before, but *outside* the current window (i.e., its last occurrence is at an index less than `left`). In that case it's not actually a duplicate within our current window and we should not move `left` — only `lastSeenIndex >= left` signals a genuine in-window duplicate.

---

## Algorithm Steps

1. Initialize a `HashMap<Character, Integer>` called `lastSeen` to record the most recent index at which each character appeared.
2. Initialize `left = 0` (left edge of the sliding window) and `maxLen = 0`.
3. Iterate `right` from `0` to `n - 1`:
   - Let `c = s.charAt(right)`.
   - If `c` is in `lastSeen` **and** `lastSeen.get(c) >= left` (i.e., the duplicate is inside the current window), move `left = lastSeen.get(c) + 1` to exclude the old occurrence.
   - Update `lastSeen.put(c, right)` to record this occurrence's index.
   - Update `maxLen = max(maxLen, right - left + 1)` (current window size).
4. Return `maxLen`.

---

## Java Solution

**Sliding Window with HashMap (Last-Seen Index, Optimal Jump)**
```java
class Solution {
    public int lengthOfLongestSubstring(String s) {
        // Maps character -> the most recent index at which it was seen
        Map<Character, Integer> lastSeen = new HashMap<>();

        int left = 0;    // left boundary of the current no-repeat window
        int maxLen = 0;

        for (int right = 0; right < s.length(); right++) {
            char c = s.charAt(right);

            // If c was seen before AND that occurrence is inside our current window,
            // jump the window's left edge past that previous occurrence.
            if (lastSeen.containsKey(c) && lastSeen.get(c) >= left) {
                left = lastSeen.get(c) + 1;
            }

            lastSeen.put(c, right); // record/update this character's latest index

            // Window [left, right] is guaranteed duplicate-free here
            maxLen = Math.max(maxLen, right - left + 1);
        }

        return maxLen;
    }
}
```

**Sliding Window with HashSet (Shrink One Step at a Time)**
```java
class Solution {
    public int lengthOfLongestSubstring(String s) {
        Set<Character> window = new HashSet<>();
        int left = 0;
        int maxLen = 0;

        for (int right = 0; right < s.length(); right++) {
            char c = s.charAt(right);

            // Shrink from the left until the duplicate is removed from the window
            while (window.contains(c)) {
                window.remove(s.charAt(left));
                left++;
            }

            window.add(c);
            maxLen = Math.max(maxLen, right - left + 1);
        }

        return maxLen;
    }
}
```

**Array-Based (Fixed 128/256-size ASCII Table Instead of HashMap)**
```java
class Solution {
    public int lengthOfLongestSubstring(String s) {
        // For extended ASCII, size 256 covers all byte values
        int[] lastSeen = new int[256];
        Arrays.fill(lastSeen, -1);

        int left = 0;
        int maxLen = 0;

        for (int right = 0; right < s.length(); right++) {
            char c = s.charAt(right);

            if (lastSeen[c] >= left) {
                left = lastSeen[c] + 1;
            }

            lastSeen[c] = right;
            maxLen = Math.max(maxLen, right - left + 1);
        }

        return maxLen;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Each character is visited by the `right` pointer exactly once, and `left` only ever moves forward (never backward), so both pointers together traverse the string at most `O(n)` total steps combined. Hashmap operations are O(1) average.

**Space Complexity:** O(min(n, m))
- Where `m` is the size of the character set (alphabet). The hashmap/array stores at most one entry per distinct character seen, bounded by both the string length `n` and the alphabet size `m`. For the array-based version with a fixed-size ASCII table, space is O(1) (constant 256 entries) regardless of `n`.

---

## Additional Notes

- **Edge Cases:**
  - Empty string (`s = ""`) — loop never executes, `maxLen` stays `0`.
  - All identical characters (e.g., `"bbbbb"`) — window repeatedly shrinks to length 1.
  - All unique characters (e.g., `"abcdef"`) — window never shrinks, `maxLen` ends up as `s.length()`.
  - Single character string — `maxLen = 1`.
  - Wide character sets (Unicode symbols, digits, spaces) — HashMap-based solution handles any `char` value; the fixed-array optimization needs a large enough array (or a HashMap fallback) if characters exceed the assumed range.

- **Common Mistakes:**
  - Forgetting the `lastSeen.get(c) >= left` check and unconditionally jumping `left` whenever `c` has ever been seen — this can incorrectly move `left` *backward* if the previous occurrence was already outside (before) the current window, corrupting the window's validity.
  - Using a HashSet and forgetting to remove characters from the window when shrinking `left`, causing `contains()` checks to behave incorrectly for future iterations.
  - Off-by-one errors in window length calculation — remember it's `right - left + 1`, not `right - left`.
  - Recomputing "does this substring have duplicates" from scratch for every window (O(n) per check), producing an O(n^2) or O(n^3) solution instead of the linear sliding-window approach.

- **Alternative Approaches:**
  - **Brute force:** Check every substring `s[i..j]` for uniqueness using a HashSet, giving O(n^3) time (O(n^2) substrings, O(n) to verify each) — useful only as a correctness baseline.
  - **Fixed-size array instead of HashMap:** When the character set is known and small (e.g., ASCII), using an `int[128]` or `int[256]` array as the "last seen index" table avoids hashmap overhead and boxing, offering a meaningful constant-factor speedup.

- **Similar Problems:**
  - Longest Substring with At Most Two Distinct Characters
  - Longest Substring with At Most K Distinct Characters
  - Minimum Window Substring
  - Permutation in String
  - Longest Repeating Character Replacement

- **Follow-up:**
  - Can you return the actual substring, not just its length? (Track the best `left`/`right` pair alongside `maxLen` and slice `s` at the end.)
  - What if you needed the longest substring with at most `k` repeating characters allowed? (Generalizes to a frequency-count sliding window instead of a strict "no duplicates" rule.)
