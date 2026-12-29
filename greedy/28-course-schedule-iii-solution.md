# Course Schedule III

## Problem Description

There are `n` different online courses numbered from `1` to `n`. You are given an array `courses` where `courses[i] = [duration_i, lastDay_i]` indicate that the `i`th course should be taken **continuously** for `duration_i` days and must be finished before or on `lastDay_i`.

You will start on the `1st` day and you cannot take two or more courses simultaneously.

Return the **maximum number of courses** that you can take.

**Constraints:**
- 1 <= courses.length <= 10^4
- 1 <= duration_i, lastDay_i <= 10^4

---

## Examples

### Example 1:
```
Input: courses = [[100,200],[200,1300],[1000,1250],[2000,3200]]
Output: 3
Explanation:
There are totally 4 courses, but you can take 3 courses at most:
First, take the 1st course, it costs 100 days so you will finish it on day 100, and ready to take the next course on day 101.
Second, take the 3rd course, it costs 1000 days so you will finish it on day 1100, and ready to take the next course on day 1101.
Third, take the 2nd course, it costs 200 days so you will finish it on day 1300, and ready to take the next course on day 1301.
The 4th course cannot be taken now, since you will finish it on day 3300, which exceeds the closing day.
```

### Example 2:
```
Input: courses = [[1,2]]
Output: 1
```

### Example 3:
```
Input: courses = [[3,2],[4,3]]
Output: 0
Explanation: Neither course can be taken alone: course [3,2] needs 3 days but must finish by day 2,
and course [4,3] needs 4 days but must finish by day 3. Both are individually infeasible.
```

---

## Approach/Intuition

**Greedy + Max-Heap (Deadline Sort + Backtrack via Heap Eviction)**

**Key Insight:** Sort courses by their deadline (`lastDay`) ascending, and try to greedily take every course in that order, keeping a running total of days used. Whenever adding a new course would cause us to exceed its own deadline, it means our current schedule has become infeasible for the new course — but instead of simply rejecting the new course, we check if we can do better by **swapping out** the most time-consuming course taken so far (if that course took even more time than the new one). This is the classic "greedy + max-heap eviction" trick.

**Why the heap-based greedy exchange argument is correct:**
- **Why sort by deadline?** If we're only able to take a subset of courses, among all courses with earlier deadlines, we should consider them first — a course with a later deadline has more flexibility about *when* it's scheduled, so processing tighter-deadline courses first and filling in looser-deadline ones afterward is always at least as good (a standard "Earliest Deadline First" argument, well known from scheduling theory to be optimal for a single-machine feasibility problem, ignoring for a moment which subset to pick).
- **Why swap out the longest course when infeasible?** Suppose after sorting by deadline, we've greedily taken a set `S` of courses in order, using total time `T`. Now a new course `c` (with `duration_c`) arrives and `T + duration_c > c.lastDay`. Two cases:
  - If `duration_c >= max(duration of courses in S)`, then swapping `c` in for anything in `S` cannot help — replacing a shorter course with `c` would only increase total time, so it's best to skip `c` entirely.
  - If `duration_c < max(duration of courses in S)`, let `m` be the longest-duration course currently in `S`. Removing `m` and adding `c` instead **strictly reduces** total time used (since `duration_c < duration_m`) while keeping the **same count** of courses taken. Because `c.lastDay >= lastDay` of every course already in `S` (since we process in deadline order), every already-scheduled course's deadline is still satisfied by this smaller total time, and `c`'s own deadline is satisfied by construction of when we check the condition. So this swap is always valid and never leaves us worse off — it either keeps the same total time (if `duration_c == duration_m`, no real change) or strictly frees up more slack for future courses, which can only help take more courses later.
- We use a **max-heap** of the durations of courses currently taken so that we can efficiently find and evict the longest-duration course in O(log n) whenever a swap is needed.
- This proves the greedy is optimal: sort by deadline, add each course to a running total + max-heap, and whenever the running total exceeds the current course's deadline, evict the longest course seen so far if it's even longer than the current one (a net "swap" that improves the schedule while keeping the same course count, or simply skip if the current course is the longest itself).

**Strategy:**
1. Sort `courses` by `lastDay` ascending.
2. Use a max-heap to track the durations of courses currently "taken."
3. Maintain `totalTime` = sum of durations in the max-heap.
4. For each course in sorted order:
   - Add its duration to `totalTime` and push it onto the max-heap (tentatively take it).
   - If `totalTime > course.lastDay`, we've overshot: pop the largest duration from the max-heap and subtract it from `totalTime` (evict the most expensive course to make room).
5. The final size of the max-heap is the maximum number of courses that can be taken.

---

## Algorithm Steps

1. Sort `courses` by `lastDay` (deadline) ascending.
2. Create a max-heap `maxHeap` (Java: `PriorityQueue<Integer>` with `Collections.reverseOrder()`) to hold durations of courses currently scheduled.
3. Initialize `totalTime = 0`.
4. For each `[duration, lastDay]` in the sorted `courses`:
   - Add `duration` to `totalTime` and push `duration` into `maxHeap` (tentatively schedule this course).
   - If `totalTime > lastDay` (the schedule is now infeasible for this course's deadline):
     - Pop the largest duration from `maxHeap` (the most "expensive" course currently scheduled).
     - Subtract that popped duration from `totalTime`.
     - (Net effect: either this course replaces a longer one, or if this course itself was the longest, it gets evicted — either way, exactly one course is removed to restore feasibility.)
5. Return the size of `maxHeap` (the number of courses successfully retained).

---

## Java Solution

```java
class Solution {
    public int scheduleCourse(int[][] courses) {
        // Sort courses by deadline (lastDay) ascending -- Earliest Deadline First
        Arrays.sort(courses, (a, b) -> Integer.compare(a[1], b[1]));

        // Max-heap of durations of courses currently scheduled,
        // so we can efficiently evict the longest one if we overshoot a deadline
        PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Collections.reverseOrder());

        long totalTime = 0;   // sum of durations of courses currently in maxHeap

        for (int[] course : courses) {
            int duration = course[0];
            int lastDay = course[1];

            // Tentatively take this course
            totalTime += duration;
            maxHeap.offer(duration);

            // If we've overshot this course's deadline, evict the longest course taken so far
            // (could be this very course, if it is itself the longest)
            if (totalTime > lastDay) {
                totalTime -= maxHeap.poll();
            }
        }

        // The number of courses remaining in the heap is the max we can take
        return maxHeap.size();
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n log n)
- Sorting the courses by deadline: O(n log n).
- Each course is pushed into the max-heap exactly once (O(log n) each), and at most one pop happens per course (O(log n) each): O(n log n) total.
- Overall: O(n log n).

**Space Complexity:** O(n)
- The max-heap can hold up to `n` durations in the worst case.
- Sorting may use O(n) auxiliary space depending on the sort implementation (Java's `Arrays.sort` for objects uses TimSort).

---

## Additional Notes

- **Edge Cases:**
  - A single course with `duration > lastDay`: immediately infeasible, gets evicted right after being tentatively added — final answer is 0.
  - All courses trivially feasible (e.g., durations tiny compared to deadlines): every course gets taken, answer equals `courses.length`.
  - Multiple courses with identical deadlines: sorting is stable enough since only the deadline value matters for ordering (ties can be broken arbitrarily without affecting correctness).
  - Courses where taking a later-processed (larger deadline) course requires evicting an earlier one: correctly handled by the max-heap swap logic, since we only ever evict the *longest* duration course, not necessarily the most recently added one.

- **Common Mistakes:**
  - Sorting by `duration` instead of `lastDay` — this breaks the Earliest-Deadline-First property that the greedy correctness proof depends on.
  - Using a min-heap instead of a max-heap for eviction — we must evict the *longest* (most expensive) course to free up the most slack, not the shortest.
  - Only rejecting the new course when infeasible instead of comparing against the longest course already scheduled — this misses cases where swapping in a shorter new course for a longer old one improves the schedule while keeping the count the same.
  - Forgetting that `totalTime > lastDay` (strictly greater) is the correct overflow check, not `>=` — finishing exactly on the deadline day is allowed.

- **Visualization:**
  ```
  courses = [[100,200],[200,1300],[1000,1250],[2000,3200]]
  sorted by lastDay: [[100,200],[1000,1250],[200,1300],[2000,3200]]

  Course [100,200]: totalTime=100, heap=[100]. 100<=200 OK.
  Course [1000,1250]: totalTime=1100, heap=[1000,100]. 1100<=1250 OK.
  Course [200,1300]: totalTime=1300, heap=[1000,200,100]. 1300>1300? No (1300<=1300) OK.
  Course [2000,3200]: totalTime=3300, heap=[2000,1000,200,100]. 3300>3200 -> evict max=2000.
    totalTime = 3300-2000 = 1300, heap=[1000,200,100]

  Final heap size = 3 -> answer = 3
  ```

- **Alternative Approaches:**
  - Brute-force / backtracking over all subsets of courses (trying every combination and order) is exponential and infeasible for `n` up to `10^4` — only useful for tiny inputs or verifying correctness on small examples.
  - A DP formulation is theoretically possible but the state space (which courses taken, in what order) is far too large to be practical; the greedy + heap approach is the standard accepted solution.

- **Similar Problems:**
  - IPO (Maximize Capital) — similar "sort + heap" greedy structure, though that problem selects rather than evicts.
  - Minimum Number of Refueling Stops — same "sort + max-heap, evict/use largest when needed" flavor.
  - Task Scheduler
  - Meeting Rooms II

- **Follow-up:**
  - What if courses could be taken non-continuously (paused and resumed)? (Would change the feasibility model entirely — likely simplifies to just checking total duration against deadlines without needing continuous blocks.)
  - What if you needed to also return *which* courses are taken, not just the count? (Track course identities alongside durations in the heap instead of just raw duration values.)
