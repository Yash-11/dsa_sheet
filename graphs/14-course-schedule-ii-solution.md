# Course Schedule II (Topological Order)

## Problem Description

There are `numCourses` courses labeled from `0` to `numCourses - 1`. You are given an array `prerequisites` where `prerequisites[i] = [a, b]` indicates you must take course `b` before course `a`. Return **any** valid ordering of courses you should take to finish all courses. If it is impossible to finish all courses, return an empty array.

**Constraints:**
- 1 <= numCourses <= 2000
- 0 <= prerequisites.length <= numCourses * (numCourses - 1)
- prerequisites[i].length == 2
- 0 <= a_i, b_i < numCourses
- All pairs `[a_i, b_i]` are distinct

---

## Examples

### Example 1:
```
Input: numCourses = 2, prerequisites = [[1,0]]
Output: [0,1]
Explanation: Take course 0 first, then course 1.
```

### Example 2:
```
Input: numCourses = 4, prerequisites = [[1,0],[2,0],[3,1],[3,2]]
Output: [0,1,2,3] (or [0,2,1,3])
Explanation: Course 0 must come first, then 1 and 2 (either order), then 3.
```

### Example 3:
```
Input: numCourses = 1, prerequisites = []
Output: [0]
Explanation: No prerequisites, single course.
```

---

## Approach/Intuition

- This is exactly "Course Schedule" but instead of just returning true/false, we need to **produce** a valid topological order — the natural tool is **Kahn's Algorithm (BFS-based topological sort)**.
- Compute in-degree for each node; repeatedly process nodes with in-degree 0 (they have no remaining unmet prerequisites), appending them to the result and decrementing the in-degree of their dependents.
- If the final result contains all `numCourses` nodes, it's a valid topological order (no cycle); otherwise, return an empty array (a cycle blocked some nodes from ever reaching in-degree 0).

**Key Insight:** Kahn's algorithm naturally builds a valid topological order as a side effect of cycle detection — every node processed (dequeued) represents "all its prerequisites are already satisfied," so the order they're dequeued in is automatically a valid course-taking sequence.

---

## Algorithm Steps

1. Build adjacency list: for each `[a, b]`, add edge `b -> a` (finish `b` before `a`), and increment `inDegree[a]`.
2. Enqueue all nodes with `inDegree == 0`.
3. While the queue is non-empty:
   - Dequeue a node, append it to the result list.
   - For each neighbor, decrement its in-degree; if it reaches 0, enqueue it.
4. If `result.size() == numCourses`, return the result as an array; otherwise, return an empty array (cycle detected).

---

## Java Solution

```java
class Solution {
    public int[] findOrder(int numCourses, int[][] prerequisites) {
        List<List<Integer>> adj = new ArrayList<>();
        for (int i = 0; i < numCourses; i++) {
            adj.add(new ArrayList<>());
        }

        int[] inDegree = new int[numCourses];

        for (int[] pre : prerequisites) {
            int a = pre[0], b = pre[1];
            adj.get(b).add(a);
            inDegree[a]++;
        }

        Queue<Integer> queue = new LinkedList<>();
        for (int i = 0; i < numCourses; i++) {
            if (inDegree[i] == 0) {
                queue.offer(i);
            }
        }

        int[] result = new int[numCourses];
        int index = 0;

        while (!queue.isEmpty()) {
            int course = queue.poll();
            result[index++] = course;

            for (int next : adj.get(course)) {
                inDegree[next]--;
                if (inDegree[next] == 0) {
                    queue.offer(next);
                }
            }
        }

        // If we didn't process all courses, there's a cycle
        return index == numCourses ? result : new int[0];
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(V + E)
- V = numCourses, E = prerequisites.length. Building the graph and in-degree array, plus the BFS traversal, are all linear.

**Space Complexity:** O(V + E)
- Adjacency list O(V + E); in-degree array, queue, and result array are all O(V).

---

## Additional Notes

- **Edge Cases:**
  - No prerequisites (any order works; result is `[0, 1, ..., numCourses-1]` in whatever order they're enqueued, typically ascending).
  - Cycle present (return empty array).
  - Single course with no prerequisites (`[0]`).
  - Multiple valid topological orders exist — any one is accepted.
- **Common Mistakes:**
  - Reversing edge direction, causing incorrect in-degree computation and a wrong (or invalid) order.
  - Not verifying `index == numCourses` before returning, which would silently return a partial/incorrect order when a cycle exists.
  - Forgetting that the LeetCode judge accepts *any* valid topological order, not just one specific one — no need to force a particular tie-breaking rule (e.g., sorted order) unless required.
- **Alternative Approaches:**
  - **DFS-based topological sort:** Run DFS from each unvisited node, pushing nodes onto a stack in post-order (after all their dependents are processed), then reverse the stack for the final order. Requires the same `visited`/`inStack` cycle detection to bail out early if a cycle is found.
