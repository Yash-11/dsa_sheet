# Group Anagrams

## Problem Description

Given an array of strings `strs`, group the **anagrams** together. You can return the answer in **any order**.

An **anagram** is a word or phrase formed by rearranging the letters of a different word or phrase, typically using all the original letters exactly once.

**Constraints:**
- 1 <= strs.length <= 10^4
- 0 <= strs[i].length <= 100
- `strs[i]` consists of lowercase English letters only

---

## Examples

### Example 1:
```
Input: strs = ["eat","tea","tan","ate","nat","bat"]
Output: [["bat"],["nat","tan"],["ate","eat","tea"]]
Explanation: "eat", "tea", and "ate" are anagrams of each other (same letters rearranged).
             "tan" and "nat" are anagrams of each other.
             "bat" has no anagram partner in the list, so it forms its own group.
             The order of groups and order within groups does not matter.
```

### Example 2:
```
Input: strs = [""]
Output: [[""]]
Explanation: A single empty string forms its own group.
```

### Example 3:
```
Input: strs = ["a"]
Output: [["a"]]
Explanation: A single-character string with no anagram partner forms its own group.
```

---

## Approach/Intuition

The key realization is: **two strings are anagrams of each other if and only if they share the same "canonical form"** — some representation that is identical for all rearrangements of the same multiset of characters, but different for strings with different character compositions.

**Why hashing works here:** We can use a **HashMap<String, List<String>>** where the *key* is this canonical form and the *value* is the list (group) of original strings that share that canonical form. As we iterate through `strs`, we compute each string's canonical form, and use it to bucket the string into the correct group in O(1) average time.

Two common ways to build a canonical form:
1. **Sorted characters:** Sort the characters of the string alphabetically. Anagrams sort to the exact same string (e.g., `"eat"` and `"tea"` both sort to `"aet"`). This is simple but costs O(k log k) per string, where `k` is the string length.
2. **Character frequency count:** Build a fixed-size count array (26 for lowercase letters) counting each character's occurrences, then convert it to a string key like `"1#0#0#...#1#0"` (count of 'a', count of 'b', ..., count of 'z'). Anagrams produce identical count arrays, and this avoids sorting, costing only O(k) per string.

Either way, the HashMap groups all strings with matching canonical keys together, giving us the final grouped-anagrams result by simply returning `map.values()`.

---

## Algorithm Steps

**Sorting approach:**
1. Create a `HashMap<String, List<String>>` called `groups`.
2. For each string `str` in `strs`:
   - Convert `str` to a char array, sort it, and convert back to a `String` — this is the canonical `key`.
   - Use `groups.computeIfAbsent(key, k -> new ArrayList<>()).add(str)` to bucket `str` under `key`.
3. Return `new ArrayList<>(groups.values())`.

**Character count approach:**
1. Create a `HashMap<String, List<String>>` called `groups`.
2. For each string `str` in `strs`:
   - Build an `int[26]` frequency array by counting each character's occurrences in `str`.
   - Convert the frequency array into a delimited string key (e.g., `"2#0#1#...#0"`).
   - Bucket `str` under this key in `groups`.
3. Return `new ArrayList<>(groups.values())`.

---

## Java Solution

**Sorted-String Key**
```java
class Solution {
    public List<List<String>> groupAnagrams(String[] strs) {
        // Map from canonical (sorted) form -> list of original strings sharing that form
        Map<String, List<String>> groups = new HashMap<>();

        for (String str : strs) {
            // Compute the canonical key by sorting the characters
            char[] chars = str.toCharArray();
            Arrays.sort(chars);
            String key = new String(chars);

            // Bucket this string under its canonical key, creating the list if needed
            groups.computeIfAbsent(key, k -> new ArrayList<>()).add(str);
        }

        return new ArrayList<>(groups.values());
    }
}
```

**Character Frequency Count Key (Faster, avoids sorting)**
```java
class Solution {
    public List<List<String>> groupAnagrams(String[] strs) {
        Map<String, List<String>> groups = new HashMap<>();

        for (String str : strs) {
            // Build a frequency signature for the 26 lowercase letters
            int[] count = new int[26];
            for (char c : str.toCharArray()) {
                count[c - 'a']++;
            }

            // Convert the frequency array into a unique string key,
            // using '#' as a delimiter to avoid ambiguity (e.g., "1,11" vs "11,1")
            StringBuilder keyBuilder = new StringBuilder();
            for (int freq : count) {
                keyBuilder.append(freq).append('#');
            }
            String key = keyBuilder.toString();

            groups.computeIfAbsent(key, k -> new ArrayList<>()).add(str);
        }

        return new ArrayList<>(groups.values());
    }
}
```

---

## Complexity Analysis

**Time Complexity:**
- **Sorting approach:** O(n * k log k), where `n` is the number of strings and `k` is the maximum string length — each of the `n` strings requires an O(k log k) sort.
- **Character count approach:** O(n * k), since building the frequency array and the key string is linear in the string length, avoiding the sort entirely. This is the more efficient approach for long strings.

**Space Complexity:** O(n * k)
- We store all `n` original strings (redistributed into groups) plus their canonical keys, each of which can be up to O(k) in size.
- The HashMap itself holds up to `n` entries in the worst case (all unique canonical forms).

---

## Additional Notes

- **Edge Cases:**
  - Empty strings (`""`) — they all form one group together since they all share the same (empty) canonical key.
  - Single-character strings.
  - All strings identical — they all belong in one single group.
  - All strings have no anagram partners — every string ends up in its own singleton group.

- **Common Mistakes:**
  - Using a plain array-to-string conversion for the frequency key without a delimiter, causing collisions like `[1, 11]` and `[11, 1]` producing the same concatenated string `"111"`.
  - Forgetting `computeIfAbsent` and instead manually checking `containsKey` then `get`/`put`, which is more verbose and error-prone (though functionally equivalent).
  - Sorting the *array of strings* instead of the *characters within each string* — these are very different operations.
  - Assuming a specific output order is required — the problem explicitly allows any order.

- **Alternative Approaches:**
  - **Prime number product hashing:** Assign each of the 26 letters a unique prime number, and use the product of primes for each character in the string as the key. Anagrams naturally produce the same product (fundamental theorem of arithmetic guarantees uniqueness). Clever, but risks integer overflow for longer strings, requiring `BigInteger` or `long` with care.
  - **Sorted approach** shown above — simpler code, but slightly worse time complexity than the count-based approach.

- **Similar Problems:**
  - Valid Anagram (single pair comparison instead of grouping)
  - Group Shifted Strings
  - Find All Anagrams in a String

- **Follow-up:**
  - What if the strings can include uppercase letters, digits, or unicode characters? (Widen the frequency array or switch to a HashMap<Character, Integer> for the count.)
  - Can you avoid building explicit string keys and instead use a custom hashable object (like a wrapped `int[]`) as the map key? (Yes, by wrapping the count array in a class with proper `equals()`/`hashCode()`, or converting to a `List<Integer>` which has value-based equality.)
