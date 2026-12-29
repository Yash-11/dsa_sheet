# Plus One

## Problem Description

You are given a large integer represented as an integer array `digits`, where each `digits[i]` is the `i`-th digit of the integer. The digits are ordered from most significant to least significant, and the integer does not contain leading zeros (except the number 0 itself).

Increment the large integer by one and return the resulting array of digits.

**Constraints:**
- 1 <= digits.length <= 100
- 0 <= digits[i] <= 9
- digits does not contain any leading 0's, except the number 0 itself

---

## Examples

### Example 1:
```
Input: digits = [1,2,3]
Output: [1,2,4]
Explanation: 123 + 1 = 124.
```

### Example 2:
```
Input: digits = [9,9,9]
Output: [1,0,0,0]
Explanation: 999 + 1 = 1000, so the array grows by one digit.
```

---

## Approach/Intuition

- Adding one only affects trailing 9's by turning them into 0's and carrying over.
- Start from the last digit; if it's less than 9, just increment it and return immediately — no carry needed.
- If it's 9, set it to 0 and move to the digit before it (carry propagates left).
- If we carry past the most significant digit (all digits were 9), we need one extra digit at the front, which will be `1` followed by all zeros.

**Key Insight:** We don't need to convert to a number and back — simulate elementary school addition with a carry, processing digits right to left.

---

## Algorithm Steps

1. Iterate `i` from the last index to the first.
2. If `digits[i] < 9`, increment it and return the array immediately (no further carry).
3. Otherwise, set `digits[i] = 0` and continue to the next digit on the left.
4. If the loop finishes (all digits were 9), create a new array of size `digits.length + 1`, set the first element to `1`, and leave the rest as `0`.

---

## Java Solution

```java
class Solution {
    public int[] plusOne(int[] digits) {
        int n = digits.length;

        // Traverse from the least significant digit
        for (int i = n - 1; i >= 0; i--) {
            if (digits[i] < 9) {
                digits[i]++;
                return digits; // no carry, we're done
            }
            digits[i] = 0; // digit was 9, becomes 0, carry continues
        }

        // All digits were 9 (e.g., 999 -> 1000)
        int[] result = new int[n + 1];
        result[0] = 1;
        return result;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- In the worst case (all 9's) we traverse the entire array once.

**Space Complexity:** O(1) extra (O(n) only in the rare case a new array is created)
- We modify the array in-place; a new array is allocated only when a carry overflows the most significant digit.

---

## Additional Notes

- **Edge Cases:**
  - Single digit array, e.g. `[9]` → `[1,0]`.
  - All digits are 9, e.g. `[9,9,9]` → `[1,0,0,0]`.
  - `[0]` → `[1]`.

- **Common Mistakes:**
  - Converting the array to a long/BigInteger — works for small inputs but doesn't scale to arbitrarily long digit arrays (up to 100 digits here, which can exceed a `long`).
  - Forgetting to handle the case where a new digit must be prepended.

- **Alternative Approaches:**
  - Use `BigInteger` to parse, add 1, and convert back to a digit array — simpler but less efficient and relies on the language's big-number support.
