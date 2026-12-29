# Pascal's Triangle

## Problem Description

Given an integer `numRows`, return the first `numRows` of Pascal's triangle. In Pascal's triangle, each number is the sum of the two numbers directly above it (the edges of each row are always 1).

**Constraints:**
- 1 <= numRows <= 30

---

## Examples

### Example 1:
```
Input: numRows = 5
Output: [[1],[1,1],[1,2,1],[1,3,3,1],[1,4,6,4,1]]
```

### Example 2:
```
Input: numRows = 1
Output: [[1]]
```

---

## Approach/Intuition

- Each row starts and ends with `1`.
- Every interior element in row `i` at position `j` equals `row[i-1][j-1] + row[i-1][j]` (sum of the two elements above it in the previous row).
- Build the triangle row by row, using the previous row to compute the current one.

**Key Insight:** This is a direct simulation problem — no combinatorics formula is required, though `row[i][j] = C(i, j)` (binomial coefficient) is the mathematical identity underlying it.

---

## Algorithm Steps

1. Create the result list.
2. For each row index `i` from `0` to `numRows - 1`:
   - Create a new row of size `i + 1`.
   - Set the first and last elements to `1`.
   - For each interior position `j` from `1` to `i - 1`, set `row[j] = previousRow[j-1] + previousRow[j]`.
   - Add the row to the result.
3. Return the result.

---

## Java Solution

```java
import java.util.*;

class Solution {
    public List<List<Integer>> generate(int numRows) {
        List<List<Integer>> triangle = new ArrayList<>();

        for (int i = 0; i < numRows; i++) {
            List<Integer> row = new ArrayList<>(Collections.nCopies(i + 1, 1));

            // Fill interior values using the previous row
            if (i > 1) {
                List<Integer> prevRow = triangle.get(i - 1);
                for (int j = 1; j < i; j++) {
                    row.set(j, prevRow.get(j - 1) + prevRow.get(j));
                }
            }

            triangle.add(row);
        }

        return triangle;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(numRows²)
- Row `i` takes O(i) time to build, and summing over all rows gives O(numRows²) total.

**Space Complexity:** O(numRows²)
- The output itself stores all `1 + 2 + ... + numRows` elements. No extra structures are used beyond this.

---

## Additional Notes

- **Edge Cases:**
  - `numRows = 1` → output is `[[1]]`.
  - `numRows = 2` → output is `[[1],[1,1]]` (no interior elements yet).

- **Common Mistakes:**
  - Off-by-one errors when indexing the previous row's interior elements.
  - Forgetting to special-case rows 0 and 1 (they have no interior elements to compute).

- **Alternative Approaches:**
  - Compute each row directly using binomial coefficients `C(i, j) = C(i, j-1) * (i - j + 1) / j` — avoids storing all previous rows but involves careful integer arithmetic to prevent overflow/precision issues.
