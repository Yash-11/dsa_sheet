# Word Pattern

## Problem Description

Given a `pattern` and a string `s`, find if `s` follows the same pattern.

Here, "follow" means a full match, such that there is a **bijection** between a letter in `pattern` and a **non-empty** word in `s`. Specifically:
- Each letter in `pattern` maps to exactly one unique word in `s`.
- Each unique word in `s` maps to exactly one letter in `pattern`.
- No two letters may map to the same word, and no two words may map to the same letter.

**Constraints:**
- 1 <= pattern.length <= 300
- `pattern` contains only lower-case English letters
- 1 <= s.length <= 3000
- `s` contains only lowercase English letters and spaces `' '`
- `s` does **not** contain any leading or trailing spaces
- All the words in `s` are separated by a single space

---

## Examples

### Example 1:
```
Input: pattern = "abba", s = "dog cat cat dog"
Output: true
Explanation: a -> "dog", b -> "cat", b -> "cat", a -> "dog"
             The mapping is consistent in both directions.
```

### Example 2:
```
Input: pattern = "abba", s = "dog cat cat fish"
Output: false
Explanation: The last letter of pattern is 'a', which was mapped to "dog", but s has "fish"
             in that position instead.
```

### Example 3:
```
Input: pattern = "aaaa", s = "dog cat cat dog"
Output: false
Explanation: 'a' cannot map to both "dog" and "cat" -- the pattern requires all four words
             to be the same since all four letters are 'a'.
```

### Example 4:
```
Input: pattern = "abba", s = "dog dog dog dog"
Output: false
Explanation: 'a' -> "dog" and 'b' -> "dog" would both map to the same word "dog", which
             violates the one-to-one (bijective) requirement even though the letter-to-word
             direction alone looks consistent.
```

---

## Approach/Intuition

This is essentially the **same core problem as Isomorphic Strings**, except we're mapping single characters (from `pattern`) to whole words (split from `s`) instead of character-to-character.

**Key Insight:** Just like Isomorphic Strings, a valid mapping must be a true **bijection**:
1. Every letter in `pattern` must always map to the same word in `s` (forward consistency).
2. Every word in `s` must always map back to the same letter in `pattern` (backward consistency, prevents two letters mapping to the same word).

**Why hashing works here:** We first split `s` into an array of words using `String.split(" ")`. Then, if the number of words doesn't match the number of letters in `pattern`, we can immediately return `false` — this is a length mismatch, similar to how Isomorphic Strings requires equal-length strings.

Then we use **two HashMaps**:
- `charToWord`: maps each character of `pattern` to the word it's paired with.
- `wordToChar`: maps each word of `s` to the character it's paired with.

As we iterate through the pattern letters and split words in lockstep, we check both maps for consistency — exactly the bidirectional mapping trick from Isomorphic Strings, just operating on `String` words instead of `char` values.

---

## Algorithm Steps

1. Split `s` by spaces into a `String[] words`.
2. If `words.length != pattern.length()`, return `false` (can't have a valid bijection with mismatched counts).
3. Create two HashMaps: `charToWord` (Character -> String) and `wordToChar` (String -> Character).
4. For each index `i` from `0` to `pattern.length() - 1`:
   - Let `c = pattern.charAt(i)` and `word = words[i]`.
   - If `charToWord` contains `c`:
     - If `!charToWord.get(c).equals(word)`, return `false`.
   - Else, put `charToWord.put(c, word)`.
   - If `wordToChar` contains `word`:
     - If `wordToChar.get(word) != c`, return `false`.
   - Else, put `wordToChar.put(word, c)`.
5. If the loop completes without conflict, return `true`.

---

## Java Solution

**Two HashMaps (Bidirectional Mapping)**
```java
class Solution {
    public boolean wordPattern(String pattern, String s) {
        // Split s into individual words
        String[] words = s.split(" ");

        // Lengths must match for a valid one-to-one mapping to exist
        if (words.length != pattern.length()) {
            return false;
        }

        // Forward mapping: pattern character -> word
        Map<Character, String> charToWord = new HashMap<>();
        // Backward mapping: word -> pattern character
        Map<String, Character> wordToChar = new HashMap<>();

        for (int i = 0; i < pattern.length(); i++) {
            char c = pattern.charAt(i);
            String word = words[i];

            // Check forward consistency: c must always map to the same word
            if (charToWord.containsKey(c)) {
                if (!charToWord.get(c).equals(word)) {
                    return false;
                }
            } else {
                charToWord.put(c, word);
            }

            // Check backward consistency: word must always map to the same char
            if (wordToChar.containsKey(word)) {
                if (wordToChar.get(word) != c) {
                    return false;
                }
            } else {
                wordToChar.put(word, c);
            }
        }

        return true;
    }
}
```

**Single HashMap with Index Comparison (Alternative)**
```java
class Solution {
    public boolean wordPattern(String pattern, String s) {
        String[] words = s.split(" ");

        if (words.length != pattern.length()) {
            return false;
        }

        // Map each char and each word to the index of its first occurrence.
        // Two positions are "consistent" only if they share the same first-occurrence index.
        Map<Character, Integer> charFirstIndex = new HashMap<>();
        Map<String, Integer> wordFirstIndex = new HashMap<>();

        for (int i = 0; i < pattern.length(); i++) {
            char c = pattern.charAt(i);
            String word = words[i];

            // putIfAbsent returns the *previous* value if key existed, else null and inserts i
            Integer charIdx = charFirstIndex.putIfAbsent(c, i);
            Integer wordIdx = wordFirstIndex.putIfAbsent(word, i);

            // If one was seen before and the other wasn't (or their first indices differ), fail
            if (!java.util.Objects.equals(charIdx, wordIdx)) {
                return false;
            }
        }

        return true;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n + m)
- `n` is the length of `pattern`, and `m` is the length of `s` (splitting `s` into words costs O(m)).
- The main loop runs O(n) times with O(1) average HashMap operations per iteration.

**Space Complexity:** O(n + m)
- We store up to `n` entries in `charToWord`/`charFirstIndex` and up to the number of unique words (bounded by `m`) in `wordToChar`/`wordFirstIndex`.
- The `words` array itself also takes O(m) space.

---

## Additional Notes

- **Edge Cases:**
  - `pattern` longer than the number of words in `s`, or vice versa — must return `false` on the length check.
  - Repeated words in `s` that need to map to different letters (invalid, violates bijection).
  - Single-character pattern with a single word in `s` (trivially true).
  - Pattern where every letter is different but `s` has all identical words (invalid — many-to-one).

- **Common Mistakes:**
  - Forgetting to check `words.length != pattern.length()` before iterating, causing an `ArrayIndexOutOfBoundsException`.
  - Checking only the forward mapping (character -> word) and missing collisions where two different letters map to the same word.
  - Using `String.split(" ")` on input with multiple consecutive spaces or leading/trailing spaces without trimming (not an issue per these constraints, but a common real-world bug — consider `split("\\s+")` for messier input).
  - Comparing words with `==` instead of `.equals()`.

- **Alternative Approaches:**
  - **First-occurrence index encoding:** As shown in the second solution, convert both `pattern` and `words` into a canonical form based on the first index each symbol appeared at, then compare for equality. This avoids maintaining two explicit maps at once.
  - **Two-array/HashMap combined check in one pass:** Functionally identical to the two-HashMap approach shown above.

- **Similar Problems:**
  - Isomorphic Strings (character-to-character version of this exact problem)
  - Word Pattern II (letters can map to multi-character substrings without a delimiter — much harder, requires backtracking)
  - Find and Replace Pattern

- **Follow-up:**
  - What if `s` has no spaces to delimit words (Word Pattern II)? Requires backtracking since word boundaries are ambiguous.
  - What if the mapping needs to be case-insensitive?
