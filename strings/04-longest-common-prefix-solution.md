# Longest Common Prefix

## Problem Description

Write a function to find the longest common prefix string amongst an array of strings. If there is no common prefix, return an empty string `""`.

**Constraints:**
- 1 <= strs.length <= 200
- 0 <= strs[i].length <= 200
- `strs[i]` consists of only lowercase English letters (if it is non-empty)

---

## Examples

### Example 1:
```
Input: strs = ["flower","flow","flight"]
Output: "fl"
Explanation: "fl" is the longest prefix common to all three strings.
```

### Example 2:
```
Input: strs = ["dog","racecar","car"]
Output: ""
Explanation: There is no common prefix among the input strings.
```

---

## Approach/Intuition

- Treat the first string as the candidate prefix.
- Compare it against every other string, shrinking the candidate whenever a mismatch is found.
- Once the candidate no longer matches, trim it down until it does (or becomes empty).

**Key Insight:** The longest common prefix can never be longer than the shortest string in the array, and it can only shrink as we compare against more strings — it never grows.

---

## Algorithm Steps

1. If the array is empty, return `""`.
2. Set `prefix = strs[0]`.
3. For each subsequent string `strs[i]` (i = 1 to n-1):
   - While `strs[i]` does not start with `prefix`, remove the last character of `prefix`.
   - If `prefix` becomes empty, return `""` immediately.
4. Return `prefix` after checking all strings.

---

## Java Solution

```java
class Solution {
    public String longestCommonPrefix(String[] strs) {
        if (strs == null || strs.length == 0) {
            return "";
        }

        String prefix = strs[0];

        for (int i = 1; i < strs.length; i++) {
            // Shrink prefix until strs[i] starts with it
            while (!strs[i].startsWith(prefix)) {
                prefix = prefix.substring(0, prefix.length() - 1);
                if (prefix.isEmpty()) {
                    return "";
                }
            }
        }

        return prefix;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(S)
- S is the sum of all characters in all strings; in the worst case, each character is compared once via `startsWith`/`substring` operations.

**Space Complexity:** O(1)
- Excluding the output, only the `prefix` string is stored (ignoring the space used by `substring`, which is O(m) per call but bounded by input size).

---

## Additional Notes

- **Edge Cases:**
  - Empty array of strings.
  - Array containing an empty string (result is immediately `""`).
  - Single string in the array (the whole string is the answer).
- **Common Mistakes:**
  - Not handling the case where `prefix` becomes empty during shrinking (causing an out-of-bounds substring call).
  - Comparing only the first two strings instead of all of them.
- **Alternative Approaches:**
  - **Vertical scanning:** Compare characters column by column across all strings, stopping at the first mismatch — often more cache-friendly.
  - **Divide and conquer:** Recursively find LCP of left and right halves of the array, then LCP of the two results.
  - **Binary search:** Binary search on the length of the prefix, checking feasibility with `startsWith`.
