# Number of Provinces (Connected Components)

## Problem Description

There are `n` cities. Some are directly connected, forming a network, represented by an `n x n` adjacency matrix `isConnected`, where `isConnected[i][j] == 1` if the `i`th and `j`th cities are directly connected, and `0` otherwise. A **province** is a group of directly or indirectly connected cities. Return the total number of provinces.

**Constraints:**
- 1 <= n <= 200
- n == isConnected.length == isConnected[i].length
- `isConnected[i][j]` is `1` or `0`
- `isConnected[i][i] == 1`
- `isConnected[i][j] == isConnected[j][i]`

---

## Examples

### Example 1:
```
Input: isConnected = [[1,1,0],[1,1,0],[0,0,1]]
Output: 2
Explanation: Cities 0 and 1 form one province; city 2 is its own province.
```

### Example 2:
```
Input: isConnected = [[1,0,0],[0,1,0],[0,0,1]]
Output: 3
Explanation: No city is connected to any other, so each city is its own province.
```

---

## Approach/Intuition

- This is a straightforward **connected components** count in an undirected graph, where the adjacency matrix directly gives us the edges.
- For each unvisited city, run DFS/BFS to visit every city reachable from it (its whole province), marking all of them visited, then increment the province count.
- Continue until every city has been visited.

**Key Insight:** Counting provinces is identical in structure to counting islands or connected components in any graph — the adjacency matrix here just plays the role of an edge list/adjacency list.

---

## Algorithm Steps

1. Initialize a `visited[]` boolean array of size `n`, and `provinceCount = 0`.
2. For each city `i` from 0 to n-1:
   - If not visited, increment `provinceCount` and run DFS/BFS from `i`, marking every reachable city (via `isConnected[i][j] == 1`) as visited.
3. Return `provinceCount`.

---

## Java Solution

```java
class Solution {
    public int findCircleNum(int[][] isConnected) {
        int n = isConnected.length;
        boolean[] visited = new boolean[n];
        int provinceCount = 0;

        for (int i = 0; i < n; i++) {
            if (!visited[i]) {
                provinceCount++;
                dfs(isConnected, visited, i);
            }
        }

        return provinceCount;
    }

    private void dfs(int[][] isConnected, boolean[] visited, int city) {
        visited[city] = true;

        for (int neighbor = 0; neighbor < isConnected.length; neighbor++) {
            if (isConnected[city][neighbor] == 1 && !visited[neighbor]) {
                dfs(isConnected, visited, neighbor);
            }
        }
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n²)
- For each city, we scan its entire row in the adjacency matrix (O(n)), and each city is visited once, giving O(n²) total.

**Space Complexity:** O(n)
- The `visited` array plus recursion stack depth, both O(n).

---

## Additional Notes

- **Edge Cases:**
  - No cities are connected to any other (answer equals `n`).
  - All cities are connected (answer is 1).
  - Single city (`n == 1`, answer is 1, since `isConnected[0][0] == 1` by definition).
- **Common Mistakes:**
  - Forgetting that `isConnected[i][i] == 1` always (self-loops), which doesn't affect the algorithm but can confuse manual tracing.
  - Not marking the starting city as visited before recursing, potentially causing redundant work (though not infinite loops, since the matrix is symmetric and finite).
- **Alternative Approaches:**
  - **Union-Find (Disjoint Set Union):** Union city `i` and `j` whenever `isConnected[i][j] == 1`; the number of distinct roots at the end is the province count. Efficient and avoids explicit graph traversal, often preferred for this exact matrix-based formulation.
  - **BFS with a queue** instead of DFS recursion.
