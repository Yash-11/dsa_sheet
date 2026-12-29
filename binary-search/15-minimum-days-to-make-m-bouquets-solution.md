# Minimum Number of Days to Make m Bouquets

## Problem Description

Given an integer array `bloomDay`, where `bloomDay[i]` is the day the `i`-th flower blooms, and integers `m` and `k`, you need `m` bouquets, each made from `k` **adjacent** flowers that have all bloomed. Return the minimum number of days needed to make `m` bouquets, or `-1` if it's impossible.

**Constraints:**
- bloomDay.length == n
- 1 <= n <= 10^5
- 1 <= bloomDay[i] <= 10^9
- 1 <= m
- 1 <= k <= n

---

## Examples

### Example 1:
```
Input: bloomDay = [1,10,3,10,2], m = 3, k = 1
Output: 3
Explanation: By day 3, flowers at indices 0,2,4 have bloomed, giving 3 bouquets of 1 flower each.
```

### Example 2:
```
Input: bloomDay = [1,10,3,10,2], m = 3, k = 2
Output: -1
Explanation: We need 3*2=6 flowers but only have 5.
```

---

## Approach/Intuition

- If `m * k > n`, it's impossible regardless of days — return `-1` immediately.
- **Binary search on the answer (day count):** for a candidate `day`, we can check in O(n) whether it's possible to form at least `m` bouquets using flowers that bloom on or before `day`.
- The feasibility check: scan the array counting consecutive bloomed flowers (`bloomDay[i] <= day`); every time the streak reaches `k`, form a bouquet and reset the streak counter. If a flower hasn't bloomed, reset the streak to 0 (bouquets need adjacency).
- This feasibility function is monotonic: if `day` works, any larger `day` also works (more flowers have bloomed). Binary search the smallest such `day` in range `[min(bloomDay), max(bloomDay)]`.

**Key Insight:** "Minimum day such that X is achievable" is a classic binary-search-on-answer pattern — search over possible day values using a monotonic feasibility predicate instead of searching the array directly.

---

## Algorithm Steps

1. If `(long) m * k > n`, return `-1`.
2. Set `low = min(bloomDay)`, `high = max(bloomDay)`.
3. While `low < high`:
   - `mid = low + (high - low) / 2`.
   - If `canMakeBouquets(bloomDay, mid, m, k)`, `high = mid` (try to find an even earlier day).
   - Else, `low = mid + 1`.
4. Return `low`.

`canMakeBouquets(bloomDay, day, m, k)`:
1. `bouquets = 0`, `streak = 0`.
2. For each flower, if `bloomDay[i] <= day`, increment `streak`; if `streak == k`, increment `bouquets` and reset `streak = 0`. Else (not bloomed), reset `streak = 0`.
3. Return `bouquets >= m`.

---

## Java Solution

```java
class Solution {
    public int minDays(int[] bloomDay, int m, int k) {
        long required = (long) m * k;
        if (required > bloomDay.length) {
            return -1; // not enough flowers even if all bloom
        }

        int low = Integer.MAX_VALUE, high = Integer.MIN_VALUE;
        for (int day : bloomDay) {
            low = Math.min(low, day);
            high = Math.max(high, day);
        }

        while (low < high) {
            int mid = low + (high - low) / 2;

            if (canMakeBouquets(bloomDay, mid, m, k)) {
                high = mid; // try an earlier day
            } else {
                low = mid + 1;
            }
        }

        return low;
    }

    private boolean canMakeBouquets(int[] bloomDay, int day, int m, int k) {
        int bouquets = 0, streak = 0;

        for (int bloom : bloomDay) {
            if (bloom <= day) {
                streak++;
                if (streak == k) {
                    bouquets++;
                    streak = 0; // start a fresh group after forming a bouquet
                }
            } else {
                streak = 0; // adjacency broken, reset streak
            }
        }

        return bouquets >= m;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n log(maxDay - minDay))
- Binary search over the day range, with an O(n) feasibility check at each step.

**Space Complexity:** O(1)
- Only a constant number of variables are used.

---

## Additional Notes

- **Edge Cases:**
  - `m * k > n` → return `-1` immediately.
  - `k == 1` → every bloomed flower can form its own bouquet.
  - All flowers bloom on the same day.

- **Common Mistakes:**
  - Forgetting to check `m * k > n` upfront, potentially causing an infinite or incorrect binary search.
  - Resetting the streak incorrectly (must reset both after forming a bouquet and when a flower hasn't bloomed).

- **Alternative Approaches:**
  - Try every day from `min(bloomDay)` to `max(bloomDay)` linearly, checking feasibility each time — O(n * (maxDay - minDay)), far too slow for large day ranges.
