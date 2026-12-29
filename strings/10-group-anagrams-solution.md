# Group Anagrams

## Problem Description

Given an array of strings `strs`, group the anagrams together. You can return the answer in any order.

**Constraints:**
- 1 <= strs.length <= 10^4
- 0 <= strs[i].length <= 100
- `strs[i]` consists of lowercase English letters

---

## Examples

### Example 1:
```
Input: strs = ["eat","tea","tan","ate","nat","bat"]
Output: [["bat"],["nat","tan"],["ate","eat","tea"]]
Explanation: Words with the same sorted-letter signature are grouped together.
```

### Example 2:
```
Input: strs = [""]
Output: [[""]]
Explanation: A single empty string forms its own group.
```

---

## Approach/Intuition

- Two strings are anagrams if and only if they have the same characters with the same frequencies.
- Use a **canonical key** to represent each anagram group: sorting the characters of a word gives identical keys for all its anagrams (e.g., "eat", "tea", "ate" all sort to "aet").
- Use a hash map from this canonical key to a list of words sharing that key.

**Key Insight:** Sorting each word turns the "is-anagram-of" relationship into simple string equality, so a hash map naturally buckets anagrams together in one pass.

---

## Algorithm Steps

1. Create a hash map `groups` from `String` (sorted key) to `List<String>`.
2. For each word in `strs`:
   - Convert it to a char array, sort it, and convert back to a string — this is the key.
   - Append the original word to `groups[key]` (creating the list if it doesn't exist).
3. Return `new ArrayList<>(groups.values())`.

---

## Java Solution

```java
class Solution {
    public List<List<String>> groupAnagrams(String[] strs) {
        Map<String, List<String>> groups = new HashMap<>();

        for (String word : strs) {
            // Create canonical key by sorting characters
            char[] chars = word.toCharArray();
            Arrays.sort(chars);
            String key = new String(chars);

            // Add word to the corresponding group
            groups.computeIfAbsent(key, k -> new ArrayList<>()).add(word);
        }

        return new ArrayList<>(groups.values());
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n * k log k)
- n is the number of strings, k is the maximum string length. Sorting each string costs O(k log k), done for all n strings.

**Space Complexity:** O(n * k)
- Storing all strings (and their sorted keys) in the hash map.

---

## Additional Notes

- **Edge Cases:**
  - Array with a single string.
  - Array containing empty strings (they all group together under key `""`).
  - All strings are anagrams of each other (single group in output).
- **Common Mistakes:**
  - Using the unsorted word itself as the key (fails to group anagrams).
  - Forgetting `computeIfAbsent` and manually checking `containsKey` in a more verbose (but equivalent) way.
- **Alternative Approaches:**
  - **Character count key:** Instead of sorting, build a key from a 26-length frequency count (e.g., `"1#0#0#...#1"` for counts of a-z). This avoids the O(k log k) sort, giving O(n * k) time overall — better for long strings.
