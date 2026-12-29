# Gas Station

## Problem Description

There are `n` gas stations along a circular route, where the amount of gas at the `i-th` station is `gas[i]`.

You have a car with an unlimited gas tank and it costs `cost[i]` of gas to travel from the `i-th` station to its next `(i + 1)-th` station. You begin the journey with an empty tank at one of the gas stations.

Given two integer arrays `gas` and `cost`, return the starting gas station's index if you can travel around the circuit once in the clockwise direction, otherwise return `-1`. If there exists a solution, it is **guaranteed to be unique**.

**Constraints:**
- n == gas.length == cost.length
- 1 <= n <= 10^5
- 0 <= gas[i], cost[i] <= 10^4

---

## Examples

### Example 1:
```
Input: gas = [1,2,3,4,5], cost = [3,4,5,1,2]
Output: 3
Explanation:
Start at station 3 (index 3) and fill up with 4 unit of gas. Your tank = 0 + 4 = 4
Travel to station 4. Your tank = 4 - 1 + 5 = 8
Travel to station 0. Your tank = 8 - 2 + 1 = 7
Travel to station 1. Your tank = 7 - 3 + 2 = 6
Travel to station 2. Your tank = 6 - 4 + 3 = 5
Travel to station 3. The cost is 5, your gas is just enough to travel back to station 3.
Therefore, return 3 as the starting index.
```

### Example 2:
```
Input: gas = [2,3,4], cost = [3,4,3]
Output: -1
Explanation:
You can't start at station 0 or 1, as there is not enough gas to travel to the next station.
Let's start at station 2 and fill up with 4 unit of gas. Your tank = 0 + 4 = 4
Travel to station 0. Your tank = 4 - 3 + 2 = 3
Travel to station 1. Your tank = 3 - 3 + 3 = 3
You cannot travel back to station 2, as it requires 4 unit of gas but you only have 3.
Therefore, you can't travel around the circuit once no matter where you start.
```

### Example 3:
```
Input: gas = [2,2,2], cost = [1,1,4]
Output: 0
Explanation:
Total gas = 6, total cost = 6, so a valid start exists (totalTank ends at 0, not negative).
Start at station 0: tank = 0 + 2 - 1 = 1 (non-negative, keep going)
Travel to station 1: tank = 1 + 2 - 1 = 2 (non-negative, keep going)
Travel to station 2: tank = 2 + 2 - 4 = 0 (non-negative, we complete the circuit)
The running tank never goes negative starting from index 0, so 0 is the answer.
```

---

## Approach/Intuition

This is a **greedy prefix-sum** problem with an elegant mathematical guarantee.

**Key Insight #1 (Feasibility Check):** A valid starting point exists **if and only if** the total gas available is at least the total cost: `sum(gas) >= sum(cost)`. If the total gas is less than the total cost, it is mathematically impossible to complete the circuit no matter where you start, so the answer is immediately `-1`.

**Key Insight #2 (Finding the Start, One-Pass Greedy):** Define `tank` as the running sum of `gas[i] - cost[i]` as we simulate traveling from a candidate start. If at any point `tank` goes negative when starting from index `start`, then **no station between `start` and the current index `i` (inclusive) can be a valid starting point either**. This is because if starting at `start` and accumulating gas up to some intermediate station `j` (`start <= j < i`) gave a non-negative running total (otherwise we'd have failed earlier), then starting at `j` instead would only have *less* accumulated surplus by the time we reach `i` than starting at `start` did — so it would also fail. Hence, the next candidate start must be `i + 1`, and we reset `tank = 0` there.

**Why this greedy is correct (proof sketch):**
- If `sum(gas) >= sum(cost)`, a valid start is guaranteed to exist (this is a known result — think of it as: the total surplus is non-negative, so *some* rotation of the circular array must keep the running prefix sum non-negative throughout).
- The one-pass algorithm effectively finds the index right after the point where the cumulative deficit (running sum of `gas[i] - cost[i]` from index 0) is at its **minimum**. Starting right after this minimum point guarantees the running total never dips below zero for the rest of the journey, because we've "skipped past" the worst deficit.
- Any station within a failed segment `[start, i]` cannot be the answer (as argued above), so we never need to backtrack and re-try those indices — this is what makes the single linear pass sufficient.

**Strategy:**
1. First check if a solution can exist at all: total gas must be `>= ` total cost.
2. Do a single pass, tracking a running `tank` from a candidate `start` (initially 0). Whenever `tank` goes negative, reset `tank = 0` and move `start` to the next index.
3. If total gas `>= ` total cost, the final `start` value after the pass is guaranteed to be the unique answer.

---

## Algorithm Steps

1. Initialize `totalTank = 0` (tracks whether a solution exists overall), `currentTank = 0` (tracks the running tank for the current candidate start), and `start = 0`.
2. For `i` from `0` to `n - 1`:
   - Let `diff = gas[i] - cost[i]`.
   - Add `diff` to both `totalTank` and `currentTank`.
   - If `currentTank < 0`:
     - This candidate start (and everything between it and `i`) has failed.
     - Set `start = i + 1` (try the next station as the new candidate).
     - Reset `currentTank = 0`.
3. After the loop, if `totalTank < 0`, return `-1` (no valid start exists anywhere).
4. Otherwise, return `start` (guaranteed to be the unique valid starting index).

---

## Java Solution

```java
class Solution {
    public int canCompleteCircuit(int[] gas, int[] cost) {
        int totalTank = 0;   // sum of (gas[i] - cost[i]) over the whole circuit
        int currentTank = 0; // running tank from the current candidate start
        int start = 0;       // candidate starting index

        for (int i = 0; i < gas.length; i++) {
            int diff = gas[i] - cost[i];
            totalTank += diff;
            currentTank += diff;

            // If we run out of gas at station i starting from 'start',
            // no station between start and i can work either — try i+1 next
            if (currentTank < 0) {
                start = i + 1;
                currentTank = 0;
            }
        }

        // If total gas is less than total cost, no solution exists anywhere
        return totalTank >= 0 ? start : -1;
    }
}
```

**Alternative: Brute Force (for comparison, not recommended)**
```java
class Solution {
    public int canCompleteCircuit(int[] gas, int[] cost) {
        int n = gas.length;

        // Try every possible starting station
        for (int start = 0; start < n; start++) {
            int tank = 0;
            boolean completed = true;

            for (int step = 0; step < n; step++) {
                int i = (start + step) % n; // wrap around circularly
                tank += gas[i] - cost[i];
                if (tank < 0) {
                    completed = false;
                    break; // this start fails, try the next one
                }
            }

            if (completed) {
                return start;
            }
        }

        return -1; // no valid starting station found
    }
}
```

---

## Complexity Analysis

**Time Complexity:**
- **Greedy one-pass solution:** O(n) — a single linear scan through the stations.
- **Brute force:** O(n^2) — for each of the `n` possible starting points, we may simulate up to `n` steps of the journey.

**Space Complexity:** O(1)
- Both approaches use only a constant number of variables; no extra arrays or data structures are needed.

---

## Additional Notes

- **Edge Cases:**
  - Single gas station (`n == 1`) → valid if `gas[0] >= cost[0]`, answer is `0` or `-1`.
  - `sum(gas) == sum(cost)` exactly → a solution always exists (the running tank touches zero but never goes negative at the correct start).
  - All stations have `gas[i] < cost[i]` individually, but the totals still balance → still solvable; the greedy handles this correctly since it only cares about the running sum, not individual station feasibility.
  - `sum(gas) < sum(cost)` → always `-1`, checked directly via `totalTank`.

- **Common Mistakes:**
  - Forgetting to check `totalTank >= 0` at the end and just returning `start` unconditionally — this would give a wrong "valid" index even when no solution exists.
  - Using brute force with a modulo-based circular simulation, which is correct but unnecessarily O(n^2) — leads to TLE on large inputs (`n` up to 10^5).
  - Not resetting `currentTank = 0` when moving to a new candidate `start`, which corrupts the running sum for the next candidate segment.
  - Misunderstanding *why* skipping past a failed segment is valid — it's important to internalize the exchange-argument proof rather than memorizing the code.

- **Alternative Approaches:**
  - **Two-pass simulation:** First compute prefix sums of `gas[i] - cost[i]`, find the index of the global minimum prefix sum, and start right after it. This is mathematically equivalent to the one-pass greedy but computed slightly differently (still O(n) time, O(n) space for the prefix array, or O(1) if computed on the fly).
  - **Brute force:** Shown above, useful only for verifying correctness on small inputs, not for production use given its O(n^2) time.

- **Similar Problems:**
  - Jump Game
  - Candy
  - Minimum Number of Refueling Stops
  - Maximum Subarray (similar "running sum with reset on negative" pattern, i.e., Kadane's Algorithm)

- **Follow-up:**
  - What if you needed to return *all* valid starting indices instead of just one? Given the problem guarantees uniqueness when a solution exists, this doesn't apply here, but in a modified version you'd need to reason about whether multiple valid rotations could exist (they cannot, if `sum(gas) == sum(cost)` exactly and the array has distinct prefix-sum minima).
  - What if the car had a limited (not unlimited) tank capacity? This would add a constraint that could make an otherwise-feasible circuit infeasible, requiring a different (likely two-pointer or binary-search-on-answer) approach.
