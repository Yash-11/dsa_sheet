# Valid Perfect Square

## Problem Description

Given a positive integer `num`, return `true` if `num` is a perfect square, or `false` otherwise. You must not use any built-in library function such as `Math.sqrt`.

**Constraints:**
- 1 <= num <= 2^31 - 1

---

## Examples

### Example 1:
```
Input: num = 16
Output: true
Explanation: 4 * 4 = 16.
```

### Example 2:
```
Input: num = 14
Output: false
Explanation: No integer i satisfies i*i = 14.
```

---

## Approach/Intuition

- Similar to computing an integer square root: binary search over candidate values `i` in `[1, num]` using the monotonic predicate `i * i <= num`.
- Find the largest `i` such that `i * i <= num` (same as `mySqrt`), then check if `i * i == num` exactly.
- Use `long` arithmetic to avoid overflow when squaring values up to `~46341` (sqrt of `2^31 - 1`), though the intermediate `mid` itself can be large before narrowing, so `long` is the safe choice throughout.

**Key Insight:** A perfect square check is just "compute floor(sqrt(num)) and verify its square equals num" — no new algorithmic idea beyond the integer square root binary search.

---

## Algorithm Steps

1. If `num < 2`, return `true` (0 and 1 are perfect squares; num is positive so practically just `num == 1`).
2. Initialize `low = 1`, `high = num`.
3. While `low <= high`:
   - `mid = low + (high - low) / 2`.
   - Compute `square = mid * mid` (as long).
   - If `square == num`, return `true`.
   - If `square < num`, `low = mid + 1`.
   - Else, `high = mid - 1`.
4. If the loop finishes without finding an exact match, return `false`.

---

## Java Solution

```java
class Solution {
    public boolean isPerfectSquare(int num) {
        if (num < 2) {
            return true;
        }

        long low = 1, high = num;

        while (low <= high) {
            long mid = low + (high - low) / 2;
            long square = mid * mid;

            if (square == num) {
                return true;
            } else if (square < num) {
                low = mid + 1;
            } else {
                high = mid - 1;
            }
        }

        return false;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(log num)
- Standard binary search over the range `[1, num]`.

**Space Complexity:** O(1)
- Only a few variables are used.

---

## Additional Notes

- **Edge Cases:**
  - `num = 1` → perfect square (1*1=1).
  - Large `num` near `2^31 - 1` → requires `long` arithmetic to avoid overflow.
  - `num` just below or above a perfect square (e.g., 15 or 17 vs 16).

- **Common Mistakes:**
  - Using `int` for `mid * mid`, causing overflow and incorrect comparisons.
  - Forgetting the exact-match check (`square == num`) and only checking `<=`, which would answer a different question (integer sqrt) rather than "is it a perfect square."

- **Alternative Approaches:**
  - Sum of odd numbers: a perfect square `n²` equals the sum of the first `n` odd numbers (1+3+5+...). Repeatedly subtract consecutive odd numbers from `num` until it reaches 0 (perfect square) or goes negative (not) — O(sqrt(num)) time, slower than binary search for large inputs.
