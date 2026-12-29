# Repeated DNA Sequences

## Problem Description

The DNA sequence is composed of the letters `'A'`, `'C'`, `'G'`, and `'T'`. Given a string `s` representing a DNA sequence, return all 10-letter-long sequences (substrings) that occur more than once in the DNA molecule. You may return the answer in any order.

**Constraints:**
- 1 <= s.length <= 10^5
- `s[i]` is either `'A'`, `'C'`, `'G'`, or `'T'`

---

## Examples

### Example 1:
```
Input: s = "AAAAACCCCCAAAAACCCCCCAAAAAGGGTTT"
Output: ["AAAAACCCCC","CCCCCAAAAA"]
Explanation: Both 10-letter substrings appear more than once in s.
```

### Example 2:
```
Input: s = "AAAAAAAAAAAAA"
Output: ["AAAAAAAAAA"]
Explanation: The 10-letter substring "AAAAAAAAAA" appears multiple times (as overlapping windows).
```

---

## Approach/Intuition

- Slide a window of length 10 across the string, extracting every possible 10-character substring.
- Use a hash map (or hash set) to count occurrences of each substring.
- Any substring seen more than once qualifies for the result — add it to the result set the first time its count reaches 2 (to avoid duplicate entries in the output).

**Key Insight:** With only 4 possible characters, each 10-letter window can also be encoded as a compact integer (2 bits per character = 20 bits total) for faster hashing, but a straightforward substring-based `HashMap<String, Integer>` is simple and fast enough for the given constraints.

---

## Algorithm Steps

1. If `s.length() < 10`, return an empty list (no valid windows).
2. Create a hash map `seenCount` from substring → occurrence count.
3. Create a result list.
4. For `i` from 0 to `s.length() - 10`:
   - Extract `sub = s.substring(i, i + 10)`.
   - Increment `seenCount[sub]`.
   - If `seenCount[sub] == 2`, add `sub` to the result list (ensures each repeated sequence is added exactly once).
5. Return the result list.

---

## Java Solution

```java
class Solution {
    public List<String> findRepeatedDnaSequences(String s) {
        List<String> result = new ArrayList<>();

        if (s.length() < 10) {
            return result;
        }

        Map<String, Integer> seenCount = new HashMap<>();

        for (int i = 0; i <= s.length() - 10; i++) {
            String sub = s.substring(i, i + 10);
            int count = seenCount.getOrDefault(sub, 0) + 1;
            seenCount.put(sub, count);

            // Add to result exactly once, when it first becomes a repeat
            if (count == 2) {
                result.add(sub);
            }
        }

        return result;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- There are `n - 9` windows of fixed length 10; extracting each substring and hashing it is effectively O(1) amortized per window (substring extraction is O(10), a constant).

**Space Complexity:** O(n)
- In the worst case, all `n - 9` substrings are distinct and stored in the hash map.

---

## Additional Notes

- **Edge Cases:**
  - String shorter than 10 characters (return empty list immediately).
  - String with overlapping repeated windows (e.g., `"AAAAAAAAAAAAA"`).
  - No repeated sequences at all (return empty list).
- **Common Mistakes:**
  - Adding a substring to the result every time its count exceeds 1 (causes duplicate entries in the output) instead of only when the count first hits exactly 2.
  - Off-by-one errors in the loop bound (`i <= s.length() - 10`, not `<`).
- **Alternative Approaches:**
  - **Bit manipulation encoding:** Map each nucleotide to 2 bits (A=00, C=01, G=10, T=11) and maintain a rolling 20-bit integer as a more memory-efficient hash key instead of substring objects — useful for very large inputs.
