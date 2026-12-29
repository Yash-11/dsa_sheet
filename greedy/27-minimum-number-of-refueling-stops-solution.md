# Minimum Number of Refueling Stops

## Problem Description

A car travels from a starting position to a destination which is `target` miles east, initially with `startFuel` miles of fuel in it. There are gas stations along the way. The gas stations are represented as an array `stations` where `stations[i] = [position_i, fuel_i]` indicates that the `i`th gas station is `position_i` miles east of the starting position and has `fuel_i` liters of gas.

The car starts with an infinite fuel tank capacity, and it takes gas from a station only if it needs to. The car burns one liter of gas per one mile that it drives. When the car reaches a gas station, it may stop and refuel, transferring all the gas from the station into the car.

Return the minimum number of refueling stops the car must make in order to reach its destination. If it cannot reach the destination, return `-1`.

Note that if the car reaches a gas station with `0` fuel left, it can still refuel there. If the car reaches the destination with `0` fuel left, it is still considered to have arrived.

**Constraints:**
- 1 <= target, startFuel <= 10^9
- 0 <= stations.length <= 500
- 1 <= position_i < position_{i+1} < target
- 1 <= fuel_i < 10^9

---

## Examples

### Example 1:
```
Input: target = 1, startFuel = 1, stations = []
Output: 0
Explanation: We can reach the target without refueling.
```

### Example 2:
```
Input: target = 100, startFuel = 1, stations = [[10,100]]
Output: -1
Explanation: We can't reach the first station or the target.
```

### Example 3:
```
Input: target = 100, startFuel = 10, stations = [[10,60],[20,30],[30,30],[60,40]]
Output: 2
Explanation: We start with 10 fuel, and reach the station at position 10.
Before reaching the next station, we have 10-10 = 0 fuel.
We refuel from station 0 to have 60 fuel.
We drive to the station at position 60 (expending 50 fuel), and refuel from that station to have 60+40 = 100 fuel.
We then drive to the target with 100-40 = 60 fuel, arriving safely.
We made 2 refueling stops along the way, so we return 2.
```

---

## Approach/Intuition

**Greedy + Max-Heap (Lazy / Deferred Refueling)**

**Key Insight:** The greedy trick here is to **not decide immediately** whether to stop at a station. Instead, drive past every station you can reach with your current fuel, remembering all of them in a max-heap keyed by the amount of fuel each offers. Only when you run out of fuel and cannot proceed further do you retroactively "use" the best (largest-fuel) refuel option among all the stations you've already passed. This is equivalent to *assuming you refueled at every reachable station*, then removing refuels you didn't actually need, starting from the least useful — but implemented forward, it works by deferring the choice.

**Why the heap-based greedy exchange argument is correct:**
- Process stations in order of position. Maintain current reachable distance `furthest` (fuel-adjusted). As we pass each station within reach, push its fuel amount onto a max-heap — we are not committing to refuel there, just making it *available* as an option.
- Whenever `furthest < position_of_next_station` (or `furthest < target` at the very end), it means we cannot proceed without having refueled somewhere already passed. At this point, greedily pop the **largest** fuel amount from the max-heap of already-passed stations and add it to our total, incrementing the stop count.
- **Why the largest available refuel is always the right (or tied for right) choice:** if we must refuel from *some* already-passed station to keep going, using the one that gives the most additional range is never worse than any other choice — it strictly maximizes how far we can now reach, which can only help (or not hurt) our ability to reach future stations and ultimately the target, using the same number of total stops. Any alternative optimal solution that chose a smaller refuel at this point can be shown (by an exchange argument identical to the IPO/interval-scheduling style swap) to be no better than swapping in the largest available option instead.
- If at any point the max-heap is empty and we still can't reach the next station/target, it's provably impossible: we've already used every refuel option available up to our current position and still fall short, so return `-1`.
- This greedy, implemented with a max-heap for "already available but not yet used" refuels, achieves the true minimum number of stops.

**Strategy:**
1. Iterate through stations (plus a virtual final station at `target`) in order of position.
2. Track `fuel` = current maximum reachable distance, starting at `startFuel`.
3. For each station (or the target) at position `pos`:
   - While `fuel < pos`, we need more range: pop the largest fuel amount from the max-heap and add it to `fuel`, incrementing the stop counter. If the heap is empty, return `-1` (impossible).
   - Once `fuel >= pos`, push this station's fuel onto the max-heap (as an available option for later) and move to the next station.
4. Once we successfully process the virtual target "station," return the stop counter.

---

## Algorithm Steps

1. If `startFuel >= target`, return `0` immediately (no stops needed).
2. Create a max-heap `maxHeap` (Java: `PriorityQueue<Integer>` with `Collections.reverseOrder()`) to store fuel amounts of passed-but-unused stations.
3. Initialize `fuel = startFuel`, `stops = 0`, `i = 0` (index into `stations`).
4. Loop while `fuel < target`:
   - Push into `maxHeap` the fuel of every station reachable so far, i.e., while `i < stations.length` and `stations[i][0] <= fuel`, push `stations[i][1]` and increment `i`.
   - If `maxHeap` is empty at this point, we cannot go any further: return `-1`.
   - Otherwise, pop the largest fuel value from `maxHeap`, add it to `fuel`, and increment `stops`.
5. Once the loop ends (`fuel >= target`), return `stops`.

---

## Java Solution

```java
class Solution {
    public int minRefuelStops(int target, int startFuel, int[][] stations) {
        // Max-heap: always gives us the largest available (already passed) fuel amount
        PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Collections.reverseOrder());

        long fuel = startFuel;   // use long to avoid overflow (target, fuel up to 1e9, summed repeatedly)
        int stops = 0;
        int i = 0;
        int n = stations.length;

        while (fuel < target) {
            // Make available every station we can currently reach
            while (i < n && stations[i][0] <= fuel) {
                maxHeap.offer(stations[i][1]);
                i++;
            }

            // No more fuel options available, and we still haven't reached target -> impossible
            if (maxHeap.isEmpty()) {
                return -1;
            }

            // Greedily use the best available refuel to extend our range as much as possible
            fuel += maxHeap.poll();
            stops++;
        }

        return stops;
    }
}
```

**Alternative: Dynamic Programming approach (dp[i] = farthest reachable with exactly i stops)**
```java
class Solution {
    public int minRefuelStops(int target, int startFuel, int[][] stations) {
        int n = stations.length;
        // dp[i] = the farthest distance reachable using exactly i refueling stops
        long[] dp = new long[n + 1];
        dp[0] = startFuel;

        for (int i = 0; i < n; i++) {
            int position = stations[i][0];
            int stationFuel = stations[i][1];

            // Iterate stops in reverse so each station is only used once per update
            for (int stops = i; stops >= 0; stops--) {
                if (dp[stops] >= position) {
                    dp[stops + 1] = Math.max(dp[stops + 1], dp[stops] + stationFuel);
                }
            }
        }

        for (int stops = 0; stops <= n; stops++) {
            if (dp[stops] >= target) {
                return stops;
            }
        }
        return -1;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n log n)
- Each station's fuel value is pushed into the max-heap at most once: O(n log n) total for insertions.
- Each station is also popped at most once across the entire run: O(n log n) for removals.
- Overall: O(n log n), where `n` is the number of stations.

**Space Complexity:** O(n)
- The max-heap can hold up to all `n` station fuel values in the worst case.
- (The DP alternative uses O(n) space as well, for the `dp` array, but runs in O(n^2) time — slower than the greedy heap approach.)

---

## Additional Notes

- **Edge Cases:**
  - No stations at all (`stations = []`): succeed with 0 stops if `startFuel >= target`, else `-1`.
  - `startFuel >= target` from the very start: 0 stops needed regardless of stations.
  - A gap between consecutive reachable points that no amount of prior refueling can bridge: correctly returns `-1` once the heap empties without reaching the next required position.
  - Very large `target`/`fuel` values (`up to 10^9`): must use `long` arithmetic to avoid integer overflow when summing fuel repeatedly.

- **Common Mistakes:**
  - Greedily refueling at the *first* reachable station instead of deferring the choice — this does not guarantee the minimum number of stops, since a later station might offer far more fuel.
  - Using a min-heap instead of a max-heap — we always want the largest available fuel boost when forced to refuel.
  - Forgetting to use `long` for the fuel/target arithmetic, causing silent integer overflow with large inputs.
  - Not treating `target` as a virtual final "station" to reach — the loop condition `fuel < target` handles this naturally without needing a fake station entry.

- **Visualization:**
  ```
  target=100, startFuel=10, stations=[[10,60],[20,30],[30,30],[60,40]]

  fuel=10, heap=[]
  fuel(10) < target(100):
    station[0]=(10,60): 10<=10 -> push 60, heap=[60]
    station[1]=(20,30): 20<=10? no, stop pushing
    pop max=60 -> fuel = 10+60 = 70, stops=1

  fuel=70 < target(100):
    station[1]=(20,30): 20<=70 -> push 30
    station[2]=(30,30): 30<=70 -> push 30
    station[3]=(60,40): 60<=70 -> push 40
    heap=[40,30,30]
    pop max=40 -> fuel = 70+40 = 110, stops=2

  fuel=110 >= target(100) -> done, return 2
  ```

- **Alternative Approaches:**
  - The DP approach (`dp[i]` = farthest reachable with exactly `i` stops) is more intuitive for some but runs in O(n^2) time, which is fine for `n <= 500` but strictly worse than the O(n log n) heap greedy for larger inputs.
  - Binary search on the answer (number of stops) combined with a feasibility check is possible but adds unnecessary complexity compared to the direct greedy heap approach.

- **Similar Problems:**
  - IPO (Maximize Capital) — nearly identical greedy pattern: sort/process by a threshold, use a heap to defer/select the best option so far.
  - Jump Game II
  - Gas Station

- **Follow-up:**
  - What if the tank had a maximum capacity (couldn't hold unlimited fuel)? (This significantly changes the problem — greedy "always take the max" could overfill the tank, requiring a more constrained DP or greedy approach.)
