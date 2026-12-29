# Isomorphic Strings

## Problem Description

Given two strings `s` and `t`, determine if they are isomorphic. Two strings are isomorphic if the characters in `s` can be replaced to get `t`, with a consistent one-to-one mapping — no two characters may map to the same character, but a character may map to itself.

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
Explanation: e->a, g->d. Consistent mapping in both directions.
```

### Example 2:
```
Input: s = "foo", t = "bar"
Output: false
Explanation: f->b, o->a, but the second 'o' would need to map to 'r' — conflict.
```

### Example 3:
```
Input: s = "paper", t = "title"
Output: true
Explanation: p->t, a->i, e->l, r->e — mapping is consistent and one-to-one.
```

---

## Approach/Intuition

- We need a **bijective (one-to-one and onto)** mapping between characters of `s` and `t`.
- Use two hash maps: one mapping `s[i] -> t[i]`, another mapping `t[i] -> s[i]`.
- For each index, check both mappings are consistent with what's already recorded; if either map already has a different mapping, return `false`.

**Key Insight:** Checking only `s -> t` isn't enough — it allows two different characters in `s` to map to the same character in `t` (violating the "no two characters map to the same character" rule). Checking both directions enforces the true bijection.

---

## Algorithm Steps

1. If `s.length() != t.length()`, return `false`.
2. Create two hash maps: `mapST` (s char → t char) and `mapTS` (t char → s char).
3. For each index `i`:
   - If `mapST` contains `s[i]` and it doesn't map to `t[i]`, return `false`.
   - If `mapTS` contains `t[i]` and it doesn't map to `s[i]`, return `false`.
   - Otherwise, set `mapST[s[i]] = t[i]` and `mapTS[t[i]] = s[i]`.
4. Return `true` if no conflicts are found.

---

## Java Solution

```java
class Solution {
    public boolean isIsomorphic(String s, String t) {
        if (s.length() != t.length()) {
            return false;
        }

        Map<Character, Character> mapST = new HashMap<>();
        Map<Character, Character> mapTS = new HashMap<>();

        for (int i = 0; i < s.length(); i++) {
            char cs = s.charAt(i);
            char ct = t.charAt(i);

            // Check consistency of s -> t mapping
            if (mapST.containsKey(cs) && mapST.get(cs) != ct) {
                return false;
            }
            // Check consistency of t -> s mapping (ensures one-to-one, not many-to-one)
            if (mapTS.containsKey(ct) && mapTS.get(ct) != cs) {
                return false;
            }

            mapST.put(cs, ct);
            mapTS.put(ct, cs);
        }

        return true;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Single pass through the strings; hash map operations are O(1) on average.

**Space Complexity:** O(1)
- The maps hold at most the size of the character set (bounded, e.g., 256 for extended ASCII), independent of `n`.

---

## Additional Notes

- **Edge Cases:**
  - Identical strings (`s == t`), trivially isomorphic.
  - Strings with all same character in `s` but different characters in `t` (e.g., `"aaa"` vs `"abc"` — should be `false`).
- **Common Mistakes:**
  - Only checking one direction of the mapping (`s -> t`), which misses many-to-one violations.
  - Not handling equal-length requirement upfront.
- **Alternative Approaches:**
  - Encode both strings by replacing each character with the index of its first occurrence, then compare the encoded strings for equality.
