# Valid Palindrome

## Problem Description

Given a string `s`, determine if it is a palindrome, considering only alphanumeric characters and ignoring cases. Return `true` if `s` is a palindrome, `false` otherwise.

**Constraints:**
- 1 <= s.length <= 2 * 10^5
- `s` consists only of printable ASCII characters

---

## Examples

### Example 1:
```
Input: s = "A man, a plan, a canal: Panama"
Output: true
Explanation: "amanaplanacanalpanama" is a palindrome after removing non-alphanumeric characters and lowercasing.
```

### Example 2:
```
Input: s = "race a car"
Output: false
Explanation: "raceacar" is not a palindrome.
```

### Example 3:
```
Input: s = " "
Output: true
Explanation: After removing non-alphanumeric characters, s becomes an empty string, which is a palindrome by convention.
```

---

## Approach/Intuition

- Use **two pointers** starting from both ends of the string.
- Skip characters that are not alphanumeric.
- Compare the lowercase versions of the two characters; mismatch means not a palindrome.
- This avoids building a new cleaned string, saving space.

**Key Insight:** You don't need to preprocess the string into a new clean array — filtering can be done on the fly while moving pointers inward.

---

## Algorithm Steps

1. Initialize `left = 0`, `right = s.length - 1`.
2. While `left < right`:
   - Move `left` forward while `s[left]` is not alphanumeric.
   - Move `right` backward while `s[right]` is not alphanumeric.
   - If `left < right` and `toLowerCase(s[left]) != toLowerCase(s[right])`, return `false`.
   - Move `left++`, `right--`.
3. Return `true` if the loop completes without mismatches.

---

## Java Solution

```java
class Solution {
    public boolean isPalindrome(String s) {
        int left = 0, right = s.length() - 1;

        while (left < right) {
            // Skip non-alphanumeric characters from the left
            while (left < right && !Character.isLetterOrDigit(s.charAt(left))) {
                left++;
            }
            // Skip non-alphanumeric characters from the right
            while (left < right && !Character.isLetterOrDigit(s.charAt(right))) {
                right--;
            }

            // Compare lowercase characters
            if (Character.toLowerCase(s.charAt(left)) != Character.toLowerCase(s.charAt(right))) {
                return false;
            }

            left++;
            right--;
        }

        return true;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Each character is visited at most once by the two pointers combined.

**Space Complexity:** O(1)
- No extra data structures are used; only pointer variables.

---

## Additional Notes

- **Edge Cases:**
  - Empty string or string with only non-alphanumeric characters (result is `true`).
  - Single character string.
  - Strings with mixed case and punctuation.
- **Common Mistakes:**
  - Forgetting to compare case-insensitively.
  - Not handling `left < right` bounds while skipping characters (infinite loop risk).
- **Alternative Approaches:**
  - Build a cleaned, lowercased string and compare it to its reverse — O(n) space but simpler to reason about.
