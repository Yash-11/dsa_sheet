# Number of Connected Components

## Problem Description

Given `n` nodes labeled `0` to `n-1` and a list of undirected `edges`, return the number of connected components in the graph.

**Constraints:**
- 1 <= n <= 2000
- 0 <= edges.length <= 5000
- edges[i].length == 2
- 0 <= a_i, b_i < n
- a_i != b_i
- No duplicate edges

---

## Examples

### Example 1:
```
Input: n = 5, edges = [[0,1],[1,2],[3,4]]
Output: 2
Explanation: {0,1,2} form one component; {3,4} form another.
```

### Example 2:
```
Input: n = 5, edges = [[0,1],[1,2],[2,3],[3,4]]
Output: 1
Explanation: All nodes are connected in a single chain.
```

---

## Approach/Intuition

**Union-Find Approach (used here):**
- Start with `n` separate components (each node its own set).
- For each edge `(u, v)`, union the sets containing `u` and `v`. Each successful union (merging two previously separate sets) reduces the component count by 1.
- The final component count is `n` minus the number of successful unions.

**DFS/BFS Approach (alternative):**
- Build an adjacency list; for each unvisited node, run DFS/BFS to mark its entire component, incrementing a counter once per new component found.

**Key Insight:** Union-Find is particularly elegant for this problem because it doesn't require building an explicit adjacency list — the answer naturally falls out of tracking how many "merges" actually reduced the set count, without any separate traversal step.

---

## Algorithm Steps

1. Initialize a Union-Find structure with `n` elements, each its own root, and `componentCount = n`.
2. For each edge `(u, v)`:
   - If `find(u) != find(v)`, union them and decrement `componentCount`.
3. Return `componentCount`.

---

## Java Solution

```java
class Solution {
    private int[] parent;
    private int[] rank;

    public int countComponents(int n, int[][] edges) {
        parent = new int[n];
        rank = new int[n];
        for (int i = 0; i < n; i++) {
            parent[i] = i;
        }

        int componentCount = n;

        for (int[] edge : edges) {
            int rootA = find(edge[0]);
            int rootB = find(edge[1]);

            if (rootA != rootB) {
                union(rootA, rootB);
                componentCount--; // merging two sets reduces total components by 1
            }
        }

        return componentCount;
    }

    private int find(int x) {
        if (parent[x] != x) {
            parent[x] = find(parent[x]); // path compression
        }
        return parent[x];
    }

    private void union(int rootA, int rootB) {
        if (rank[rootA] < rank[rootB]) {
            parent[rootA] = rootB;
        } else if (rank[rootA] > rank[rootB]) {
            parent[rootB] = rootA;
        } else {
            parent[rootB] = rootA;
            rank[rootA]++;
        }
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(E * α(n))
- E union/find operations, each nearly O(1) amortized (inverse Ackermann function) thanks to path compression and union by rank.

**Space Complexity:** O(n)
- The `parent[]` and `rank[]` arrays.

---

## Additional Notes

- **Edge Cases:**
  - No edges at all (`componentCount = n`, every node is its own component).
  - All nodes connected in one component (`componentCount = 1`).
  - Disconnected pairs/groups of nodes.
- **Common Mistakes:**
  - Decrementing `componentCount` unconditionally on every edge instead of only when `find(u) != find(v)` — would undercount when redundant/cycle-forming edges are present.
  - Forgetting to initialize `parent[i] = i` for all nodes before processing edges.
  - Using a naive Union-Find without path compression/union by rank, leading to unnecessarily slow performance on large inputs (still correct, just slower).
- **Alternative Approaches:**
  - **DFS/BFS:** Build an adjacency list, then run DFS/BFS from each unvisited node, incrementing a counter each time a new component is started — equally valid, O(V + E) time, sometimes more intuitive.
