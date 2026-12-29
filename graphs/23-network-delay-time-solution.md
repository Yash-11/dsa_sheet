# Network Delay Time

## Problem Description

You are given a network of `n` nodes, labeled from `1` to `n`. You are also given `times`, a list of travel times as directed edges `times[i] = (u_i, v_i, w_i)`, where `u_i` is the source node, `v_i` is the target node, and `w_i` is the time it takes for a signal to travel from source to target. We send a signal from a given node `k`. Return the minimum time it takes for **all** the `n` nodes to receive the signal. If it is impossible for all nodes to receive the signal, return `-1`.

**Constraints:**
- 1 <= n <= 100
- 1 <= times.length <= 6000
- times[i].length == 3
- 1 <= u_i, v_i <= n, u_i != v_i
- 0 <= w_i <= 100
- All pairs `(u_i, v_i)` are unique

---

## Examples

### Example 1:
```
Input: times = [[2,1,1],[2,3,1],[3,4,1]], n = 4, k = 2
Output: 2
Explanation: Signal reaches node 1 and 3 at time 1, then node 4 at time 2 (via 3). The max of all arrival times is 2.
```

### Example 2:
```
Input: times = [[1,2,1]], n = 2, k = 1
Output: 1
Explanation: Signal reaches node 2 at time 1.
```

### Example 3:
```
Input: times = [[1,2,1]], n = 2, k = 2
Output: -1
Explanation: There's no outgoing edge from node 2, so node 1 can never receive the signal.
```

---

## Approach/Intuition

- This is a direct application of **Dijkstra's algorithm**: compute the shortest time for the signal to reach every node from source `k`. Since "all nodes receive the signal" happens exactly when the *slowest* (maximum) of these shortest times finishes, the answer is `max(dist[])` — the time by which even the farthest node has received the signal.
- If any node remains unreachable (`dist[node] == infinity`), return `-1`, since the signal will never reach it.

**Key Insight:** "Minimum time for all nodes to receive the signal" is exactly "the maximum, over all nodes, of the *shortest* time to reach it from the source" — because the whole network must wait for the slowest node to be informed, but each node individually will be informed as fast as possible (via its shortest path).

---

## Algorithm Steps

1. Build a weighted adjacency list from `times` (edges are directed, weight = travel time).
2. Run Dijkstra's algorithm from source `k`, computing `dist[]` for all `n` nodes (1-indexed).
3. Find `maxDist = max(dist[1..n])`.
4. If any `dist[node] == infinity`, return `-1` (not all nodes are reachable).
5. Otherwise, return `maxDist`.

---

## Java Solution

```java
class Solution {
    public int networkDelayTime(int[][] times, int n, int k) {
        List<List<int[]>> adj = new ArrayList<>(); // adj.get(u) = list of [v, weight]
        for (int i = 0; i <= n; i++) {
            adj.add(new ArrayList<>());
        }
        for (int[] time : times) {
            int u = time[0], v = time[1], w = time[2];
            adj.get(u).add(new int[]{v, w});
        }

        int[] dist = new int[n + 1];
        Arrays.fill(dist, Integer.MAX_VALUE);
        dist[k] = 0;

        PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[0] - b[0]);
        pq.offer(new int[]{0, k}); // [distance, node]

        while (!pq.isEmpty()) {
            int[] current = pq.poll();
            int d = current[0], u = current[1];

            if (d > dist[u]) {
                continue; // stale entry
            }

            for (int[] edge : adj.get(u)) {
                int v = edge[0], weight = edge[1];

                if (dist[u] + weight < dist[v]) {
                    dist[v] = dist[u] + weight;
                    pq.offer(new int[]{dist[v], v});
                }
            }
        }

        int maxDist = 0;
        for (int node = 1; node <= n; node++) {
            if (dist[node] == Integer.MAX_VALUE) {
                return -1; // unreachable node
            }
            maxDist = Math.max(maxDist, dist[node]);
        }

        return maxDist;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O((V + E) log V)
- Standard Dijkstra's complexity using a priority queue, where V = n, E = times.length.

**Space Complexity:** O(V + E)
- Adjacency list O(V + E); `dist[]` array and priority queue are O(V) to O(E).

---

## Additional Notes

- **Edge Cases:**
  - Node `k` itself has no outgoing edges but `n == 1` (trivially, the answer is 0, since the source node already "has" the signal).
  - Some node is completely unreachable from `k` (return -1).
  - `n == 1` (single node, always returns 0 immediately since `dist[k] = 0` and there's nothing else to reach).
  - Multiple edges to the same node with different weights (Dijkstra naturally picks the shortest).
- **Common Mistakes:**
  - Forgetting that nodes are 1-indexed (not 0-indexed) in this problem — off-by-one errors in array sizing (`dist` should be size `n + 1`) are common.
  - Returning the sum of all distances instead of the maximum — the answer is about the *last* node to receive the signal, not the total signal-time across all nodes.
  - Not checking for unreachable nodes before computing the max, which could silently include `Integer.MAX_VALUE` in the max calculation.
- **Alternative Approaches:**
  - **Bellman-Ford:** Works here too since all weights are non-negative (Dijkstra is preferred for efficiency, but Bellman-Ford would also produce the correct result, just slower — O(V*E)).
  - **Floyd-Warshall:** Overkill for a single-source query, but would also work if all-pairs distances were needed for multiple queries.
