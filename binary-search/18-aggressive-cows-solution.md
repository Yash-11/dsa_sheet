# Aggressive Cows / Magnetic Balls (maximize minimum distance)

## Problem Description

Given an array `stalls` representing positions of stalls on a number line, and an integer `k` representing the number of aggressive cows, place the cows into stalls such that the **minimum distance** between any two cows is **maximized**. Return this maximum possible minimum distance.

**Constraints:**
- 2 <= stalls.length <= 10^5
- 0 <= stalls[i] <= 10^9
- 2 <= k <= stalls.length

---

## Examples

### Example 1:
```
Input: stalls = [1,2,4,8,9], k = 3
Output: 3
Explanation: Place cows at positions 1, 4, and either 8 or 9 — minimum distance 3.
```

### Example 2:
```
Input: stalls = [1,2,3,4,5], k = 2
Output: 4
Explanation: Place cows at 1 and 5, minimum distance 4.
```

---

## Approach/Intuition

- First, sort `stalls` — this makes it possible to greedily check whether a candidate minimum distance is achievable.
- As the candidate minimum distance increases, it becomes harder to fit `k` cows — this monotonic relationship (larger distance → fewer cows that fit) allows binary search on the answer.
- **Feasibility check** for a candidate distance `d`: greedily place the first cow at the first stall, then place each subsequent cow at the next stall whose position is at least `d` away from the last placed cow. Count how many cows can be placed this way; if it's `>= k`, the distance `d` is achievable.
- Binary search the largest `d` in range `[1, max(stalls) - min(stalls)]` for which the feasibility check succeeds.

**Key Insight:** This is the "maximize the minimum" variant of binary search on answer — instead of minimizing a value subject to a constraint, we maximize it. The feasibility function (can we place k cows with at least distance d) is monotonic in the opposite direction, so we move `low = mid + 1` on success and `high = mid - 1` on failure.

---

## Algorithm Steps

1. Sort `stalls`.
2. Set `low = 1`, `high = stalls[n-1] - stalls[0]`.
3. Initialize `answer = 0`.
4. While `low <= high`:
   - `mid = low + (high - low) / 2`.
   - If `canPlaceCows(stalls, k, mid)`, record `answer = mid` and try a larger distance: `low = mid + 1`.
   - Else, `high = mid - 1`.
5. Return `answer`.

`canPlaceCows(stalls, k, distance)`:
1. Place the first cow at `stalls[0]`; `count = 1`, `lastPosition = stalls[0]`.
2. For each subsequent stall, if `stalls[i] - lastPosition >= distance`, place a cow there: `count++`, `lastPosition = stalls[i]`.
3. Return `count >= k`.

---

## Java Solution

```java
import java.util.*;

class Solution {
    public int aggressiveCows(int[] stalls, int k) {
        Arrays.sort(stalls);
        int n = stalls.length;

        int low = 1, high = stalls[n - 1] - stalls[0];
        int answer = 0;

        while (low <= high) {
            int mid = low + (high - low) / 2;

            if (canPlaceCows(stalls, k, mid)) {
                answer = mid;   // this distance works, try to maximize further
                low = mid + 1;
            } else {
                high = mid - 1;
            }
        }

        return answer;
    }

    private boolean canPlaceCows(int[] stalls, int k, int distance) {
        int count = 1; // place the first cow at the first stall
        int lastPosition = stalls[0];

        for (int i = 1; i < stalls.length; i++) {
            if (stalls[i] - lastPosition >= distance) {
                count++;
                lastPosition = stalls[i];
            }
        }

        return count >= k;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n log n + n log(max(stalls) - min(stalls)))
- Sorting takes O(n log n); binary search over the distance range takes O(n) per feasibility check.

**Space Complexity:** O(1) extra (excluding sort's internal space)
- Only a constant number of variables are used beyond sorting.

---

## Additional Notes

- **Edge Cases:**
  - `k == stalls.length` → every stall must be used, so the answer is the minimum gap between consecutive sorted stalls.
  - `k == 2` → the answer is simply `max(stalls) - min(stalls)`.
  - Stalls with duplicate positions → minimum distance could be 0 if forced to place two cows at the same position.

- **Common Mistakes:**
  - Forgetting to sort `stalls` first — the greedy feasibility check relies on positions being in order.
  - Confusing this "maximize minimum" pattern with "minimize maximum" problems (like Capacity to Ship Packages) — the binary search direction (`low = mid+1` vs `high = mid`) flips accordingly.

- **Alternative Approaches:**
  - Try every candidate distance from 1 to `max-min` linearly, checking feasibility each time — O(n * range), far too slow for large coordinate ranges.
