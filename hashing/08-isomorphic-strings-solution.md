# Isomorphic Strings

## Problem Description

Given two strings `s` and `t`, determine if they are **isomorphic**.

Two strings `s` and `t` are isomorphic if the characters in `s` can be replaced to get `t`.

All occurrences of a character must be replaced with another character while preserving the order of characters. No two characters may map to the same character, but a character may map to itself.

**Constraints:**
- 1 <= s.length <= 5 * 10^4
- `t.length == s.length`
- `s` and `t` consist of any valid ASCII character

---

## Examples

### Example 1:
```
Input: s = "egg", t = "add"
Output: true
Explanation: e -> a, g -> d (both occurrences of 'g' map to 'd' consistently)
```

### Example 2:
```
Input: s = "foo", t = "bar"
Output: false
Explanation: 'o' would need to map to both 'a' and 'r', which is not allowed
```

### Example 3:
```
Input: s = "paper", t = "title"
Output: true
Explanation: p -> t, a -> i, e -> l, r -> e (a consistent, one-to-one mapping exists)
```

### Example 4:
```
Input: s = "badc", t = "baba"
Output: false
Explanation: 'a' -> 'a' and 'd' -> 'b', but then 'c' would need to map to 'a', which is already
             taken by 'a' itself (two different source characters mapping to the same target
             character violates the one-to-one requirement)
```

---

## Approach/Intuition

This problem is really asking for a **bijection** (one-to-one and onto mapping) between the characters of `s` and the characters of `t`, position by position.

**Key Insight:** A mapping is only valid if it is consistent in **both directions**:
1. Every character in `s` must always map to the *same* character in `t` (a function `s -> t`).
2. No two *different* characters in `s` are allowed to map to the *same* character in `t` (the function must also be injective, i.e., no collisions on the target side).

If we only check condition 1, we would incorrectly accept `s = "ab"`, `t = "aa"` because `a -> a` and `b -> a` are each individually "consistent" the first time we see them — but two different source characters (`a` and `b`) map to the same target character (`a`), which breaks the isomorphism rule.

**Why hashing works here:** We use **two HashMaps** to track the mapping in both directions simultaneously:
- `mapST`: maps each character of `s` to the character of `t` it's paired with.
- `mapTS`: maps each character of `t` back to the character of `s` it's paired with.

As we scan both strings in lockstep, for each pair `(charS, charT)`:
- If `charS` is already mapped, it must map to `charT` (otherwise conflict).
- If `charT` is already mapped, it must map back to `charS` (otherwise conflict).
- If neither is mapped yet, create both mappings.

This single pass with O(1) HashMap lookups guarantees a valid bijective character mapping, or detects a conflict immediately.

---

## Algorithm Steps

1. If `s.length() != t.length()`, return `false` immediately (though constraints guarantee equal length).
2. Create two HashMaps: `mapST` (char in s -> char in t) and `mapTS` (char in t -> char in s).
3. Iterate over both strings simultaneously by index `i`:
   - Let `charS = s.charAt(i)` and `charT = t.charAt(i)`.
   - If `mapST` contains `charS`:
     - If `mapST.get(charS) != charT`, return `false` (inconsistent forward mapping).
   - Else, add `mapST.put(charS, charT)`.
   - If `mapTS` contains `charT`:
     - If `mapTS.get(charT) != charS`, return `false` (inconsistent backward mapping / collision).
   - Else, add `mapTS.put(charT, charS)`.
4. After processing all characters without conflict, return `true`.

---

## Java Solution

**Two HashMaps (Bidirectional Mapping)**
```java
class Solution {
    public boolean isIsomorphic(String s, String t) {
        if (s.length() != t.length()) {
            return false;
        }

        // Forward mapping: character in s -> character in t
        Map<Character, Character> mapST = new HashMap<>();
        // Backward mapping: character in t -> character in s
        Map<Character, Character> mapTS = new HashMap<>();

        for (int i = 0; i < s.length(); i++) {
            char charS = s.charAt(i);
            char charT = t.charAt(i);

            // Check forward mapping consistency
            if (mapST.containsKey(charS)) {
                if (mapST.get(charS) != charT) {
                    return false; // charS was mapped to a different character before
                }
            } else {
                mapST.put(charS, charT);
            }

            // Check backward mapping consistency (prevents two chars mapping to same target)
            if (mapTS.containsKey(charT)) {
                if (mapTS.get(charT) != charS) {
                    return false; // charT was already claimed by a different source character
                }
            } else {
                mapTS.put(charT, charS);
            }
        }

        return true;
    }
}
```

**Array-Based Mapping (Optimized for ASCII)**
```java
class Solution {
    public boolean isIsomorphic(String s, String t) {
        if (s.length() != t.length()) {
            return false;
        }

        // Use arrays instead of HashMaps for O(1) access with lower constant factor
        // 256 covers extended ASCII; use 0 as "unmapped" sentinel with +1 offset if needed
        int[] mapST = new int[256];
        int[] mapTS = new int[256];

        for (int i = 0; i < s.length(); i++) {
            char charS = s.charAt(i);
            char charT = t.charAt(i);

            if (mapST[charS] == 0 && mapTS[charT] == 0) {
                // Neither character has been mapped yet, create a new pair
                mapST[charS] = charT;
                mapTS[charT] = charS;
            } else if (mapST[charS] != charT || mapTS[charT] != charS) {
                // Conflict: either charS maps elsewhere, or charT is claimed by another char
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
- We scan both strings exactly once, where `n` is the length of `s` (equal to `t`).
- Each HashMap/array lookup and insertion is O(1) on average.

**Space Complexity:** O(k)
- Where `k` is the size of the character set (at most 256 for extended ASCII, or bounded by the number of distinct characters).
- This is effectively O(1) since the alphabet size is constant and does not grow with input size.

---

## Additional Notes

- **Edge Cases:**
  - Strings of length 1 (always isomorphic to each other).
  - Identical strings `s == t` (always isomorphic, each character maps to itself).
  - A character mapping to itself is explicitly allowed (e.g., `s = "aa"`, `t = "aa"`).
  - Strings with repeated characters that would require conflicting mappings.

- **Common Mistakes:**
  - Only checking the forward mapping (`s -> t`) and forgetting the backward mapping (`t -> s`), which misses collisions where two different source characters map to the same target character.
  - Assuming the strings have the same character *set*, which is not required — only a consistent positional mapping is required.
  - Off-by-one errors when using char codes as array indices without proper bounds.

- **Alternative Approaches:**
  - **Single HashMap with reverse lookup via `values().contains()`:** Works but degrades to O(n) per containment check, making the overall solution O(n^2) — avoid this.
  - **Encoding via first-occurrence index pattern:** Transform both strings into a canonical "pattern" (e.g., normalize each string by replacing each character with the index of its first occurrence) and compare the two patterns for equality. This is elegant but has similar complexity to the two-map approach.

- **Similar Problems:**
  - Word Pattern
  - Isomorphic Strings II (Word Pattern with words instead of single characters)
  - Find and Replace Pattern

- **Follow-up:**
  - What if the character set is Unicode instead of ASCII? (Use HashMap<Character, Character> instead of fixed-size arrays.)
  - Can you solve it with a single pass and a single data structure? (Yes, using the "canonical pattern" encoding trick.)
