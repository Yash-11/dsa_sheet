# Course Schedule (Cycle Detection)

## Problem Description

There are `numCourses` courses labeled from `0` to `numCourses - 1`. You are given an array `prerequisites` where `prerequisites[i] = [a, b]` indicates you must take course `b` before course `a`. Return `true` if you can finish all courses, or `false` if it's impossible (i.e., there's a cycle in the prerequisite graph).

**Constraints:**
- 1 <= numCourses <= 2000
- 0 <= prerequisites.length <= 5000
- prerequisites[i].length == 2
- 0 <= a_i, b_i < numCourses
- All pairs `[a_i, b_i]` are distinct

---

## Examples

### Example 1:
```
Input: numCourses = 2, prerequisites = [[1,0]]
Output: true
Explanation: Take course 0, then course 1. No cycle.
```

### Example 2:
```
Input: numCourses = 2, prerequisites = [[1,0],[0,1]]
Output: false
Explanation: To take course 1 you need course 0, and to take course 0 you need course 1 — a cycle, so it's impossible.
```

---

## Approach/Intuition

- This problem is directly equivalent to **cycle detection in a directed graph**: model each course as a node, and each prerequisite `[a, b]` as a directed edge `b -> a` (finish `b` before `a`). All courses can be finished if and only if this graph is a **DAG** (has no cycle).
- Use DFS with a recursion-stack tracking technique (same as "Detect Cycle in Directed Graph"), or Kahn's BFS-based topological sort — if a valid topological order covering all nodes can be produced, there's no cycle.

**Key Insight:** "Can all courses be completed" is exactly "is this directed graph acyclic" — a direct, well-known reduction. Recognizing this reduction is the key step; the algorithm itself is standard cycle detection.

---

## Algorithm Steps

**DFS Approach:**
1. Build adjacency list: for each `[a, b]`, add edge `b -> a`.
2. Use `visited[]` and `inStack[]` arrays. For each unvisited node, run DFS.
3. If DFS detects a back edge (neighbor `inStack`), return `false` (cycle found → cannot finish).
4. If no cycle is found after checking all nodes, return `true`.

**Kahn's BFS Approach (alternative used here):**
1. Compute in-degree of every node from the edges.
2. Enqueue all nodes with in-degree 0.
3. Repeatedly dequeue a node, increment a "processed" counter, and decrement the in-degree of its neighbors, enqueuing any that drop to 0.
4. If the processed counter equals `numCourses` at the end, return `true`; otherwise, a cycle prevented some nodes from ever reaching in-degree 0, return `false`.

---

## Java Solution

```java
class Solution {
    public boolean canFinish(int numCourses, int[][] prerequisites) {
        List<List<Integer>> adj = new ArrayList<>();
        for (int i = 0; i < numCourses; i++) {
            adj.add(new ArrayList<>());
        }

        int[] inDegree = new int[numCourses];

        // Edge b -> a means: finish b, then take a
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

        int processedCount = 0;

        while (!queue.isEmpty()) {
            int course = queue.poll();
            processedCount++;

            for (int next : adj.get(course)) {
                inDegree[next]--;
                if (inDegree[next] == 0) {
                    queue.offer(next);
                }
            }
        }

        // If we processed all courses, there was no cycle
        return processedCount == numCourses;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(V + E)
- V = numCourses, E = prerequisites.length. Building the graph, in-degree array, and running Kahn's algorithm are all linear in vertices and edges.

**Space Complexity:** O(V + E)
- Adjacency list storage O(V + E), plus the in-degree array and queue, both O(V).

---

## Additional Notes

- **Edge Cases:**
  - No prerequisites at all (trivially `true`, all in-degrees are 0).
  - Self-dependency, e.g. `[0, 0]` (immediate cycle, `false`).
  - Disconnected groups of courses (Kahn's algorithm naturally handles this since it processes all in-degree-0 nodes across the whole graph, not just one component).
- **Common Mistakes:**
  - Reversing the edge direction (`a -> b` instead of `b -> a`), which flips the meaning of "prerequisite" and produces wrong in-degree computations.
  - Using DFS cycle detection but forgetting the `inStack` tracking, relying only on `visited` (works for undirected but not directed graphs).
  - Off-by-one or forgetting to compare `processedCount` to `numCourses` exactly.
- **Alternative Approaches:**
  - **DFS-based cycle detection:** Using `visited`/`inStack` arrays as in "Detect Cycle in Directed Graph" — equally valid, often preferred when you also want to reconstruct the actual order (see Course Schedule II).
