# Encode and Decode Strings

## Problem Description

Design an algorithm to encode a list of strings into a single string, and decode that single string back into the original list of strings. The encoding must handle strings containing any characters, including delimiters you might otherwise use (like commas or special symbols).

**Constraints:**
- 0 <= strs.length <= 200
- 0 <= strs[i].length <= 200
- `strs[i]` can contain any possible UTF-8 character, including delimiters like `,` and `#`

---

## Examples

### Example 1:
```
Input: ["neet","code","love","you"]
Output after encode then decode: ["neet","code","love","you"]
Explanation: encode(strs) produces a single string; decode(encode(strs)) reconstructs the original list.
```

### Example 2:
```
Input: ["we","say",":","yes"]
Output after encode then decode: ["we","say",":","yes"]
Explanation: Even though ":" could look like a delimiter, the encoding scheme handles it safely.
```

---

## Approach/Intuition

- A naive approach using a simple delimiter (like a comma) breaks if any string itself contains that delimiter.
- **Length-prefixing** solves this robustly: encode each string as `<length>#<string>`. Since the length is known exactly, decoding can jump directly to the boundary without ambiguity, regardless of what characters the string contains.

**Key Insight:** By storing the exact length before each string, the decoder never needs to "guess" where a string ends — it reads the length, consumes exactly that many characters, and moves on. This makes the encoding delimiter-safe for arbitrary content.

---

## Algorithm Steps

**Encode:**
1. For each string in the list, append `length + "#" + string` to a result builder.
2. Return the concatenated result.

**Decode:**
1. Initialize `i = 0`.
2. While `i < s.length()`:
   - Find the position `j` of the next `'#'` starting from `i`.
   - Parse the length as `Integer.parseInt(s.substring(i, j))`.
   - Extract the next `length` characters starting right after `j` as one decoded string.
   - Move `i` to just past that substring.
3. Return the list of decoded strings.

---

## Java Solution

```java
class Codec {

    // Encodes a list of strings to a single string.
    public String encode(List<String> strs) {
        StringBuilder sb = new StringBuilder();

        for (String s : strs) {
            // Prefix each string with its length and a delimiter
            sb.append(s.length()).append('#').append(s);
        }

        return sb.toString();
    }

    // Decodes a single string back to a list of strings.
    public List<String> decode(String s) {
        List<String> result = new ArrayList<>();
        int i = 0;

        while (i < s.length()) {
            // Find the delimiter that separates the length prefix from the string
            int j = i;
            while (s.charAt(j) != '#') {
                j++;
            }

            int length = Integer.parseInt(s.substring(i, j));
            String str = s.substring(j + 1, j + 1 + length);
            result.add(str);

            i = j + 1 + length;
        }

        return result;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Where n is the total number of characters across all strings. Both encode and decode make a single linear pass.

**Space Complexity:** O(n)
- The encoded string and the decoded list both take space proportional to the total character count (plus small length-prefix overhead).

---

## Additional Notes

- **Edge Cases:**
  - Empty list of strings (encode returns `""`, decode of `""` returns an empty list).
  - Strings containing the delimiter character `'#'` or digits (handled correctly since length-prefixing doesn't rely on scanning for a unique delimiter within the string body).
  - Empty strings within the list (encoded as `"0#"`).
- **Common Mistakes:**
  - Using a single delimiter character (e.g., comma) to join strings — breaks when a string contains that character.
  - Off-by-one errors when computing substring boundaries during decode.
- **Alternative Approaches:**
  - Escape special characters (e.g., escape `#` and digits) and use a fixed delimiter — more fragile and error-prone than length-prefixing.
  - Use a non-printable/rare control character as delimiter — works in practice but isn't guaranteed safe for truly arbitrary input.
