# Roman to Integer

## Problem Description

Roman numerals are represented by seven symbols: `I` (1), `V` (5), `X` (10), `L` (50), `C` (100), `D` (500), `M` (1000). Given a roman numeral, convert it to an integer. Note that when a smaller value precedes a larger value (e.g., `IV`, `IX`), it is subtracted rather than added.

**Constraints:**
- 1 <= s.length <= 15
- `s` contains only the characters `('I', 'V', 'X', 'L', 'C', 'D', 'M')`
- It is guaranteed that `s` is a valid roman numeral in the range [1, 3999]

---

## Examples

### Example 1:
```
Input: s = "III"
Output: 3
Explanation: I + I + I = 3
```

### Example 2:
```
Input: s = "LVIII"
Output: 58
Explanation: L = 50, V = 5, III = 3 → 50 + 5 + 3 = 58
```

### Example 3:
```
Input: s = "MCMXCIV"
Output: 1994
Explanation: M = 1000, CM = 900, XC = 90, IV = 4 → 1000 + 900 + 90 + 4 = 1994
```

---

## Approach/Intuition

- Map each roman symbol to its integer value.
- Scan the string left to right, comparing the current symbol's value with the next symbol's value.
- If the current value is **less than** the next value, it's a subtractive case (like `IV`), so subtract it instead of adding.
- Otherwise, add it normally.

**Key Insight:** The subtractive rule only ever applies to the current-vs-next-symbol comparison, so a single left-to-right pass with a one-symbol lookahead is sufficient — no need to special-case specific pairs like "IV" or "IX" explicitly.

---

## Algorithm Steps

1. Build a map of roman symbols to integer values.
2. Initialize `result = 0`.
3. For each index `i` from 0 to n-1:
   - Get `current = value(s[i])`.
   - If `i + 1 < n` and `current < value(s[i+1])`, subtract `current` from `result`.
   - Otherwise, add `current` to `result`.
4. Return `result`.

---

## Java Solution

```java
class Solution {
    public int romanToInt(String s) {
        Map<Character, Integer> values = new HashMap<>();
        values.put('I', 1);
        values.put('V', 5);
        values.put('X', 10);
        values.put('L', 50);
        values.put('C', 100);
        values.put('D', 500);
        values.put('M', 1000);

        int result = 0;
        int n = s.length();

        for (int i = 0; i < n; i++) {
            int current = values.get(s.charAt(i));

            // If current value is less than the next symbol's value, subtract it
            if (i + 1 < n && current < values.get(s.charAt(i + 1))) {
                result -= current;
            } else {
                result += current;
            }
        }

        return result;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Single pass through the string with O(1) map lookups.

**Space Complexity:** O(1)
- The symbol-value map has a fixed size of 7 entries regardless of input.

---

## Additional Notes

- **Edge Cases:**
  - Single-character input (e.g., `"I"`).
  - Numbers with multiple subtractive pairs (e.g., `"MCMXCIV"`).
  - Largest valid value `"MMMCMXCIX"` (3999).
- **Common Mistakes:**
  - Hardcoding only the six standard subtractive pairs instead of the general "current < next" rule.
  - Off-by-one errors when looking ahead at `s[i+1]`.
- **Alternative Approaches:**
  - Replace known subtractive substrings (`"IV"`, `"IX"`, `"XL"`, `"XC"`, `"CD"`, `"CM"`) with placeholder values before summing — less elegant but also valid.
