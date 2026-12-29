# Task Scheduler

## Problem Description

You are given an array of CPU `tasks`, each labeled with a letter from `A` to `Z`, and a number `n`. Each CPU interval can be idle or allow completion of one task. Tasks can be completed in any order, but there's a constraint: **there has to be a gap of at least `n` intervals between two tasks with the same label**.

Return the minimum number of CPU intervals required to complete all tasks.

**Constraints:**
- 1 <= tasks.length <= 10^4
- `tasks[i]` is an uppercase English letter
- 0 <= n <= 100

---

## Examples

### Example 1:
```
Input: tasks = ["A","A","A","B","B","B"], n = 2
Output: 8
Explanation: A possible sequence is: A -> B -> idle -> A -> B -> idle -> A -> B.
After completing task A, we must wait two intervals before doing A again (same for B).
In the 3rd interval, neither A nor B can be done, so the CPU idles.
By the 4th interval, A can be done again, and B again at the 5th.
Total intervals = 8.
```

### Example 2:
```
Input: tasks = ["A","C","A","B","D","B"], n = 1
Output: 6
Explanation: A possible sequence is: A -> B -> C -> D -> A -> B.
With n = 1, there is enough variety of tasks to avoid any idle time at all.
```

### Example 3:
```
Input: tasks = ["A","A","A","B","B","B"], n = 0
Output: 6
Explanation: With n = 0, there is no cooldown requirement at all, so tasks
can be executed back-to-back in any order: A -> A -> A -> B -> B -> B.
```

---

## Approach/Intuition

**Key Insight:** The task with the **highest frequency** is the bottleneck — it dictates the minimum overall structure ("frame") of the schedule, because it needs the most cooldown gaps. Think of the schedule as a series of "chunks", each of length `n + 1`, anchored by the most frequent task:

```
[A ...] [A ...] [A ...] ... [A]
 <-n+1-> <-n+1->
```

There are `(maxFreq - 1)` full chunks of size `(n + 1)` before the last occurrence of the most frequent task, plus 1 for that final occurrence itself. Other tasks (including possibly other tasks that share the max frequency) get slotted into the idle gaps within these chunks.

**Greedy Formula:**
1. Let `maxFreq` = the highest frequency among all tasks.
2. Let `maxCount` = the number of **distinct** tasks that have this max frequency (there could be ties, e.g., both A and B appear 3 times).
3. The minimum "frame" length is: `(maxFreq - 1) * (n + 1) + maxCount`
   - `(maxFreq - 1)` full cycles, each of length `(n + 1)` (one task execution + `n` cooldown slots).
   - `+ maxCount` for the final row, since all tasks tied for max frequency must occupy their own slot in the last partial chunk (they can't overlap into the same interval).
4. The answer is `max(frame length, tasks.length)` — if there are enough distinct tasks to fill every idle slot with useful work, no idle time is needed at all, and the answer is simply the total number of tasks.

**Why greedy (frequency-based) works:** By always scheduling the most frequent remaining task(s) first in each round (conceptually, using a max-heap that cycles through the busiest tasks), we spread out the bottleneck task as early and evenly as possible, using every other task to fill the gaps. If there are enough "filler" tasks, no CPU cycles are wasted; if not, unavoidable idle slots appear, and the formula above computes exactly how many.

---

## Algorithm Steps

**Formula-based approach (O(n) counting, O(1) math):**
1. Count the frequency of each task (26-size array, since tasks are uppercase letters).
2. Find `maxFreq`, the highest frequency among all tasks.
3. Count `maxCount`, how many distinct tasks share this `maxFreq`.
4. Compute `frameLength = (maxFreq - 1) * (n + 1) + maxCount`.
5. Return `max(frameLength, tasks.length)`.

**Simulation-based approach (max-heap + cooldown queue), for intuition:**
1. Count frequency of each task and push all nonzero counts into a max-heap.
2. Repeat until the heap and any pending cooldown queue are empty:
   - Process up to `n + 1` tasks per "round": pop the most frequent task, use it, decrement its count, and if it still has remaining occurrences, hold it in a cooldown list to be re-added after `n` other slots have passed.
   - Count each slot used (task or idle) toward the total time.
3. Return the total elapsed intervals.

---

## Java Solution

```java
class Solution {
    public int leastInterval(char[] tasks, int n) {
        // Step 1: Count frequency of each task
        int[] freq = new int[26];
        for (char task : tasks) {
            freq[task - 'A']++;
        }

        // Step 2: Find the maximum frequency
        int maxFreq = 0;
        for (int f : freq) {
            maxFreq = Math.max(maxFreq, f);
        }

        // Step 3: Count how many tasks share the maximum frequency
        int maxCount = 0;
        for (int f : freq) {
            if (f == maxFreq) {
                maxCount++;
            }
        }

        // Step 4: Compute the minimum frame length required by the bottleneck task(s)
        // (maxFreq - 1) full chunks of size (n + 1), plus maxCount for the final row
        int frameLength = (maxFreq - 1) * (n + 1) + maxCount;

        // Step 5: If there are enough tasks to fill every gap, no idle time is needed —
        // the answer is simply the total number of tasks.
        return Math.max(frameLength, tasks.length);
    }
}
```

**Alternative: max-heap simulation (explicit round-by-round scheduling)**
```java
class Solution {
    public int leastInterval(char[] tasks, int n) {
        int[] freq = new int[26];
        for (char task : tasks) {
            freq[task - 'A']++;
        }

        // Max-heap of remaining counts (descending)
        PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Collections.reverseOrder());
        for (int f : freq) {
            if (f > 0) maxHeap.offer(f);
        }

        int time = 0;
        while (!maxHeap.isEmpty()) {
            // Process one "cycle" of length (n + 1)
            List<Integer> pending = new ArrayList<>();  // tasks used this cycle, to re-add after
            int cycleLength = n + 1;

            for (int slot = 0; slot < cycleLength; slot++) {
                if (!maxHeap.isEmpty()) {
                    int count = maxHeap.poll();
                    if (count > 1) {
                        pending.add(count - 1);  // still has remaining occurrences
                    }
                    time++;
                } else if (!pending.isEmpty() || !maxHeap.isEmpty()) {
                    time++;  // idle slot, but more work remains overall
                } else {
                    break;  // no more work left at all; no need to idle further
                }
            }

            // Re-add tasks that still have remaining occurrences for the next cycle
            for (int count : pending) {
                maxHeap.offer(count);
            }
        }

        return time;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(t + 26 log 26) = O(t)
- Where `t` is the number of tasks. Counting frequencies is O(t).
- Finding `maxFreq` and `maxCount` scans a fixed-size 26-element array: O(26) = O(1).
- The formula-based approach overall is O(t) — dominated by the initial frequency count.
- The heap-based simulation is O(t log 26) = O(t), since the heap holds at most 26 elements.

**Space Complexity:** O(1)
- The frequency array (and heap, in the alternative) has a fixed size of at most 26, independent of the number of tasks.

---

## Additional Notes

- **Edge Cases:**
  - `n = 0`: no cooldown required at all; answer is simply `tasks.length`.
  - All tasks identical, e.g., `["A","A","A"]`, `n = 2` → frame = `(3-1)*(2+1) + 1 = 7`.
  - Enough distinct tasks to fill every gap (Example 2) — idle time is never needed, and `tasks.length` becomes the answer since it exceeds the computed frame length.
  - Single task, e.g., `["A"]`, any `n` → answer is `1`.
  - Multiple tasks tied for max frequency, e.g., `["A","A","B","B"]`, `n = 2` → `maxFreq = 2`, `maxCount = 2`, frame = `(2-1)*(2+1) + 2 = 5`.

- **Common Mistakes:**
  - Forgetting to account for `maxCount` (ties for the most frequent task) — using just `(maxFreq - 1) * (n + 1) + 1` undercounts when multiple tasks share the max frequency.
  - Forgetting the final `max(frameLength, tasks.length)` step — without it, cases with many distinct low-frequency tasks (like Example 2) would be answered incorrectly with a frame length smaller than the actual number of tasks.
  - Assuming idle slots are always necessary — when there are enough distinct tasks, the schedule can be completely filled without any idle time.
  - Off-by-one in the chunk size: it's `n + 1` (one task execution plus `n` cooldown slots), not just `n`.

- **Alternative Approaches:**
  - **Max-heap simulation** (shown above): directly simulates round-by-round scheduling, useful when you also need to reconstruct the actual task order, not just the count. O(t log 26) time.
  - **Heap + cooldown queue (classic version)**: use a max-heap for "ready" tasks and a separate queue of `(task, availableAtTime)` pairs for tasks in cooldown, popping from the cooldown queue back into the heap once their cooldown expires — also simulates the schedule explicitly and can produce the actual sequence.

- **Similar Problems:**
  - Reorganize String
  - Rearrange String k Distance Apart
  - Design a task scheduler with dependencies (topological sort variant, different problem family)

- **Follow-up:**
  - What if you also need to output the actual sequence of tasks (including idle slots), not just the minimum count? Use the max-heap + cooldown-queue simulation and record each slot's chosen task or idle marker.
  - What if tasks had different costs/durations instead of uniform 1-unit slots? The simple frame formula no longer applies directly; this becomes a more general interval-scheduling / bin-packing style problem.
