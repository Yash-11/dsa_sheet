# Guess Number Higher or Lower

## Problem Description

We are playing a guessing game. The game works as follows: a number is picked between `1` and `n`. You must guess which number was picked. If you guess wrong, you'll get a hint via a pre-defined API `int guess(int num)`, which returns:
- `-1` if the picked number is lower than `num`
- `1` if the picked number is higher than `num`
- `0` if `num` is the picked number

Return the number that was picked.

**Constraints:**
- 1 <= n <= 2^31 - 1
- 1 <= pick <= n

---

## Examples

### Example 1:
```
Input: n = 10, pick = 6
Output: 6
Explanation: Binary search converges to 6 using the guess() hints.
```

### Example 2:
```
Input: n = 1, pick = 1
Output: 1
```

---

## Approach/Intuition

- Since the picked number is fixed and the range `[1, n]` is ordered, `guess(num)` acts exactly like a comparator in binary search.
- Search space: `low = 1`, `high = n`.
- At each step, call `guess(mid)`:
  - If it returns `0`, `mid` is the answer.
  - If it returns `-1` (picked number is lower), search left: `high = mid - 1`.
  - If it returns `1` (picked number is higher), search right: `low = mid + 1`.
- Use `long`/careful `int` arithmetic for `mid` to avoid overflow since `n` can be up to `2^31 - 1`.

**Key Insight:** This is textbook binary search where the "array" is implicit (the range `[1, n]`) and the comparison is provided via an external API instead of direct indexing.

---

## Algorithm Steps

1. Initialize `low = 1`, `high = n`.
2. While `low <= high`:
   - `mid = low + (high - low) / 2`.
   - Call `result = guess(mid)`.
   - If `result == 0`, return `mid`.
   - If `result < 0` (picked number is lower than mid), `high = mid - 1`.
   - Else, `low = mid + 1`.
3. (Guaranteed to find the answer within the loop given problem constraints.)

---

## Java Solution

```java
/**
 * The guess API is pre-defined, you don't need to implement it.
 * int guess(int num);
 * -1 : num is higher than the picked number
 *  1 : num is lower than the picked number
 *  0 : num is equal to the picked number
 */

public class Solution extends GuessGame {
    public int guessNumber(int n) {
        int low = 1, high = n;

        while (low <= high) {
            int mid = low + (high - low) / 2; // avoids overflow
            int result = guess(mid);

            if (result == 0) {
                return mid; // found the picked number
            } else if (result < 0) {
                high = mid - 1; // mid is higher than picked number
            } else {
                low = mid + 1;  // mid is lower than picked number
            }
        }

        return -1; // unreachable given valid constraints
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(log n)
- Standard binary search over the range `[1, n]`.

**Space Complexity:** O(1)
- Only a constant number of variables are used.

---

## Additional Notes

- **Edge Cases:**
  - `n = 1` → the only possible guess is 1.
  - Picked number at either boundary (1 or n).

- **Common Mistakes:**
  - Computing `mid = (low + high) / 2` directly, which can overflow for very large `n` close to `2^31 - 1` — use `low + (high - low) / 2` instead.
  - Confusing the sign convention of the `guess()` API's return value (some versions define -1/1 oppositely from typical comparators).

- **Alternative Approaches:**
  - Linear scan from 1 to n calling `guess()` each time — O(n), far too slow for large n; only binary search meets the implicit efficiency expectation.
