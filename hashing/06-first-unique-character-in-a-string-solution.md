# First Unique Character in a String

## Problem Description

Given a string `s`, find the **first non-repeating character** in it and return its index. If it does not exist, return `-1`.

**Constraints:**
- 1 <= s.length <= 10^5
- `s` consists of only lowercase English letters

---

## Examples

### Example 1:
```
Input: s = "leetcode"
Output: 0
Explanation: The character 'l' at index 0 is the first character that does not repeat anywhere else in the string
```

### Example 2:
```
Input: s = "loveleetcode"
Output: 2
Explanation: 'l' repeats (indices 0 and 3), 'o' repeats (indices 1 and 4), but 'v' at index 2 appears only once
```

### Example 3:
```
Input: s = "aabb"
Output: -1
Explanation: Every character ('a' and 'b') appears more than once, so there is no unique character
```

---

## Approach/Intuition

We need to find the *first* character (by index) that appears **exactly once** in the whole string. Determining "how many times does each character occur" is a classic frequency-counting task — a perfect fit for hashing.

**Key Insight:** We can't know whether a character is "unique" just by looking at it once — we need to know its *total* count across the entire string before we can decide. This naturally splits the problem into two passes:
1. **First pass:** Count the frequency of every character in the string using a `HashMap<Character, Integer>` (or, since the alphabet is fixed to lowercase letters, a simple `int[26]` array for O(1) space overhead and faster access than a general hash map).
2. **Second pass:** Walk the string *in order* again, and return the index of the first character whose total count is exactly `1`.

**Why two passes are necessary:** We can't determine uniqueness on a single left-to-right pass alone, because a character might look unique so far but repeat later (e.g., in `"loveleetcode"`, `'l'` at index 0 looks unique until we see the second `'l'` at index 3). We must know the *global* count before deciding, so we count first, then re-scan in original order to respect the "first" requirement.

---

## Algorithm Steps

1. Create an `int[26]` array `counts` (or `HashMap<Character, Integer>` for a more general alphabet), initialized to zero.
2. **First pass:** Iterate over every character in `s`, incrementing `counts[c - 'a']` for each one.
3. **Second pass:** Iterate over `s` again, this time by index `i`:
   - If `counts[s.charAt(i) - 'a'] == 1`, this is the first unique character — return `i` immediately.
4. If no character with count `1` is found after the full second pass, return `-1`.

---

## Java Solution

**Optimal: Character Frequency Array (Two Passes)**
```java
class Solution {
    public int firstUniqChar(String s) {
        // counts[i] tracks how many times letter ('a' + i) appears in s
        int[] counts = new int[26];

        // First pass: count frequency of every character
        for (int i = 0; i < s.length(); i++) {
            counts[s.charAt(i) - 'a']++;
        }

        // Second pass: find the first character with a frequency of exactly 1
        for (int i = 0; i < s.length(); i++) {
            if (counts[s.charAt(i) - 'a'] == 1) {
                return i;
            }
        }

        // No unique character found
        return -1;
    }
}
```

**Alternative: HashMap (generalizes beyond lowercase letters)**
```java
class Solution {
    public int firstUniqChar(String s) {
        Map<Character, Integer> freq = new HashMap<>();

        // First pass: build frequency map
        for (char c : s.toCharArray()) {
            freq.put(c, freq.getOrDefault(c, 0) + 1);
        }

        // Second pass: return the index of the first character with count == 1
        for (int i = 0; i < s.length(); i++) {
            if (freq.get(s.charAt(i)) == 1) {
                return i;
            }
        }

        return -1;
    }
}
```

**Alternative: LinkedHashMap tracking first-seen index directly**
```java
class Solution {
    public int firstUniqChar(String s) {
        // Maps each character to its first index, or to -1 once seen more than once
        Map<Character, Integer> firstIndex = new LinkedHashMap<>();

        for (int i = 0; i < s.length(); i++) {
            char c = s.charAt(i);
            if (firstIndex.containsKey(c)) {
                firstIndex.put(c, -1);  // mark as repeated
            } else {
                firstIndex.put(c, i);
            }
        }

        // Scan in insertion order to find the first character still marked unique
        int answer = -1;
        for (Map.Entry<Character, Integer> entry : firstIndex.entrySet()) {
            if (entry.getValue() != -1) {
                answer = entry.getValue();
                break;
            }
        }

        return answer;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Two linear passes over the string of length `n` — one to count frequencies, one to find the first unique character. Each character lookup/update is O(1) (array indexing, or O(1) average for HashMap).
- The overall complexity remains O(n) even though we touch the string twice, since constants are dropped in Big-O notation.

**Space Complexity:**
- Frequency array approach: O(1) — the array is always exactly 26 integers, independent of `n` (fixed alphabet).
- HashMap approach: O(k), where `k` is the number of distinct characters (bounded by alphabet size, so effectively O(1) for lowercase English letters, but O(n) worst case for arbitrary/Unicode input with all-distinct characters).

---

## Additional Notes

- **Edge Cases:**
  - Every character is unique (e.g., `"abcdef"`) — the first character itself is the answer, index `0`.
  - No character is unique (e.g., `"aabbcc"`) — return `-1`.
  - Single-character string — trivially unique, return `0`.
  - All characters identical (e.g., `"aaaa"`) — return `-1`.

- **Common Mistakes:**
  - Trying to solve this in a single pass with only a running count — without knowing the *total* frequency in advance, you can't correctly tell whether a character seen so far will repeat later in the string.
  - Using `indexOf()` and `lastIndexOf()` inside a loop over each character to check uniqueness — this works but degrades to O(n²) since each call scans the string again.
  - Off-by-one or incorrect index math when mapping `char` to array index (`c - 'a'`) — only valid for lowercase English letters; breaks for uppercase or Unicode input.
  - Forgetting that the *first* unique character means first **by index**, not first found in the frequency map's (potentially unordered) iteration — this is why the second pass re-scans `s` in its original order rather than iterating over the map/set directly (unless using an order-preserving structure like `LinkedHashMap`).

- **Alternative Approaches:**
  - **`indexOf` / `lastIndexOf` per character:** For each character in `s`, check if `s.indexOf(c) == s.lastIndexOf(c)`. Simple to write but O(n²) in the worst case — not recommended for large inputs.
  - **LinkedHashMap tracking first index directly:** Avoids a true "second pass over the string," but iterates the map in insertion order to find the answer — shown above as a middle-ground approach.
  - **Queue-based streaming variant:** For a follow-up where characters arrive one at a time (a stream), maintain a HashMap of counts plus a queue of candidate unique characters, popping from the front of the queue whenever its count exceeds 1.

- **Similar Problems:**
  - Valid Anagram
  - Contains Duplicate
  - Longest Substring Without Repeating Characters
  - First Unique Number (stream version)

- **Follow-up:**
  - What if the characters arrive one at a time as a stream, and you need the first unique character at any point in time? (Maintain a HashMap of counts and a queue/deque of "currently unique" candidates, dequeuing from the front whenever a character's count becomes greater than 1.)
  - What if the input includes Unicode characters, not just lowercase English letters? (Use a `HashMap<Character, Integer>` instead of a fixed-size `int[26]` array.)
  - What if you need the first unique *substring* or *word* rather than character? (Same frequency-counting idea, but keyed by substring/word instead of a single character.)
