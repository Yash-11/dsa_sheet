# Maximum Units on a Truck

## Problem Description

You are assigned to put some amount of boxes onto **one truck**. You are given a 2D array `boxTypes`, where `boxTypes[i] = [numberOfBoxesi, numberOfUnitsPerBoxi]`:

- `numberOfBoxesi` is the number of boxes of type `i`.
- `numberOfUnitsPerBoxi` is the number of units in each box of type `i`.

You are also given an integer `truckSize`, which is the **maximum** number of boxes that can be put on the truck. You can choose any boxes to put on the truck as long as the number of boxes does not exceed `truckSize`.

Return the **maximum** total number of units that can be put on the truck.

**Constraints:**
- 1 <= boxTypes.length <= 1000
- 1 <= numberOfBoxesi, numberOfUnitsPerBoxi <= 1000
- 1 <= truckSize <= 10^6

---

## Examples

### Example 1:
```
Input: boxTypes = [[1,3],[2,2],[3,1]], truckSize = 4
Output: 8
Explanation: There are:
- 1 box of the first type that contains 3 units.
- 2 boxes of the second type that contain 2 units each.
- 3 boxes of the third type that contain 1 unit each.
You can take all the boxes of the first and second types, and one box of the third type.
The total number of units will be = (1 * 3) + (2 * 2) + (1 * 1) = 8.
```

### Example 2:
```
Input: boxTypes = [[5,10],[2,5],[4,7],[3,9]], truckSize = 10
Output: 91
Explanation: Sort by units per box descending: [5,10], [3,9], [4,7], [2,5].
Take all 5 boxes of 10 units = 50 units (5 boxes used, 5 remain).
Take all 3 boxes of 9 units = 27 units (3 boxes used, 2 remain).
Take 2 boxes of 7 units = 14 units (2 boxes used, 0 remain).
Total = 50 + 27 + 14 = 91.
```

---

## Approach/Intuition

This is a classic **greedy fractional-knapsack-style** problem where all "weights" (box counts) are integers but we can take any whole number of boxes up to the available count from each type (no need to split individual boxes).

**Key Insight:** Since the truck has a fixed capacity in terms of *number of boxes* (not weight), and each box of a given type contributes the same fixed number of units, we should always prioritize loading boxes that carry the **most units per box** first. This maximizes the total units carried per unit of truck capacity used.

**Why greedy works (exchange argument):**
- Suppose an optimal loading uses a box from a lower-unit type `A` while leaving unused truck capacity or while a box from a higher-unit type `B` (units(B) > units(A)) was available but not fully used. We could swap out the box of type `A` for an available box of type `B` — this strictly increases (or keeps equal) the total units without changing the total box count used. This contradicts optimality unless the swap does not improve things, which only happens when all higher-unit-per-box types are already fully loaded.
- Therefore, an optimal solution always loads box types in **decreasing order of units per box**, taking as many boxes as possible from each type before moving to the next, until the truck is full.

**Strategy:**
1. Sort `boxTypes` in descending order by `numberOfUnitsPerBoxi`.
2. Greedily fill the truck: for each box type (starting from the highest units-per-box), take as many boxes as possible (up to either the available count or the remaining truck capacity, whichever is smaller).
3. Stop once the truck capacity is exhausted or all box types have been considered.

---

## Algorithm Steps

1. Sort `boxTypes` in descending order of `numberOfUnitsPerBox` (the second element of each pair).
2. Initialize `totalUnits = 0` and `remainingCapacity = truckSize`.
3. For each `[numBoxes, unitsPerBox]` in the sorted `boxTypes`:
   - If `remainingCapacity == 0`, break (truck is full).
   - `boxesToTake = min(numBoxes, remainingCapacity)`.
   - Add `boxesToTake * unitsPerBox` to `totalUnits`.
   - Subtract `boxesToTake` from `remainingCapacity`.
4. Return `totalUnits`.

---

## Java Solution

```java
class Solution {
    public int maximumUnits(int[][] boxTypes, int truckSize) {
        // Sort box types by units per box in descending order (greedy: highest value first)
        Arrays.sort(boxTypes, (a, b) -> b[1] - a[1]);

        int totalUnits = 0;
        int remainingCapacity = truckSize;

        for (int[] box : boxTypes) {
            if (remainingCapacity <= 0) {
                break; // truck is full, no need to check remaining types
            }

            int numBoxes = box[0];
            int unitsPerBox = box[1];

            // Take as many boxes of this type as we can fit
            int boxesToTake = Math.min(numBoxes, remainingCapacity);

            totalUnits += boxesToTake * unitsPerBox;
            remainingCapacity -= boxesToTake;
        }

        return totalUnits;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n log n)
- Sorting `boxTypes` (size `n`) by units per box dominates the runtime.
- The subsequent greedy fill is a single linear pass, O(n).

**Space Complexity:** O(log n)
- Space used by the sorting algorithm's internal recursion/auxiliary storage (Java's `Arrays.sort` for objects uses TimSort, which is O(n) in the worst case for merge buffers, but typically O(log n) for the comparator-based sort of `int[][]`). No additional data structures proportional to input size are created.

---

## Additional Notes

- **Edge Cases:**
  - `truckSize` is larger than the total number of boxes available across all types → take every box; total units is the sum of all `numberOfBoxesi * numberOfUnitsPerBoxi`.
  - `truckSize == 0` → answer is 0 (though constraints guarantee `truckSize >= 1`).
  - Only one box type → simply take `min(numberOfBoxes, truckSize)` boxes of that type.
  - All box types have the same units per box → order doesn't matter, total is `min(truckSize, totalBoxes) * unitsPerBox`.

- **Common Mistakes:**
  - Sorting by `numberOfBoxes` instead of `numberOfUnitsPerBox` — the goal is to maximize *units*, not box count, so we must prioritize the per-box value.
  - Forgetting to cap `boxesToTake` by the remaining truck capacity, which can cause taking more boxes than the truck allows.
  - Off-by-one or incorrect comparator direction (ascending instead of descending) when sorting.

- **Alternative Approaches:**
  - Use a **max-heap (priority queue)** keyed by `unitsPerBox` instead of sorting the whole array upfront — useful if box types arrive as a stream, but for a fixed input array, sorting is simpler and equally efficient asymptotically.
  - This is fundamentally the same greedy strategy as the **Fractional Knapsack problem**, except here items come in discrete integer "chunks" (boxes) rather than being infinitely divisible — but since all boxes of the same type have identical value, taking whole boxes greedily is still provably optimal.

- **Similar Problems:**
  - Fractional Knapsack (classic greedy algorithm)
  - IPO (Maximize Capital)
  - Minimum Cost to Hire K Workers
  - Two City Scheduling

- **Follow-up:**
  - What if boxes had different weights in addition to unit values, and the truck had a weight limit instead of (or in addition to) a box-count limit? This would turn the problem into a true 0/1 or fractional knapsack requiring more sophisticated DP or greedy-with-ratio techniques.
