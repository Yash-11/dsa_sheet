# Most Stones Removed with Same Row or Column

## Problem Description

On a 2D plane, we place `n` stones at integer coordinates given by `stones[i] = [x_i, y_i]`. A stone can be removed if it shares either the same row or the same column as another stone that has **not** been removed. Return the largest possible number of stones that can be removed.

**Constraints:**
- 1 <= stones.length <= 1000
- 0 <= x_i, y_i <= 10^4
- No two stones are at the same coordinate

---

## Examples

### Example 1:
```
Input: stones = [[0,0],[0,1],[1,0],[1,2],[2,1],[2,2]]
Output: 5
Explanation: All stones except one from each connected group can be removed. Here, all 6 stones form a single connected group (via shared rows/columns), so 5 can be removed, leaving 1.
```

### Example 2:
```
Input: stones = [[0,0],[0,2],[1,1],[2,0],[2,2]]
Output: 3
Explanation: Stones form 2 connected groups; removing all but one from each group leaves 2 stones, so 5 - 2 = 3 removed.
```

---

## Approach/Intuition

- Two stones sharing a row or column are "connected" — this defines a graph where connected stones can be chained to remove all but one from each connected group (since as long as at least one other stone shares a row/column with the target, it can be removed, and the process can continue until only one remains per group).
- The key realization: for each **connected component** of stones (connected via shared rows or columns, possibly transitively through other stones), we can always remove all stones except exactly **one**. So the answer is `totalStones - numberOfConnectedComponents`.
- Use **Union-Find** to efficiently group stones into connected components: union stones that share a row or share a column. To avoid comparing every pair of stones (O(n²)), union each stone's row-coordinate and column-coordinate as if they were nodes themselves, using a combined coordinate space (e.g., offset column indices to avoid collision with row indices).

**Key Insight:** Rather than unioning stones directly (which requires checking every pair, O(n²)), union **row IDs and column IDs** as if they were graph nodes: for each stone `(x, y)`, union node `x` (representing row x) with node `y + offset` (representing column y). Stones connected via a shared row or column automatically end up in the same set, and the answer is `n - (number of distinct roots among stones)`.

---

## Algorithm Steps

1. Initialize a Union-Find structure over a combined space of row and column IDs (e.g., using offset `10001` for columns to avoid clashing with row values in range `[0, 10000]`).
2. For each stone `(x, y)`: union `x` with `y + offset`.
3. Count the number of **distinct roots** among all stones (using `find(x)` for each stone, since `x`'s root determines the connected component the stone belongs to).
4. Return `stones.length - distinctRootCount`.

---

## Java Solution

```java
class Solution {
    private Map<Integer, Integer> parent = new HashMap<>();
    private static final int OFFSET = 10001; // separates row-space from column-space

    public int removeStones(int[][] stones) {
        for (int[] stone : stones) {
            int row = stone[0];
            int col = stone[1] + OFFSET;

            parent.putIfAbsent(row, row);
            parent.putIfAbsent(col, col);

            union(row, col);
        }

        Set<Integer> distinctRoots = new HashSet<>();
        for (int[] stone : stones) {
            distinctRoots.add(find(stone[0]));
        }

        return stones.length - distinctRoots.size();
    }

    private int find(int x) {
        if (parent.get(x) != x) {
            parent.put(x, find(parent.get(x))); // path compression
        }
        return parent.get(x);
    }

    private void union(int a, int b) {
        int rootA = find(a);
        int rootB = find(b);

        if (rootA != rootB) {
            parent.put(rootA, rootB);
        }
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n * α(n))
- n stones processed, each involving near-constant-time union/find operations (amortized, thanks to path compression).

**Space Complexity:** O(n)
- The `parent` map holds at most `2n` entries (row and column IDs across all stones).

---

## Additional Notes

- **Edge Cases:**
  - Single stone (no connections possible, answer is 0 — can't remove the only stone).
  - All stones in a single row or column (all connected, answer is `n - 1`).
  - No two stones share any row or column (each is its own component, answer is 0).
- **Common Mistakes:**
  - Forgetting to offset column values, causing a row ID to collide with a column ID of the same numeric value, incorrectly merging unrelated stones.
  - Trying to union stones pairwise directly (checking every pair for shared row/column) — correct but O(n²), much slower than the row/column-node trick.
  - Miscounting connected components — remember the answer is `total - components`, not `components` itself.
- **Alternative Approaches:**
  - **DFS/BFS on an explicit stone-adjacency graph:** Build edges between stones sharing a row/column (grouping stones by row and by column first to avoid O(n²) pairwise comparison), then count connected components via DFS/BFS — equally valid, just a different graph construction than the Union-Find "row/column as node" trick.
