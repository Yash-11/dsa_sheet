# Count and Say

## Problem Description

The "count-and-say" sequence is defined by the recursive formula:
- `countAndSay(1) = "1"`
- `countAndSay(n)` is obtained by "saying" the digits of `countAndSay(n-1)`, where consecutive same digits are grouped and described as `<count><digit>`.

Given a positive integer `n`, return the `n`th term of the count-and-say sequence.

**Constraints:**
- 1 <= n <= 30

---

## Examples

### Example 1:
```
Input: n = 1
Output: "1"
Explanation: This is the base case.
```

### Example 2:
```
Input: n = 4
Output: "1211"
Explanation:
countAndSay(1) = "1"
countAndSay(2) = "11" (one 1)
countAndSay(3) = "21" (two 1s)
countAndSay(4) = "1211" (one 2, one 1)
```

---

## Approach/Intuition

- Build the sequence iteratively starting from `"1"`, generating each term from the previous one.
- For each term, scan it left to right, grouping consecutive identical digits and appending `<count><digit>` to the next term.

**Key Insight:** Each term only depends on the immediately preceding term, so an iterative run-length encoding pass (n-1 times) is simpler and avoids the overhead of recursion.

---

## Algorithm Steps

1. Start with `result = "1"`.
2. Repeat `n - 1` times:
   - Build the next term by run-length encoding `result`:
     - Scan through `result`, counting consecutive equal characters.
     - Append `count` followed by the character to a `StringBuilder`.
   - Set `result` to this newly built string.
3. Return `result`.

---

## Java Solution

```java
class Solution {
    public String countAndSay(int n) {
        String result = "1";

        for (int i = 1; i < n; i++) {
            result = nextTerm(result);
        }

        return result;
    }

    // Generates the next term by run-length encoding the current term
    private String nextTerm(String s) {
        StringBuilder sb = new StringBuilder();
        int i = 0;
        int n = s.length();

        while (i < n) {
            char current = s.charAt(i);
            int count = 0;

            // Count how many times 'current' repeats consecutively
            while (i < n && s.charAt(i) == current) {
                count++;
                i++;
            }

            sb.append(count).append(current);
        }

        return sb.toString();
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n * m)
- Where `m` is the length of the longest term generated (which grows roughly geometrically but stays small for n <= 30). We generate n-1 terms, each taking time proportional to its length.

**Space Complexity:** O(m)
- We only keep the current term and build the next one; `m` is the length of the longest term in the sequence.

---

## Additional Notes

- **Edge Cases:**
  - `n = 1` (should return `"1"` immediately without any transformation).
  - Terms with long runs of the same digit.
- **Common Mistakes:**
  - Off-by-one in the loop count (should run `n - 1` times starting from `"1"`).
  - Forgetting that "say" groups **consecutive** equal digits, not all occurrences of a digit.
- **Alternative Approaches:**
  - Recursive implementation: `countAndSay(n) = encode(countAndSay(n-1))` — equivalent but uses call stack space.
