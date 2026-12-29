# Compare Version Numbers

## Problem Description

Given two version numbers `version1` and `version2`, compare them. Version numbers consist of one or more revisions joined by a dot `'.'`. Each revision consists of digits and may contain leading zeros. Compare the revisions in order — if one version has fewer revisions, treat the missing revisions as `0`. Return `1` if `version1 > version2`, `-1` if `version1 < version2`, and `0` if they are equal.

**Constraints:**
- 1 <= version1.length, version2.length <= 500
- `version1` and `version2` only contain digits and `'.'`
- Every revision consists of at least one character
- Revisions do not have leading zeroes when interpreted as an integer (leading zeros may appear literally but shouldn't affect numeric comparison)

---

## Examples

### Example 1:
```
Input: version1 = "1.01", version2 = "1.001"
Output: 0
Explanation: Ignoring leading zeroes, "01" and "001" both represent the same number 1.
```

### Example 2:
```
Input: version1 = "1.0", version2 = "1.0.0"
Output: 0
Explanation: Missing revisions in version1 are treated as "0". version1's third revision is implicitly "0".
```

### Example 3:
```
Input: version1 = "0.1", version2 = "1.1"
Output: -1
Explanation: version1's first revision (0) is less than version2's first revision (1).
```

---

## Approach/Intuition

- Split both version strings by `'.'` into arrays of revision strings.
- Compare revisions index by index, converting each to an integer to ignore leading zeros.
- If one version runs out of revisions before the other, treat the missing revision as `0`.
- Return as soon as a difference is found; if all compared revisions are equal, the versions are equal.

**Key Insight:** Converting each revision segment to an integer automatically strips leading zeros and enables numeric (not lexicographic) comparison, which is essential since `"01"` and `"1"` must compare equal.

---

## Algorithm Steps

1. Split `version1` and `version2` on `"\\."` into `parts1` and `parts2`.
2. Let `maxLength = max(parts1.length, parts2.length)`.
3. For `i` from 0 to `maxLength - 1`:
   - `rev1 = i < parts1.length ? Integer.parseInt(parts1[i]) : 0`.
   - `rev2 = i < parts2.length ? Integer.parseInt(parts2[i]) : 0`.
   - If `rev1 != rev2`, return `rev1 > rev2 ? 1 : -1`.
4. If all revisions matched, return `0`.

---

## Java Solution

```java
class Solution {
    public int compareVersion(String version1, String version2) {
        String[] parts1 = version1.split("\\.");
        String[] parts2 = version2.split("\\.");

        int maxLength = Math.max(parts1.length, parts2.length);

        for (int i = 0; i < maxLength; i++) {
            // Missing revisions default to 0
            int rev1 = i < parts1.length ? Integer.parseInt(parts1[i]) : 0;
            int rev2 = i < parts2.length ? Integer.parseInt(parts2[i]) : 0;

            if (rev1 != rev2) {
                return rev1 > rev2 ? 1 : -1;
            }
        }

        return 0;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n + m)
- Where n and m are the lengths of `version1` and `version2`; splitting and parsing each revision takes time proportional to the string length.

**Space Complexity:** O(n + m)
- The `split` operation creates arrays holding all revision substrings.

---

## Additional Notes

- **Edge Cases:**
  - Versions with different numbers of revisions (e.g., `"1.0"` vs `"1"`).
  - Revisions with leading zeros (e.g., `"1.001"` vs `"1.1"`).
  - Trailing zero revisions (e.g., `"1.0.0.0"` vs `"1"` should be equal).
- **Common Mistakes:**
  - Comparing revisions as strings instead of integers (fails for leading zeros, e.g., `"01"` vs `"1"`).
  - Not handling the case where one version has more revisions than the other.
  - Using `split(".")` directly without escaping — `"."` is a regex special character and must be escaped as `"\\."`.
- **Alternative Approaches:**
  - Two-pointer approach that walks through both strings character by character, extracting one revision at a time without using `split`, avoiding the overhead of creating intermediate arrays.
