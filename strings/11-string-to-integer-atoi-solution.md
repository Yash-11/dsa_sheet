# String to Integer (atoi)

## Problem Description

Implement the `myAtoi(string s)` function, which converts a string to a 32-bit signed integer, following these rules:
1. Skip leading whitespace.
2. Optionally read a `'+'` or `'-'` sign.
3. Read digits until a non-digit character or the end of the string.
4. If no digits were read, return 0.
5. Clamp the result to the 32-bit signed integer range `[-2^31, 2^31 - 1]`.

**Constraints:**
- 0 <= s.length <= 200
- `s` consists of English letters, digits, `' '`, `'+'`, `'-'`, and `'.'`

---

## Examples

### Example 1:
```
Input: s = "42"
Output: 42
Explanation: Straightforward numeric string.
```

### Example 2:
```
Input: s = "   -42"
Output: -42
Explanation: Leading whitespace is skipped, then a negative sign, then digits.
```

### Example 3:
```
Input: s = "4193 with words"
Output: 4193
Explanation: Parsing stops at the first non-digit character after the number.
```

### Example 4:
```
Input: s = "words and 987"
Output: 0
Explanation: The first non-whitespace character is not a digit or sign, so parsing stops immediately.
```

---

## Approach/Intuition

- Simulate the parsing rules step by step exactly as a real `atoi` function would.
- Use a `long` (or track overflow manually) while accumulating digits to safely detect overflow before clamping to `int` range.
- Stop as soon as a non-digit character is encountered.

**Key Insight:** The tricky part isn't the digit parsing itself — it's carefully handling whitespace, an optional sign, early termination on invalid characters, and overflow clamping, all in the right order.

---

## Algorithm Steps

1. Initialize `index = 0`, `sign = 1`, `result = 0L` (long to avoid overflow during accumulation).
2. Skip leading whitespace characters.
3. If the current character is `'+'` or `'-'`, record the sign and advance the index.
4. While the current character is a digit:
   - `result = result * 10 + digit`.
   - If `result * sign` exceeds `Integer.MAX_VALUE`, clamp and return `Integer.MAX_VALUE`.
   - If `result * sign` is less than `Integer.MIN_VALUE`, clamp and return `Integer.MIN_VALUE`.
   - Advance the index.
5. Return `(int) (result * sign)`.

---

## Java Solution

```java
class Solution {
    public int myAtoi(String s) {
        int index = 0, n = s.length();
        int sign = 1;
        long result = 0;

        // Step 1: skip leading whitespace
        while (index < n && s.charAt(index) == ' ') {
            index++;
        }

        // Step 2: optional sign
        if (index < n && (s.charAt(index) == '+' || s.charAt(index) == '-')) {
            sign = (s.charAt(index) == '-') ? -1 : 1;
            index++;
        }

        // Step 3: read digits and accumulate, checking overflow as we go
        while (index < n && Character.isDigit(s.charAt(index))) {
            int digit = s.charAt(index) - '0';
            result = result * 10 + digit;

            if (sign == 1 && result > Integer.MAX_VALUE) {
                return Integer.MAX_VALUE;
            }
            if (sign == -1 && -result < Integer.MIN_VALUE) {
                return Integer.MIN_VALUE;
            }

            index++;
        }

        return (int) (result * sign);
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Single linear scan through the string.

**Space Complexity:** O(1)
- Only a few scalar variables are used.

---

## Additional Notes

- **Edge Cases:**
  - Empty string or string of only whitespace (return 0).
  - String starting with a sign but no digits after it (return 0), e.g. `"+"`.
  - Overflow cases like `"91283472332"` (clamp to `Integer.MAX_VALUE`).
  - Leading zeros, e.g. `"0032"` (should parse to 32).
  - Non-numeric leading characters, e.g. `"words 987"` (return 0).
- **Common Mistakes:**
  - Checking for overflow after casting to `int` (too late — the overflow has already happened and wrapped around).
  - Not stopping parsing at the first non-digit character after digits have started.
  - Allowing more than one sign character or a sign after digits have begun.
- **Alternative Approaches:**
  - Use `Long.parseLong` after manually validating/extracting the numeric substring with a regex, then clamp — less "from scratch" but functionally equivalent.
