# Topological Sort (BFS - Kahn's Algorithm)

## Problem Description

Given a Directed Acyclic Graph (DAG) with `V` vertices and a list of directed edges, return a valid topological ordering of its vertices — an ordering such that for every directed edge `u -> v`, `u` comes before `v` in the ordering.

**Constraints:**
- 1 <= V <= 10^5
- 0 <= edges.length <= 10^5
- The graph is guaranteed to be a DAG (no cycle)

---

## Examples

### Example 1:
```
Input: V = 6, edges = [[5,2],[5,0],[4,0],[4,1],[2,3],[3,1]]
Output: [4,5,2,3,1,0] (one valid ordering; others may also be correct)
Explanation: Every edge u->v has u appearing before v in the output.
```

### Example 2:
```
Input: V = 3, edges = [[0,1],[1,2]]
Output: [0,1,2]
Explanation: A simple chain has exactly one valid topological order.
```

---

## Approach/Intuition

- **Kahn's Algorithm** builds the topological order by repeatedly picking off nodes that have no remaining unprocessed dependencies — i.e., nodes with **in-degree 0**.
- Compute the in-degree (number of incoming edges) for every node. Nodes with in-degree 0 have no prerequisites and can safely go first.
- Process these nodes with BFS: dequeue a node, add it to the result, then "remove" its outgoing edges by decrementing the in-degree of its neighbors. Any neighbor whose in-degree drops to 0 becomes newly available and is enqueued.

**Key Insight:** In-degree 0 exactly captures "no unresolved dependencies." As we process nodes and virtually remove their outgoing edges, more nodes become in-degree 0 in a cascading fashion — this cascade is precisely a valid topological order, and it also doubles as a cycle detector (if some nodes never reach in-degree 0, a cycle exists — see Course Schedule).

---

## Algorithm Steps

1. Build adjacency list from the edges, and compute `inDegree[]` for every vertex.
2. Initialize a queue with all vertices having `inDegree == 0`.
3. Initialize an empty result list.
4. While the queue is non-empty:
   - Dequeue a vertex, append it to the result.
   - For each neighbor, decrement its in-degree; if it becomes 0, enqueue it.
5. Return the result list (its size should equal V if the graph is truly a DAG).

---

## Java Solution

```java
class Solution {
    public int[] topologicalSort(int V, int[][] edges) {
        List<List<Integer>> adj = new ArrayList<>();
        for (int i = 0; i < V; i++) {
            adj.add(new ArrayList<>());
        }

        int[] inDegree = new int[V];

        for (int[] edge : edges) {
            int u = edge[0], v = edge[1];
            adj.get(u).add(v);
            inDegree[v]++;
        }

        Queue<Integer> queue = new LinkedList<>();
        for (int i = 0; i < V; i++) {
            if (inDegree[i] == 0) {
                queue.offer(i);
            }
        }

        int[] result = new int[V];
        int index = 0;

        while (!queue.isEmpty()) {
            int node = queue.poll();
            result[index++] = node;

            for (int neighbor : adj.get(node)) {
                inDegree[neighbor]--;
                if (inDegree[neighbor] == 0) {
                    queue.offer(neighbor);
                }
            }
        }

        return result; // index should equal V if the input is truly a DAG
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(V + E)
- Building the graph and in-degree array is O(V + E); the BFS traversal visits every vertex once and every edge once during in-degree decrements.

**Space Complexity:** O(V + E)
- Adjacency list O(V + E); in-degree array, queue, and result array are all O(V).

---

## Additional Notes

- **Edge Cases:**
  - Graph with no edges (any order of vertices is valid; all start with in-degree 0).
  - Disconnected DAG components (Kahn's algorithm handles this naturally since it seeds the queue with all in-degree-0 nodes across the whole graph).
  - Multiple valid topological orders exist when several nodes have in-degree 0 simultaneously — the specific order depends on the order nodes are enqueued/processed.
- **Common Mistakes:**
  - Applying this algorithm to a graph that actually contains a cycle without checking `index == V` afterward — the result would be incomplete/invalid.
  - Reversing edge direction when building the adjacency list or in-degree count.
  - Forgetting to decrement in-degree for *all* neighbors of a processed node before moving on.
- **Alternative Approaches:**
  - **DFS-based topological sort:** Recursively visit nodes, pushing each onto a stack after all its descendants have been processed (post-order), then reverse the stack. Conceptually different but produces an equally valid topological order.
