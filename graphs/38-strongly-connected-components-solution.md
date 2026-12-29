# Strongly Connected Components (Kosaraju's / Tarjan's)

## Problem Description

Given a directed graph with `n` vertices and a list of directed edges, find all **Strongly Connected Components (SCCs)** — maximal groups of vertices where every vertex in the group can reach every other vertex in the same group via directed paths.

**Constraints:**
- 1 <= n <= 10^5
- 0 <= edges.length <= 10^5

---

## Examples

### Example 1:
```
Input: n = 5, edges = [[0,1],[1,2],[2,0],[1,3],[3,4]]
Output: [[0,1,2],[3],[4]]
Explanation: 0->1->2->0 forms a cycle (mutually reachable), so {0,1,2} is one SCC. Vertices 3 and 4 can't reach back to earlier vertices, so they're each their own SCC.
```

### Example 2:
```
Input: n = 3, edges = [[0,1],[1,2],[2,0]]
Output: [[0,1,2]]
Explanation: All three vertices form one cycle, mutually reachable — a single SCC.
```

---

## Approach/Intuition

**Kosaraju's Algorithm (used here) — a clean two-pass DFS approach:**
1. **First DFS pass:** Run DFS on the original graph, pushing each vertex onto a stack in **post-order** (after all its descendants are fully processed) — same finishing-order trick as in DFS-based topological sort.
2. **Transpose the graph:** Reverse the direction of every edge.
3. **Second DFS pass:** Pop vertices from the stack one at a time (processing them in decreasing finish-time order); for each unvisited vertex, run DFS on the **transposed** graph — everything reached in this DFS call forms exactly one SCC.

**Key Insight:** Processing vertices in decreasing finish-time order (from the first pass) and exploring the *reversed* graph in the second pass ensures that each DFS call in step 3 explores exactly one SCC and nothing more. Intuitively: the vertex with the latest finish time in an SCC's "highest" position in the DAG of SCCs, so starting DFS from it in the reversed graph can only reach vertices within its own SCC (since edges leading to other SCCs earlier in the DAG order have been reversed and now point "backward," away from where we're starting).

---

## Algorithm Steps

1. Build the original adjacency list and its transpose (reverse) adjacency list.
2. **Pass 1:** For each unvisited vertex, run DFS on the original graph, pushing each vertex onto a stack after all its descendants are processed (post-order).
3. Reset the `visited` array.
4. **Pass 2:** Pop vertices from the stack one at a time. For each unvisited vertex, run DFS on the **transposed** graph, collecting all reached vertices into one SCC group; mark them visited.
5. Return the list of SCC groups found.

---

## Java Solution

```java
class Solution {
    private List<List<Integer>> adj, transposedAdj;
    private boolean[] visited;

    public List<List<Integer>> findSCCs(int n, int[][] edges) {
        adj = new ArrayList<>();
        transposedAdj = new ArrayList<>();
        for (int i = 0; i < n; i++) {
            adj.add(new ArrayList<>());
            transposedAdj.add(new ArrayList<>());
        }
        for (int[] edge : edges) {
            adj.get(edge[0]).add(edge[1]);
            transposedAdj.get(edge[1]).add(edge[0]); // reversed edge
        }

        // Pass 1: fill stack with vertices in post-order finish time
        visited = new boolean[n];
        Deque<Integer> stack = new ArrayDeque<>();
        for (int i = 0; i < n; i++) {
            if (!visited[i]) {
                fillOrder(i, stack);
            }
        }

        // Pass 2: DFS on transposed graph in stack order, collecting SCCs
        visited = new boolean[n];
        List<List<Integer>> result = new ArrayList<>();

        while (!stack.isEmpty()) {
            int node = stack.pop();
            if (!visited[node]) {
                List<Integer> scc = new ArrayList<>();
                collectSCC(node, scc);
                result.add(scc);
            }
        }

        return result;
    }

    private void fillOrder(int node, Deque<Integer> stack) {
        visited[node] = true;

        for (int neighbor : adj.get(node)) {
            if (!visited[neighbor]) {
                fillOrder(neighbor, stack);
            }
        }

        stack.push(node); // post-order push
    }

    private void collectSCC(int node, List<Integer> scc) {
        visited[node] = true;
        scc.add(node);

        for (int neighbor : transposedAdj.get(node)) {
            if (!visited[neighbor]) {
                collectSCC(neighbor, scc);
            }
        }
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(V + E)
- Building the transpose graph is O(V + E); both DFS passes each visit every vertex and edge once, giving O(V + E) total.

**Space Complexity:** O(V + E)
- Two adjacency lists (original and transposed), each O(V + E); the `visited` array and stack are O(V).

---

## Additional Notes

- **Edge Cases:**
  - Graph with no edges (every vertex is its own SCC).
  - Fully strongly connected graph, e.g., one big cycle (a single SCC containing all vertices).
  - Disconnected graph (each disconnected part is processed independently, correctly, since both DFS passes iterate over all unvisited vertices).
  - Self-loops (a vertex is trivially reachable from itself; doesn't change SCC grouping but is worth being aware of if edges include self-loops).
- **Common Mistakes:**
  - Skipping the "reverse the graph" step, or reversing it incorrectly (must genuinely flip edge direction — this is what makes the second DFS pass respect SCC boundaries).
  - Processing vertices in an arbitrary order in Pass 2 instead of using the stack from Pass 1 (which encodes decreasing finish time) — this is essential for correctness.
  - Forgetting to reset the `visited` array between Pass 1 and Pass 2.
- **Alternative Approaches:**
  - **Tarjan's Algorithm (single-pass):** Uses `discoveryTime`/`lowLink` (similar to bridges/articulation points) plus an explicit stack to identify SCCs in a **single** DFS pass, avoiding the need to build a transposed graph. More efficient in practice (one pass instead of two, no graph transpose needed) but conceptually more intricate to implement correctly.
