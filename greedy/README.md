# Greedy - Solution Files Progress

## Overview
This folder contains solution files for important greedy algorithm problems for interview preparation.

## Solutions Created (28 out of 28) ✅

### Easy (4/4)
- [x] 01 - Assign Cookies ✓
- [x] 02 - Lemonade Change ✓
- [x] 03 - Best Time to Buy and Sell Stock II ✓
- [x] 04 - Maximum Units on a Truck ✓

### Medium (20/20)
- [x] 05 - Jump Game ✓
- [x] 06 - Jump Game II ✓
- [x] 07 - Gas Station ✓
- [x] 08 - Candy Distribution ✓
- [x] 09 - N Meetings in One Room (Activity Selection) ✓
- [x] 10 - Minimum Number of Platforms (Railway Station) ✓
- [x] 11 - Job Sequencing Problem ✓
- [x] 12 - Fractional Knapsack ✓
- [x] 13 - Minimum Number of Coins (Indian denomination) ✓
- [x] 14 - Non-overlapping Intervals ✓
- [x] 15 - Merge Intervals ✓
- [x] 16 - Insert Interval ✓
- [x] 17 - Partition Labels ✓
- [x] 18 - Valid Parenthesis String ✓
- [x] 19 - Reorganize String ✓
- [x] 20 - Task Scheduler ✓
- [x] 21 - Queue Reconstruction by Height ✓
- [x] 22 - Boats to Save People ✓
- [x] 23 - Minimum Number of Arrows to Burst Balloons ✓
- [x] 24 - Hand of Straights ✓

### Hard (4/4)
- [x] 25 - Candy (minimum candies to children) ✓
- [x] 26 - IPO (maximize capital) ✓
- [x] 27 - Minimum Number of Refueling Stops ✓
- [x] 28 - Course Schedule III ✓

## Key Patterns Covered

### ✅ Simple Local-Choice Greedy
- Assign Cookies, Lemonade Change, Best Time to Buy/Sell Stock II, Maximum Units on a Truck

### ✅ Reachability / Range-Extension Greedy
- Jump Game, Jump Game II, Gas Station, Minimum Number of Refueling Stops

### ✅ Sort-Then-Scan (Interval Scheduling)
- N Meetings in One Room, Minimum Number of Platforms, Non-overlapping Intervals,
  Merge Intervals, Insert Interval, Partition Labels, Minimum Arrows to Burst Balloons

### ✅ Sort-Then-Fit / Ratio Greedy
- Job Sequencing Problem, Fractional Knapsack, Minimum Number of Coins,
  Boats to Save People, Hand of Straights

### ✅ Two-Pass / Neighbor-Comparison Greedy
- Candy Distribution, Candy (LeetCode 135 hard variant)

### ✅ Frequency / Heap-Based Greedy
- Reorganize String, Task Scheduler, Queue Reconstruction by Height

### ✅ Greedy + Priority Queue (Deferred Choice)
- IPO, Minimum Number of Refueling Stops, Course Schedule III

## Solution File Format

Each solution includes:
1. **Problem Description** - Clear statement with constraints
2. **Examples** - Multiple test cases with explanations, including edge cases
3. **Approach/Intuition** - Why greedy works, exchange-argument proof sketch, key insights
4. **Algorithm Steps** - Step-by-step breakdown
5. **Java Solution** - Primary approach, with a brute-force/alternative approach where useful
6. **Complexity Analysis** - Time and space analysis
7. **Additional Notes** - Edge cases, common mistakes, alternative approaches, similar problems, follow-ups

## Important Greedy Templates

### Sort-by-End-Time Interval Scheduling
```java
Arrays.sort(intervals, (a, b) -> a[1] - b[1]);
int count = 0, lastEnd = Integer.MIN_VALUE;
for (int[] interval : intervals) {
    if (interval[0] >= lastEnd) {
        count++;
        lastEnd = interval[1];
    }
}
```

### Range-Extension (Jump Game style)
```java
int reach = 0;
for (int i = 0; i < n; i++) {
    if (i > reach) return false; // can't even get here
    reach = Math.max(reach, i + nums[i]);
}
return true;
```

### Deferred-Choice Max-Heap Greedy
```java
PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Collections.reverseOrder());
// push all currently-available options as you scan
// when forced to commit, pop the best (largest) one
```

## Priority Problems (Interview Favorites)

### Must Know ✅
- Jump Game / Jump Game II ✓
- Gas Station ✓
- Merge Intervals / Insert Interval ✓
- Non-overlapping Intervals / Minimum Arrows to Burst Balloons ✓
- Task Scheduler ✓

### Should Know
- N Meetings in One Room ✓
- Minimum Number of Platforms ✓
- Job Sequencing Problem ✓
- Fractional Knapsack ✓
- Partition Labels ✓

### Good to Know
- IPO ✓
- Minimum Number of Refueling Stops ✓
- Course Schedule III ✓
- Candy (LC 135) ✓

## Study Tips

1. **Master the Exchange Argument:**
   - Every greedy solution needs a proof (informal is fine) of why the local choice never hurts the global optimum
   - Practice articulating "if an optimal solution differs from the greedy choice, we can swap it without making things worse"

2. **Pattern Recognition:**
   - **Sort-then-scan:** Interval/scheduling problems (sort by start, end, or ratio)
   - **Range-extension:** Reachability problems (Jump Game, Gas Station)
   - **Deferred-choice heap:** When you must "look back" at earlier options only when forced (IPO, Refueling Stops, Course Schedule III)
   - **Two-pass neighbor comparison:** When a decision depends on both neighbors (Candy)

3. **Common Pitfalls:**
   - Assuming greedy works without verifying the exchange argument (it doesn't always — e.g., 0/1 Knapsack needs DP, not greedy)
   - Wrong sort key (sorting by start instead of end for interval problems is a classic mistake)
   - Off-by-one errors when tracking "last used" boundaries
   - Forgetting `long` arithmetic when values can overflow `int` (e.g., Refueling Stops)

4. **When to Use Greedy:**
   - Problem has **optimal substructure** and a **greedy-choice property** (local optimum leads to global optimum)
   - Can sort or process elements in a specific order to make irrevocable choices
   - If greedy's correctness isn't obvious, try to find a counterexample first — if none exists, look for the exchange-argument proof

## Generate More Solutions

Use prompt from `../prompts-and-templates.md`:

```
Create a solution file for: [QUESTION_NAME]
Include: problem description, examples, approach,
Java solution, complexity analysis, edge cases
```

## Related Topics
- Sorting (foundation for most interval/scheduling greedy problems)
- Heaps (deferred-choice greedy problems)
- Dynamic Programming (contrast cases where greedy fails, e.g., 0/1 Knapsack)
- Intervals
- Two Pointers

## Next Steps
- Re-solve each problem from scratch (without looking at the solution) to internalize the exchange-argument reasoning
- Focus extra practice on heap-based deferred-choice greedy (IPO, Refueling Stops, Course Schedule III) — these trip up most candidates
- Time yourself on the "Must Know" list under interview conditions
