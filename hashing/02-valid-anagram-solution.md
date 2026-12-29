# Valid Anagram

## Problem Description

Given two strings `s` and `t`, return `true` if `t` is an anagram of `s`, and `false` otherwise.

An **anagram** is a word or phrase formed by rearranging the letters of a different word or phrase, typically using all the original letters exactly once.

**Constraints:**
- 1 <= s.length, t.length <= 5 * 10^4
- `s` and `t` consist of lowercase English letters

---

## Examples

### Example 1:
```
Input: s = "anagram", t = "nagaram"
Output: true
Explanation: "nagaram" uses exactly the same letters as "anagram", just rearranged
```

### Example 2:
```
Input: s = "rat", t = "car"
Output: false
Explanation: "car" does not use the same letters as "rat" (different letter counts)
```

### Example 3:
```
Input: s = "aacc", t = "ccac"
Output: false
Explanation: s has two 'a's and two 'c's, but t has one 'a' and three 'c's — the letter frequencies don't match
```

---

## Approach/Intuition

Two strings are anagrams of each other exactly when they contain **the same characters with the same frequencies** (just possibly in a different order).

**Key Insight:** Instead of comparing rearrangements directly, we can count how many times each character appears in `s`, then "undo" those counts using `t`. If both strings are true anagrams, every count returns to exactly zero.

**Why hashing works here:**
- We need a fast way to track "how many of each character have I seen" — a `HashMap<Character, Integer>` (or, since the alphabet is fixed to lowercase letters, a simple `int[26]` array acting as a direct-address hash table) gives O(1) increment/decrement/lookup per character.
- Using an array indexed by `character - 'a'` is even faster than a general HashMap because it avoids hashing overhead entirely — this is a classic "hashing with a fixed, small key space" optimization.

**Strategy:**
1. If the lengths differ, they can't be anagrams — return `false` immediately (cheap short-circuit).
2. Count the frequency of every character in `s` (increment).
3. Decrement the same counts using every character in `t`.
4. If any count goes negative, `t` has a character not accounted for by `s` — return `false` early.
5. If we finish and all counts are zero, the strings are anagrams.

---

## Algorithm Steps

1. If `s.length() != t.length()`, return `false`.
2. Create an `int[26]` array `counts`, initialized to all zeros (one slot per lowercase letter).
3. Iterate over both strings simultaneously (they're the same length):
   - Increment `counts[s.charAt(i) - 'a']`.
   - Decrement `counts[t.charAt(i) - 'a']`.
4. After the loop, check every slot in `counts`:
   - If any slot is non-zero, return `false` (mismatched frequency).
5. If all slots are zero, return `true`.

---

## Java Solution

**Optimal: Character Frequency Array (Hashing with Fixed Key Space)**
```java
class Solution {
    public boolean isAnagram(String s, String t) {
        // Different lengths can never be anagrams
        if (s.length() != t.length()) {
            return false;
        }

        // counts[i] tracks the frequency difference for letter ('a' + i)
        int[] counts = new int[26];

        for (int i = 0; i < s.length(); i++) {
            counts[s.charAt(i) - 'a']++;  // count characters from s
            counts[t.charAt(i) - 'a']--;  // "uncount" characters from t
        }

        // If s and t are true anagrams, every count nets out to zero
        for (int count : counts) {
            if (count != 0) {
                return false;
            }
        }

        return true;
    }
}
```

**Alternative: HashMap (works for any Unicode characters, not just lowercase letters)**
```java
class Solution {
    public boolean isAnagram(String s, String t) {
        if (s.length() != t.length()) {
            return false;
        }

        Map<Character, Integer> freq = new HashMap<>();

        for (char c : s.toCharArray()) {
            freq.put(c, freq.getOrDefault(c, 0) + 1);
        }

        for (char c : t.toCharArray()) {
            int updated = freq.getOrDefault(c, 0) - 1;
            if (updated < 0) {
                return false;  // t has a character s doesn't have (or too many of it)
            }
            freq.put(c, updated);
        }

        return true;
    }
}
```

**Alternative: Sorting**
```java
class Solution {
    public boolean isAnagram(String s, String t) {
        if (s.length() != t.length()) {
            return false;
        }

        char[] sChars = s.toCharArray();
        char[] tChars = t.toCharArray();
        Arrays.sort(sChars);
        Arrays.sort(tChars);

        return Arrays.equals(sChars, tChars);
    }
}
```

---

## Complexity Analysis

**Time Complexity:**
- Frequency array / HashMap approach: O(n), where `n` is the length of the strings — two linear passes plus a constant-size (26) final check.
- Sorting approach: O(n log n) due to sorting both character arrays.

**Space Complexity:**
- Frequency array approach: O(1) — the array is always exactly 26 integers regardless of input size (fixed alphabet).
- HashMap approach: O(k), where `k` is the number of distinct characters (bounded by alphabet size, so still effectively O(1) for lowercase English letters).
- Sorting approach: O(n) for the character array copies (or O(log n) auxiliary space depending on the sort algorithm), plus sorting itself may allocate space.

---

## Additional Notes

- **Edge Cases:**
  - Strings of different lengths (fastest possible rejection).
  - Identical strings (`s == t`) — trivially an anagram of itself.
  - Single-character strings.
  - Strings with repeated characters in different arrangements/counts (e.g., `"aabb"` vs `"abab"` should be `true`; `"aabb"` vs `"aaab"` should be `false`).

- **Common Mistakes:**
  - Forgetting the early length check, which can lead to array-index-out-of-bounds errors when iterating both strings together.
  - Using a `HashSet` instead of tracking *counts* — anagrams require matching frequency, not just matching the set of distinct characters (`"aab"` and `"abb"` have the same character set but are not anagrams).
  - Off-by-one errors when mapping `char` to array index (`c - 'a'` assumes lowercase input only; uppercase or Unicode input needs a HashMap instead).
  - Not short-circuiting early when a count goes negative in the HashMap version, doing unnecessary extra work.

- **Alternative Approaches:**
  - **Sorting:** Sort both strings and compare — simple and intuitive but O(n log n), slower than the O(n) counting approach.
  - **Single counts array (increment/decrement in one pass):** Shown above — avoids a second explicit pass over `t` for comparison by folding the check in via increment/decrement.
  - **HashMap:** Necessary generalization when the character set isn't small/fixed (e.g., full Unicode strings).

- **Similar Problems:**
  - Group Anagrams
  - Find All Anagrams in a String
  - Permutation in String
  - Ransom Note

- **Follow-up:**
  - What if the inputs contain Unicode characters, not just lowercase English letters? (Use a `HashMap<Character, Integer>` instead of a fixed-size array.)
  - What if you need to check anagram status for many pairs efficiently? (Precompute a canonical form, e.g., sorted string or frequency signature, once per string.)
  - What if you want to find all anagram *groups* in a list of strings? (Group Anagrams — use the frequency signature or sorted string as a HashMap key.)
