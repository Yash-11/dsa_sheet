# Cheapest Flights Within K Stops

## Problem Description

There are `n` cities connected by flights, given as `flights[i] = [from_i, to_i, price_i]`. Given `src`, `dst`, and `k`, find the cheapest price to travel from `src` to `dst` with **at most `k` stops** (i.e., at most `k + 1` edges/flights). If there is no such route, return `-1`.

**Constraints:**
- 1 <= n <= 100
- 0 <= flights.length <= (n * (n - 1) / 2)
- flights[i].length == 3
- 0 <= from_i, to_i < n, from_i != to_i
- 1 <= price_i <= 10^4
- 0 <= src, dst < n, src != dst
- 0 <= k < n

---

## Examples

### Example 1:
```
Input: n = 4, flights = [[0,1,100],[1,2,100],[2,0,100],[1,3,600],[2,3,200]], src = 0, dst = 3, k = 1
Output: 700
Explanation: With at most 1 stop, the route 0->1->3 costs 100+600=700. The cheaper route 0->1->2->3 (400 total) needs 2 stops, exceeding k=1.
```

### Example 2:
```
Input: n = 3, flights = [[0,1,100],[1,2,100],[0,2,500]], src = 0, dst = 2, k = 1
Output: 200
Explanation: Route 0->1->2 uses exactly 1 stop and costs 100+100=200, cheaper than the direct 500.
```

---

## Approach/Intuition

- This is a shortest-path problem with an added twist: the number of edges used is **constrained** (at most `k + 1` edges), so plain Dijkstra (which doesn't track edge count) can give a suboptimal or invalid answer if it finds a cheaper path that uses too many stops.
- Use a **Bellman-Ford-style** approach, limited to exactly `k + 1` relaxation rounds: each round represents "using one more flight." This naturally bounds the path length while still finding the minimum cost.
- Crucially, use a **snapshot of distances from the previous round** during each round's relaxation (not updating in place), so that a single round only ever represents taking exactly one additional edge — otherwise, multiple edges could be chained within a single round, violating the stop limit.

**Key Insight:** The "at most k stops" constraint is really "at most k+1 edges," and Bellman-Ford relaxation naturally corresponds to "one more edge used per round" — by capping the algorithm at `k + 1` rounds (instead of the usual `V - 1`), we directly enforce the edge-count limit while still finding minimum cost.

---

## Algorithm Steps

1. Initialize `dist[]` array of size `n` with `infinity`, except `dist[src] = 0`.
2. Repeat `k + 1` times (each round allows one more flight/edge):
   - Create a copy `temp[]` of the current `dist[]` (so updates within this round don't chain onto each other).
   - For each flight `(u, v, price)`: if `dist[u] != infinity` and `dist[u] + price < temp[v]`, update `temp[v] = dist[u] + price`.
   - Set `dist = temp` after processing all flights for this round.
3. Return `dist[dst]` if it's not infinity, otherwise return `-1`.

---

## Java Solution

```java
class Solution {
    public int findCheapestPrice(int n, int[][] flights, int src, int dst, int k) {
        int[] dist = new int[n];
        Arrays.fill(dist, Integer.MAX_VALUE);
        dist[src] = 0;

        // Allow at most k+1 edges (k stops means k+1 flights)
        for (int round = 0; round <= k; round++) {
            int[] temp = dist.clone(); // snapshot: don't chain multiple edges within one round

            for (int[] flight : flights) {
                int u = flight[0], v = flight[1], price = flight[2];

                if (dist[u] != Integer.MAX_VALUE && dist[u] + price < temp[v]) {
                    temp[v] = dist[u] + price;
                }
            }

            dist = temp;
        }

        return dist[dst] == Integer.MAX_VALUE ? -1 : dist[dst];
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(K * E)
- K+1 rounds, each scanning all E flights once.

**Space Complexity:** O(n)
- The `dist[]` array and its per-round snapshot `temp[]`.

---

## Additional Notes

- **Edge Cases:**
  - No route from `src` to `dst` at all within `k` stops (return -1).
  - `k = 0` (only direct flights allowed, i.e., a single edge).
  - `src == dst` — guaranteed not to happen per constraints, but would trivially be 0 if allowed.
  - Multiple flights between the same city pair with different prices (relaxation naturally picks the cheaper one).
- **Common Mistakes:**
  - Updating `dist[]` in place during a round instead of using a snapshot — this can incorrectly allow a path to use more than one edge within a single round, violating the stop limit and producing an answer that's too low (uses more stops than allowed).
  - Using plain Dijkstra without tracking stop count — it would find the globally cheapest path regardless of stops, which may not satisfy the `k`-stop constraint.
  - Off-by-one between "stops" and "edges" (`k` stops = `k + 1` edges = `k + 1` relaxation rounds).
- **Alternative Approaches:**
  - **Modified Dijkstra with (cost, stops) state:** Use a priority queue ordered by cost, where each queue entry also tracks the number of stops used so far; only relax further if `stops <= k`. This can be more efficient in some cases since it prioritizes cheaper paths first, though it requires careful handling to remain correct with the stop constraint (some entries may need re-exploration even if a node was "visited" with fewer stops but higher cost).
  - **BFS/DFS with memoization on (node, stopsUsed):** Explore all valid paths within the stop limit, memoizing to avoid recomputation.
