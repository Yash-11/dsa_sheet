# Zigzag Conversion

## Problem Description

The string `s` is written in a zigzag pattern on a given number of rows `numRows`, then read row by row to produce a new string. Given a string `s` and an integer `numRows`, return the string read line by line after this zigzag conversion.

**Constraints:**
- 1 <= s.length <= 1000
- `s` consists of English letters, `','`, and `'.'`
- 1 <= numRows <= 1000

---

## Examples

### Example 1:
```
Input: s = "PAYPALISHIRING", numRows = 3
Output: "PAHNAPLSIIGYIR"
Explanation:
P   A   H   N
A P L S I I G
Y   I   R
Reading row by row: "PAHN" + "APLSIIG" + "YIR" = "PAHNAPLSIIGYIR"
```

### Example 2:
```
Input: s = "PAYPALISHIRING", numRows = 4
Output: "PINALSIGYAHRPI"
Explanation:
P     I    N
A   L S  I G
Y A   H R
P     I
```

### Example 3:
```
Input: s = "A", numRows = 1
Output: "A"
Explanation: With only one row, the string is unchanged.
```

---

## Approach/Intuition

- Rather than simulating a 2D grid, track which **row** each character belongs to as we scan `s` left to right.
- The row index moves down from 0 to `numRows - 1`, then bounces back up to 0, repeating (a "zigzag" of direction).
- Maintain one `StringBuilder` per row; append each character to its row's builder as we go.
- Finally, concatenate all row builders in order.

**Key Insight:** The zigzag pattern is really just a direction flag (`down` or `up`) that flips whenever the row index hits the top (`0`) or bottom (`numRows - 1`) boundary — no need to compute exact 2D coordinates.

---

## Algorithm Steps

1. If `numRows == 1`, return `s` unchanged (no zigzagging possible).
2. Create an array of `numRows` `StringBuilder`s.
3. Initialize `currentRow = 0` and `goingDown = false`.
4. For each character `c` in `s`:
   - Append `c` to `rows[currentRow]`.
   - If `currentRow == 0` or `currentRow == numRows - 1`, flip `goingDown`.
   - Move `currentRow` by `+1` if `goingDown`, else `-1`.
5. Concatenate all `rows` builders into the final result and return it.

---

## Java Solution

```java
class Solution {
    public String convert(String s, int numRows) {
        if (numRows == 1) {
            return s;
        }

        StringBuilder[] rows = new StringBuilder[numRows];
        for (int i = 0; i < numRows; i++) {
            rows[i] = new StringBuilder();
        }

        int currentRow = 0;
        boolean goingDown = false;

        for (char c : s.toCharArray()) {
            rows[currentRow].append(c);

            // Flip direction at the top or bottom row
            if (currentRow == 0 || currentRow == numRows - 1) {
                goingDown = !goingDown;
            }

            currentRow += goingDown ? 1 : -1;
        }

        StringBuilder result = new StringBuilder();
        for (StringBuilder row : rows) {
            result.append(row);
        }

        return result.toString();
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Each character is processed exactly once (appended to exactly one row).

**Space Complexity:** O(n)
- The row builders collectively hold all `n` characters; the output string is also O(n).

---

## Additional Notes

- **Edge Cases:**
  - `numRows == 1` (return the string as-is; no zigzag occurs).
  - `numRows >= s.length()` (each character goes to its own row going straight down; result equals input).
  - Single character string.
- **Common Mistakes:**
  - Forgetting to handle `numRows == 1` specially (division by zero or index errors can occur if the direction-flip logic assumes at least 2 rows).
  - Miscomputing the direction flip condition (should flip at both row 0 and row `numRows - 1`).
- **Alternative Approaches:**
  - **Mathematical/formula-based:** Directly compute, for each row, which indices of `s` belong to it using the cycle length `2 * numRows - 2`, then build the result — avoids simulating character-by-character but is more complex to derive.
