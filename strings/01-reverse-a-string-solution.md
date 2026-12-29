# Reverse a String

## Problem Description

Write a function that reverses a string. The input string is given as an array of characters `s`. You must do this by modifying the input array in-place with O(1) extra memory.

**Constraints:**
- 1 <= s.length <= 10^5
- `s[i]` is a printable ASCII character

---

## Examples

### Example 1:
```
Input: s = ["h","e","l","l","o"]
Output: ["o","l","l","e","h"]
Explanation: The characters are reversed in place.
```

### Example 2:
```
Input: s = ["H","a","n","n","a","h"]
Output: ["h","a","n","n","a","H"]
Explanation: Palindrome-like input still reverses correctly.
```

---

## Approach/Intuition

- Use the **two-pointer technique**: one pointer starts at the beginning, the other at the end.
- Swap the characters at the two pointers, then move them toward each other.
- Stop when the pointers meet or cross — the whole array is reversed with no extra space.

**Key Insight:** Reversal only requires swapping mirrored pairs; you never need to look at the same index twice.

---

## Algorithm Steps

1. Initialize `left = 0` and `right = s.length - 1`.
2. While `left < right`:
   - Swap `s[left]` and `s[right]`.
   - Increment `left`, decrement `right`.
3. Return once the pointers meet/cross (array is reversed in place).

---

## Java Solution

```java
class Solution {
    public void reverseString(char[] s) {
        int left = 0, right = s.length - 1;

        while (left < right) {
            // Swap characters at left and right
            char temp = s[left];
            s[left] = s[right];
            s[right] = temp;

            left++;
            right--;
        }
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Each element is visited once as the pointers move toward each other.

**Space Complexity:** O(1)
- Reversal happens in place with only two extra pointer variables.

---

## Additional Notes

- **Edge Cases:**
  - Single character string (loop never executes).
  - Even vs odd length strings (odd length leaves the middle character untouched, which is correct).
- **Common Mistakes:**
  - Using extra array/StringBuilder when in-place is required.
  - Off-by-one errors in pointer boundaries.
- **Alternative Approaches:**
  - Recursive swap of first/last characters (uses O(n) call stack space).
