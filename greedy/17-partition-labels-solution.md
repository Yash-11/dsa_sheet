# Partition Labels

## Problem Description

You are given a string `s`. We want to partition the string into as many parts as possible so that each letter appears in at most one part.

Note that the partition is done so that after concatenating all the parts in order, the resultant string should be `s`.

Return a list of integers representing the size of these parts.

**Constraints:**
- 1 <= s.length <= 500
- `s` consists of lowercase English letters only

---

## Examples

### Example 1:
```
Input: s = "ababcbacadefegdehijhklij"
Output: [9,7,8]
Explanation: The partition is "ababcbaca", "defegde", "hijhklij".
This is a partition so that each letter appears in at most one part.
A partition like "ababcbacadefegde", "hijhklij" is incorrect, because it splits s into less parts.
```

### Example 2:
```
Input: s = "eccbbbbdec"
Output: [10]
Explanation: The letter 'e' appears at index 0 and index 9 (the last index),
so the entire string must be in one part.
```

### Example 3:
```
Input: s = "abc"
Output: [1,1,1]
Explanation: Every letter appears exactly once and never again, so each character
can be its own partition.
```

---

## Approach/Intuition

**Key Insight:** A partition boundary can only be placed at index `i` if every occurrence of every character seen so far (from the start of the current partition up to `i`) is also `<= i`. In other words, a partition can close as soon as the current window has "swallowed" the **last occurrence** of every character it contains.

**Greedy Strategy:**
1. Precompute the last index at which each character appears in `s`. This tells us, for any character, how far right a partition containing it must extend.
2. Scan through `s` while tracking the current partition's `start` and its growing `end` boundary, where `end = max(end, lastOccurrence[currentChar])`.
3. Whenever the scan pointer `i` reaches `end`, we know the current partition is "closed" — no character within it has an occurrence beyond `i`, so it's safe to cut here. Record the partition size and start a new partition.

**Why greedy works:** This is the same idea as merging intervals — treat each character's [first occurrence, last occurrence] as an interval, and merge all overlapping intervals. Extending `end` to the farthest last-occurrence and cutting the moment we "catch up" to `end` is exactly the greedy interval-merging pattern: we never close a partition early (because we always account for every character's last occurrence encountered so far), and we never wait longer than necessary (because we close the instant it becomes safe).

---

## Algorithm Steps

1. Create an array `lastIndex[26]` and fill it by scanning `s` once, storing the last seen index for each character.
2. Initialize `start = 0` and `end = 0`, plus a result list.
3. Scan `s` with index `i` from `0` to `n-1`:
   - Update `end = max(end, lastIndex[s.charAt(i) - 'a'])`.
   - If `i == end`, the current partition is complete:
     - Add `end - start + 1` to the result.
     - Set `start = i + 1` to begin the next partition.
4. Return the result list (or convert to an `int[]`/`List<Integer>` as required).

---

## Java Solution

```java
class Solution {
    public List<Integer> partitionLabels(String s) {
        int n = s.length();
        int[] lastIndex = new int[26];

        // Step 1: Record the last occurrence of every character
        for (int i = 0; i < n; i++) {
            lastIndex[s.charAt(i) - 'a'] = i;
        }

        List<Integer> result = new ArrayList<>();
        int start = 0;
        int end = 0;

        // Step 2: Greedily extend the window and cut when it closes
        for (int i = 0; i < n; i++) {
            int c = s.charAt(i) - 'a';
            end = Math.max(end, lastIndex[c]);  // extend window to cover this char's last occurrence

            if (i == end) {
                // Window is closed: no char inside it appears again later
                result.add(end - start + 1);
                start = i + 1;  // start next window
            }
        }

        return result;
    }
}
```

**Alternative: interval-merging view (explicit, for intuition)**
```java
class Solution {
    public List<Integer> partitionLabels(String s) {
        int n = s.length();
        int[] first = new int[26];
        int[] last = new int[26];
        Arrays.fill(first, -1);

        for (int i = 0; i < n; i++) {
            int c = s.charAt(i) - 'a';
            if (first[c] == -1) first[c] = i;
            last[c] = i;
        }

        // Build [first, last] intervals for characters that appear, sorted by first occurrence
        List<int[]> intervals = new ArrayList<>();
        for (int c = 0; c < 26; c++) {
            if (first[c] != -1) intervals.add(new int[]{first[c], last[c]});
        }
        intervals.sort((a, b) -> a[0] - b[0]);

        // Merge overlapping intervals (same pattern as Merge Intervals problem)
        List<Integer> result = new ArrayList<>();
        int curStart = intervals.get(0)[0];
        int curEnd = intervals.get(0)[1];
        for (int i = 1; i < intervals.size(); i++) {
            int[] interval = intervals.get(i);
            if (interval[0] <= curEnd) {
                curEnd = Math.max(curEnd, interval[1]);
            } else {
                result.add(curEnd - curStart + 1);
                curStart = interval[0];
                curEnd = interval[1];
            }
        }
        result.add(curEnd - curStart + 1);
        return result;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- One pass to compute `lastIndex` for each character: O(n).
- One pass to build partitions using the greedy window: O(n).
- Total: O(n), where n is the length of `s`.

**Space Complexity:** O(1)
- `lastIndex` array has a fixed size of 26 (constant, independent of input size).
- The result list is O(k) where k is the number of partitions, but this is required output and typically not counted as extra space; the auxiliary space beyond output is O(1).

---

## Additional Notes

- **Edge Cases:**
  - Single character string, e.g., `"a"` → `[1]`.
  - All characters identical, e.g., `"aaaa"` → `[4]` (one partition).
  - No repeated characters, e.g., `"abc"` → `[1,1,1]` (every character is its own partition).
  - A character's first and last occurrence bracket the entire string (like `'e'` in Example 2), forcing one giant partition.

- **Common Mistakes:**
  - Forgetting to update `end` using `max`, which could shrink the window incorrectly if a later character has a smaller last-occurrence index.
  - Cutting a partition based only on the current character's last occurrence instead of the running `max` of all characters seen in the window — this would create invalid (too-small) partitions.
  - Off-by-one error when computing partition size (`end - start + 1`, not `end - start`).

- **Alternative Approaches:**
  - Explicit interval construction and merging (shown above) — same complexity but more verbose; useful for understanding the connection to Merge Intervals.
  - Two-pass approach using a `HashMap<Character, Integer>` instead of a fixed-size array — works but slightly slower due to hashing/boxing overhead; the array approach is optimal since the alphabet is fixed to lowercase English letters.

- **Similar Problems:**
  - Merge Intervals
  - Non-overlapping Intervals
  - Longest Substring Without Repeating Characters (same "extend window based on last-seen index" idea)

- **Follow-up:**
  - What if the string could contain Unicode characters instead of just lowercase English letters? Replace the fixed 26-size array with a `HashMap<Character, Integer>`.
  - Can you output the actual substrings instead of just their lengths? Track `start`/`end` and use `s.substring(start, end+1)` at each cut point.
