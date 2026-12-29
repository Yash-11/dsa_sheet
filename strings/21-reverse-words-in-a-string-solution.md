# Reverse Words in a String

## Problem Description

Given an input string `s`, reverse the order of the **words**. A word is defined as a sequence of non-space characters. Return a string of the words in reverse order, joined by a single space. The returned string should not have leading or trailing spaces, and words should be separated by exactly one space, even if there were multiple spaces between words in the input.

**Constraints:**
- 1 <= s.length <= 10^4
- `s` contains English letters, digits, and spaces `' '`
- There is at least one word in `s`

---

## Examples

### Example 1:
```
Input: s = "the sky is blue"
Output: "blue is sky the"
Explanation: Words are reversed in order.
```

### Example 2:
```
Input: s = "  hello world  "
Output: "world hello"
Explanation: Leading/trailing spaces are removed, and multiple spaces are collapsed to one.
```

### Example 3:
```
Input: s = "a good   example"
Output: "example good a"
Explanation: Multiple spaces between "good" and "example" are reduced to a single space in the output.
```

---

## Approach/Intuition

- Split the string on one-or-more whitespace characters to extract the individual words, automatically discarding empty tokens caused by extra spaces.
- Reverse the resulting list/array of words.
- Join the reversed words with a single space.

**Key Insight:** Using a regex split on `"\\s+"` (after trimming) elegantly handles multiple/leading/trailing spaces in one step, so the reversal logic itself only needs to worry about ordering, not spacing.

---

## Algorithm Steps

1. Trim leading/trailing whitespace from `s`.
2. Split the trimmed string on one-or-more whitespace characters (`"\\s+"`) to get an array of words.
3. Reverse the array of words (e.g., using two pointers or by iterating backward).
4. Join the reversed words with a single space and return the result.

---

## Java Solution

```java
class Solution {
    public String reverseWords(String s) {
        // Trim and split on one-or-more whitespace characters
        String[] words = s.trim().split("\\s+");

        StringBuilder result = new StringBuilder();

        // Iterate words from last to first
        for (int i = words.length - 1; i >= 0; i--) {
            result.append(words[i]);
            if (i > 0) {
                result.append(' ');
            }
        }

        return result.toString();
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Trimming, splitting, and joining each take time proportional to the length of the string.

**Space Complexity:** O(n)
- The `words` array and the result builder both hold data proportional to the input size.

---

## Additional Notes

- **Edge Cases:**
  - String with leading/trailing spaces.
  - String with multiple consecutive spaces between words.
  - String with a single word (result is the same word, unchanged).
  - String that is all spaces (guaranteed not to happen per constraints, but should be handled gracefully if it did — result would be empty).
- **Common Mistakes:**
  - Using `split(" ")` instead of `split("\\s+")`, which produces empty string tokens when there are multiple consecutive spaces.
  - Forgetting to trim the input first, which can leave an empty token at the start of the split array.
  - Adding a trailing space after the last word in the result.
- **Alternative Approaches:**
  - **In-place, O(1) extra space (excluding output):** Reverse the entire character array first, then reverse each word within it individually, and finally clean up spaces — this is the classic approach for the follow-up "solve it in-place" constraint often paired with this problem.
