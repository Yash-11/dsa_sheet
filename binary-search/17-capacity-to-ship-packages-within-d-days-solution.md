# Capacity to Ship Packages Within D Days

## Problem Description

A conveyor belt has packages that must be shipped from one port to another within `days` days, given as an array `weights` (shipped in the given order, without reordering). Each day, we load the ship with packages (their total weight cannot exceed the ship's capacity), continuing in order until that day's load would exceed capacity. Find the least weight capacity of the ship that results in all packages being shipped within `days` days.

**Constraints:**
- 1 <= days <= weights.length <= 5 * 10^4
- 1 <= weights[i] <= 500

---

## Examples

### Example 1:
```
Input: weights = [1,2,3,4,5,6,7,8,9,10], days = 5
Output: 15
Explanation: With capacity 15, packages can be shipped as: [1,2,3,4,5], [6,7], [8], [9], [10] — 5 days.
```

### Example 2:
```
Input: weights = [3,2,2,4,1,4], days = 3
Output: 6
```

---

## Approach/Intuition

- The minimum possible capacity is `max(weights)` (must fit the heaviest single package), and the maximum possible capacity is `sum(weights)` (ship everything in one day).
- As capacity increases, the number of days required to ship everything monotonically decreases (or stays the same) — this monotonicity enables binary search.
- For a candidate `capacity`, simulate the shipping: greedily add packages to the current day's load until adding the next one would exceed `capacity`, then start a new day.
- Binary search the smallest `capacity` for which the simulated number of days is `<= days`.

**Key Insight:** Same binary-search-on-answer pattern as "Smallest Divisor" and "Minimum Days to Make Bouquets" — search over the capacity range using a monotonic feasibility check (days needed at a given capacity).

---

## Algorithm Steps

1. Set `low = max(weights)`, `high = sum(weights)`.
2. While `low < high`:
   - `mid = low + (high - low) / 2`.
   - Compute `daysNeeded = daysToShip(weights, mid)`.
   - If `daysNeeded <= days`, `high = mid` (try smaller capacity).
   - Else, `low = mid + 1`.
3. Return `low`.

`daysToShip(weights, capacity)`:
1. `days = 1`, `currentLoad = 0`.
2. For each weight: if `currentLoad + weight > capacity`, increment `days` and reset `currentLoad = 0`; add `weight` to `currentLoad`.
3. Return `days`.

---

## Java Solution

```java
class Solution {
    public int shipWithinDays(int[] weights, int days) {
        int low = 0, high = 0;
        for (int weight : weights) {
            low = Math.max(low, weight); // capacity must fit the heaviest package
            high += weight;              // upper bound: ship everything in one day
        }

        while (low < high) {
            int mid = low + (high - low) / 2;

            if (daysToShip(weights, mid) <= days) {
                high = mid; // this capacity works, try smaller
            } else {
                low = mid + 1;
            }
        }

        return low;
    }

    private int daysToShip(int[] weights, int capacity) {
        int daysNeeded = 1;
        int currentLoad = 0;

        for (int weight : weights) {
            if (currentLoad + weight > capacity) {
                daysNeeded++;
                currentLoad = 0;
            }
            currentLoad += weight;
        }

        return daysNeeded;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n log(sum(weights) - max(weights)))
- Binary search over the capacity range, with an O(n) simulation per candidate.

**Space Complexity:** O(1)
- Only a constant number of variables are used.

---

## Additional Notes

- **Edge Cases:**
  - `days == weights.length` → capacity equals `max(weights)` (each package shipped individually).
  - `days == 1` → capacity equals `sum(weights)` (all packages shipped in one day).
  - All packages have identical weight.

- **Common Mistakes:**
  - Setting `low = 1` instead of `max(weights)` — a capacity smaller than the heaviest package can never work, wasting search iterations (though correctness is preserved, efficiency suffers).
  - Off-by-one in the simulation: forgetting to start a new day *before* adding a package that would overflow, rather than after.

- **Alternative Approaches:**
  - Try every capacity from `max(weights)` to `sum(weights)` linearly, simulating each — O(n * range), far too slow for large weight sums.
