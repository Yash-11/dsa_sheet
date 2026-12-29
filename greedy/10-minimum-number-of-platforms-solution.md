# Minimum Number of Platforms (Railway Station)

## Problem Description

Given the arrival times `arr[]` and departure times `dep[]` of all trains that arrive at a railway station on a given day, find the **minimum number of platforms** required so that no train has to wait — every train can be assigned a platform the moment it arrives.

Two trains need **separate platforms** if their time intervals overlap. A train that departs at time `t` is considered to have vacated its platform by time `t`, so a train arriving at exactly time `t` can reuse that same platform (arrival and departure being equal does **not** require a new platform).

**Constraints:**
- 1 <= n <= 5 * 10^4 (number of trains)
- 0000 <= arr[i] <= dep[i] <= 2359 (times given in 24-hour format, e.g., HHMM as integers)
- `arr[i] <= dep[i]` for every train

---

## Examples

### Example 1:
```
Input: arr = [900, 940, 950, 1100, 1500, 1800]
       dep = [910, 1200, 1120, 1130, 1900, 2000]
Output: 3
Explanation: At time 950, three trains (arriving at 900,940,950 — the
first two haven't departed yet: dep=910 already passed but dep=1200
and dep=1120 haven't) are simultaneously at the station, requiring
3 platforms. No more than 3 trains ever overlap at once.
```

### Example 2:
```
Input: arr = [200, 210, 300, 320, 350, 500]
       dep = [230, 340, 320, 430, 400, 520]
Output: 2
Explanation: At most 2 trains are present at the station at any
given moment, e.g. around time 320-340 both the [210,340] and
[300,320]/[320,430] trains overlap, but never 3 at once.
```

### Example 3 (touching times, edge case):
```
Input: arr = [100, 200, 300]
       dep = [200, 300, 400]
Output: 1
Explanation: Each train departs exactly when the next arrives, so
the same single platform can be reused by all three trains back
to back — only 1 platform is ever needed.
```

---

## Approach/Intuition

The brute-force way is to check, for every train, how many other trains' intervals overlap with it — `O(n^2)`. The greedy insight reduces this to `O(n log n)` by realizing we don't need to track *which* trains overlap, only the **maximum number of trains present at the station simultaneously**, at any point in time.

**Key Insight (event-counting / sweep-line greedy):**
- Sort all **arrival times** and all **departure times** independently, ascending.
- Walk through arrivals and departures in time order (like merging two sorted lists). Each time an arrival occurs before (or when equal, is processed before) the next pending departure, a new platform is needed — increment a running counter `platformsNeeded`.
- Each time a departure occurs (and is processed), a platform frees up — decrement `platformsNeeded`.
- Track the **maximum value** `platformsNeeded` ever reaches — that peak is the answer, since it represents the largest number of trains simultaneously occupying the station at any instant.
- **Why this is correct:** the number of platforms required at any instant equals the number of trains that have arrived but not yet departed at that instant. By processing arrival/departure events in chronological order and incrementing/decrementing a counter, we are exactly simulating the occupancy count over time; its running maximum is, by definition, the minimum number of platforms that guarantees no train ever waits.
- **Tie-breaking rule:** when an arrival time equals a departure time at the same instant, the departing train frees its platform first, so we process the **departure before** the arrival at that tick (equivalently, only increment for a strict arrival-before-departure comparison). This correctly models "a train departing at time t has left by time t."

---

## Algorithm Steps

1. Create two arrays: `arrivals[]` (copy of `arr[]`) and `departures[]` (copy of `dep[]`).
2. Sort both `arrivals[]` and `departures[]` independently in ascending order.
3. Initialize two pointers `i = 0` (into arrivals), `j = 0` (into departures).
4. Initialize `platformsNeeded = 0` and `maxPlatforms = 0`.
5. While `i < n` and `j < n`:
   - If `arrivals[i] <= departures[j]`: a new train arrives before (or exactly when) the earliest pending departure happens — increment `platformsNeeded`, update `maxPlatforms = max(maxPlatforms, platformsNeeded)`, then move `i++`.
   - Else (`arrivals[i] > departures[j]`): a platform frees up — decrement `platformsNeeded`, then move `j++`.
6. Return `maxPlatforms`.

---

## Java Solution

```java
import java.util.Arrays;

class Solution {
    public int minPlatforms(int[] arr, int[] dep) {
        int n = arr.length;

        // Sort arrival and departure times independently.
        // We only care about the timeline of events, not which train is which.
        int[] arrivals = arr.clone();
        int[] departures = dep.clone();
        Arrays.sort(arrivals);
        Arrays.sort(departures);

        int platformsNeeded = 0;
        int maxPlatforms = 0;
        int i = 0; // pointer into arrivals
        int j = 0; // pointer into departures

        while (i < n && j < n) {
            if (arrivals[i] <= departures[j]) {
                // A train arrives while the earliest pending departure hasn't happened yet
                // (or happens at the exact same time) -> needs a new/extra platform
                platformsNeeded++;
                maxPlatforms = Math.max(maxPlatforms, platformsNeeded);
                i++;
            } else {
                // arrivals[i] > departures[j]: a train has departed, freeing a platform
                platformsNeeded--;
                j++;
            }
        }

        return maxPlatforms;
    }
}
```

**Brute-Force Approach (O(n^2)) — for comparison**
```java
class Solution {
    // For every train, count how many other trains overlap with it in time.
    // Too slow for n up to 5*10^4, but useful to understand what we're computing.
    public int minPlatforms(int[] arr, int[] dep) {
        int n = arr.length;
        int maxPlatforms = 1;

        for (int i = 0; i < n; i++) {
            int count = 1; // this train itself occupies 1 platform
            for (int j = 0; j < n; j++) {
                if (i == j) continue;
                // Overlap if train j's arrival falls within train i's interval
                if (arr[j] >= arr[i] && arr[j] <= dep[i]) {
                    count++;
                }
            }
            maxPlatforms = Math.max(maxPlatforms, count);
        }

        return maxPlatforms;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n log n)
- Sorting `arrivals[]` and `departures[]` each costs `O(n log n)`.
- The merge-style sweep over both sorted arrays is `O(n)`.
- Total: `O(n log n)`, dominated by sorting.
- (Brute force is `O(n^2)` — checking every pair of trains.)

**Space Complexity:** O(n)
- Two auxiliary arrays `arrivals[]` and `departures[]` of size `n` are created (cloned) for sorting so the original `arr[]`/`dep[]` order is preserved.
- Can be reduced to O(1) extra space if in-place sorting of the originals is acceptable (i.e., their original order doesn't need to be preserved).

---

## Additional Notes

- **Edge Cases:**
  - Single train → answer is always `1`.
  - All trains have identical `arr`/`dep` (all arrive and depart at the same time) → answer equals `n` (all overlap).
  - No two trains overlap at all → answer is `1` (platform gets reused sequentially).
  - A train's `dep[i]` exactly equal to another's `arr[j]` → they do **not** need separate platforms (handled by processing departure before/with arrival via the `<=` condition).

- **Common Mistakes:**
  - Using strict `<` instead of `<=` in the comparison `arrivals[i] <= departures[j]` — gets the tie-breaking direction wrong and can overcount platforms when a train departs exactly when another arrives.
  - Forgetting to sort `arr[]` and `dep[]` **independently** — they must each be sorted on their own; do not sort them as paired tuples (that would break the identity of which departure matches which arrival, though for this specific algorithm we deliberately don't need that pairing at all).
  - Trying to solve this by sorting on `(arr, dep)` pairs and using a min-heap of departure times (also valid, see Alternative Approaches) but implementing it incorrectly by not popping the heap when a platform frees up.

- **Alternative Approaches:**
  - **Min-Heap approach:** Sort trains by arrival time. Use a min-heap keyed on departure time. For each new arrival, if the heap's minimum departure time is `<= current arrival`, pop it (reuse platform); otherwise push a new departure time (allocate new platform). The heap's size at any point represents platforms in use; track its maximum size. Same `O(n log n)` complexity, conceptually equivalent to the two-pointer sweep but more general (extends naturally to problems needing the actual platform assignment).

- **Similar Problems:**
  - N Meetings in One Room (Activity Selection)
  - Merge Intervals
  - Minimum Number of Arrows to Burst Balloons
  - Meeting Rooms II (LeetCode) — essentially the same problem phrased differently

- **Follow-up:**
  - What if you needed to output which platform each train is assigned to, not just the count? (Use the min-heap variant, storing platform IDs.)
  - What if trains could also be cancelled/rescheduled dynamically? (Would require a balanced BST / heap-based online algorithm rather than a static sweep.)
