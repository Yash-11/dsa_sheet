# Square root of a number using binary search

## Problem Description

Given a non-negative integer `x`, compute and return the integer square root of `x` (i.e., `floor(sqrt(x))`). You must not use built-in exponent functions like `Math.pow` or `Math.sqrt`.

**Constraints:**
- 0 <= x <= 2^31 - 1

---

## Examples

### Example 1:
```
Input: x = 4
Output: 2
```

### Example 2:
```
Input: x = 8
Output: 2
Explanation: sqrt(8) ≈ 2.828, floor is 2.
```

---

## Approach/Intuition

- The function `f(i) = i * i` is monotonically increasing for `i >= 0`, which means we can binary search for the largest `i` such that `i * i <= x`.
- Search space: `low = 0`, `high = x` (can be tightened to `high = x/2 + 1` for `x > 1`, but `x` itself works as a safe upper bound).
- At each step, check `mid * mid` against `x`:
  - If `mid * mid <= x`, `mid` could be the answer or the answer could be larger — record it and search right.
  - Otherwise, search left.
- Use `long` for the multiplication to avoid integer overflow since `x` can be up to `2^31 - 1`.

**Key Insight:** "Binary search on the answer" — instead of searching for a value directly in an array, we search over the range of possible answers and use a monotonic predicate (`mid*mid <= x`) to guide the search.

---

## Algorithm Steps

1. If `x < 2`, return `x` directly (handles 0 and 1).
2. Initialize `low = 1`, `high = x`, `answer = 0`.
3. While `low <= high`:
   - `mid = low + (high - low) / 2`.
   - If `mid * mid <= x` (using long arithmetic), set `answer = mid` and `low = mid + 1`.
   - Else, `high = mid - 1`.
4. Return `answer`.

---

## Java Solution

```java
class Solution {
    public int mySqrt(int x) {
        if (x < 2) {
            return x; // sqrt(0)=0, sqrt(1)=1
        }

        long low = 1, high = x;
        long answer = 0;

        while (low <= high) {
            long mid = low + (high - low) / 2;
            long square = mid * mid;

            if (square <= x) {
                answer = mid;   // mid is a valid candidate, try for a larger one
                low = mid + 1;
            } else {
                high = mid - 1;
            }
        }

        return (int) answer;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(log x)
- Binary search halves the search range each iteration.

**Space Complexity:** O(1)
- Only a few variables are used.

---

## Additional Notes

- **Edge Cases:**
  - `x = 0` → return 0.
  - `x = 1` → return 1.
  - Large `x` close to `2^31 - 1` → requires `long` arithmetic to avoid overflow in `mid * mid`.

- **Common Mistakes:**
  - Using `int` for `mid * mid`, which overflows for large `x` and produces incorrect comparisons.
  - Off-by-one errors in returning the floor value instead of accidentally rounding up.

- **Alternative Approaches:**
  - Newton's Method: iteratively refine `x_{n+1} = (x_n + x/x_n) / 2` starting from a guess — converges faster (quadratic convergence) but is slightly more complex to bound correctly for integer results.
