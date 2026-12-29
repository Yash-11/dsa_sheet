# Multiply Strings

## Problem Description

Given two non-negative integers `num1` and `num2` represented as strings, return the product of `num1` and `num2`, also represented as a string. You must not use any built-in library for handling large integers (such as `BigInteger`) directly, and you must not convert the inputs to integers directly.

**Constraints:**
- 1 <= num1.length, num2.length <= 200
- `num1` and `num2` consist of digits only
- Neither `num1` nor `num2` contains any leading zero, except the number `0` itself

---

## Examples

### Example 1:
```
Input: num1 = "2", num2 = "3"
Output: "6"
Explanation: 2 * 3 = 6
```

### Example 2:
```
Input: num1 = "123", num2 = "456"
Output: "56088"
Explanation: 123 * 456 = 56088
```

---

## Approach/Intuition

- Simulate manual grade-school multiplication using an array to hold intermediate digit products.
- If `num1` has length `m` and `num2` has length `n`, the product has at most `m + n` digits.
- When multiplying `num1[i]` (from the right, i.e., position `m-1-i`) by `num2[j]`, the result contributes to positions `i + j` and `i + j + 1` in the result array (thinking of indices from the most significant digit).
- Accumulate all partial products into the result array, then handle carries, and finally convert to a string while stripping leading zeros.

**Key Insight:** In an `m`-digit times `n`-digit multiplication, digit `i` (from the right) of `num1` times digit `j` (from the right) of `num2` always lands at result positions `i + j` (low digit) and `i + j + 1` (carry digit) when the result array is indexed from the most significant digit as `result[m + n - 1 - (i + j)]` — this lets us accumulate products in a single pass without repeated string concatenation.

---

## Algorithm Steps

1. If either `num1` or `num2` is `"0"`, return `"0"` immediately.
2. Create an `int[]` array `result` of size `m + n`, initialized to 0.
3. For `i` from `m - 1` down to `0` (digit of num1, from least significant):
   - For `j` from `n - 1` down to `0` (digit of num2, from least significant):
     - `mul = (num1[i] - '0') * (num2[j] - '0')`.
     - `p1 = i + j`, `p2 = i + j + 1` (positions in `result`, indexed from the most significant digit).
     - `sum = mul + result[p2]`.
     - `result[p2] = sum % 10`.
     - `result[p1] += sum / 10`.
4. Build the final string from `result`, skipping any leading zeros.
5. Return the resulting string (or `"0"` if everything was zero).

---

## Java Solution

```java
class Solution {
    public String multiply(String num1, String num2) {
        if (num1.equals("0") || num2.equals("0")) {
            return "0";
        }

        int m = num1.length(), n = num2.length();
        int[] result = new int[m + n];

        for (int i = m - 1; i >= 0; i--) {
            for (int j = n - 1; j >= 0; j--) {
                int mul = (num1.charAt(i) - '0') * (num2.charAt(j) - '0');

                int p1 = i + j;       // Position for the carry digit
                int p2 = i + j + 1;   // Position for the current digit

                int sum = mul + result[p2];

                result[p2] = sum % 10;
                result[p1] += sum / 10;
            }
        }

        StringBuilder sb = new StringBuilder();
        for (int digit : result) {
            // Skip leading zeros
            if (!(sb.length() == 0 && digit == 0)) {
                sb.append(digit);
            }
        }

        return sb.length() == 0 ? "0" : sb.toString();
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(m * n)
- Every pair of digits (one from each number) is multiplied exactly once.

**Space Complexity:** O(m + n)
- The `result` array holds at most `m + n` digits.

---

## Additional Notes

- **Edge Cases:**
  - Either input is `"0"` (result is `"0"`).
  - Single-digit multiplication.
  - Very large numbers (up to 200 digits each) that would overflow `long`, which is why string-based simulation is required.
- **Common Mistakes:**
  - Forgetting to strip leading zeros from the result (e.g., multiplying `"2" * "3"` might otherwise yield `"06"`).
  - Miscalculating the position indices `p1` and `p2` for where partial products land in the result array.
  - Not accumulating carries correctly across multiple `(i, j)` pairs that write to the same position.
- **Alternative Approaches:**
  - Convert to `BigInteger` and multiply directly — trivial but disallowed by the problem's constraints, and defeats the purpose of practicing manual big-number arithmetic.
