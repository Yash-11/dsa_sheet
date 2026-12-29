# Making a Large Island

## Problem Description

You are given an `n x n` binary grid `grid`. You are allowed to change **at most one** `0` to a `1`. Return the size of the **largest island** possible after making this change. An island is a group of `1`s connected 4-directionally.

**Constraints:**
- n == grid.length == grid[i].length
- 1 <= n <= 500
- `grid[i][j]` is `0` or `1`

---

## Examples

### Example 1:
```
Input: grid = [[1,0],[0,1]]
Output: 3
Explanation: Changing either 0 to 1 connects the two 1-cells into an island of size 3.
```

### Example 2:
```
Input: grid = [[1,1],[1,0]]
Output: 4
Explanation: Changing the remaining 0 to 1 makes the whole grid one island of size 4.
```

### Example 3:
```
Input: grid = [[1,1],[1,1]]
Output: 4
Explanation: The grid is already fully one island; there's no 0 to flip, so the answer is the existing island size.
```

---

## Approach/Intuition

- **Step 1 — Label existing islands:** Run DFS/BFS to find every existing island, assign each a unique ID (starting from 2, since 0 and 1 are already used), and record each island's size in a map (`islandId -> size`).
- **Step 2 — Try flipping each 0:** For every cell with value `0`, look at its up-to-4 neighbors. Collect the **distinct** island IDs among those neighbors (using a `Set` to avoid double-counting if two neighbors belong to the same island), sum their sizes, add 1 (for the flipped cell itself), and track the maximum such sum across all `0` cells.
- If the grid has no `0`s at all, the answer is simply `n * n` (the whole grid is already one island).

**Key Insight:** Pre-computing island sizes once (Step 1) turns the "what if I flip this 0" question (Step 2) into an O(1) lookup per candidate cell (just summing at most 4 neighbor sizes), instead of re-running a flood fill for every possible flip — which would be far too slow.

---

## Algorithm Steps

1. Initialize `islandId = 2` and a map `sizeOf` (island ID → size).
2. For each cell `(r, c)` with `grid[r][c] == 1` that hasn't been labeled yet: run DFS/BFS, labeling every connected cell with `islandId`, counting its size, storing `sizeOf[islandId] = size`, then increment `islandId`.
3. Initialize `maxSize = max(sizeOf.values())` if any islands exist, else 0 (handles the all-zero grid).
4. For each cell `(r, c)` with `grid[r][c] == 0`:
   - Collect the distinct island IDs among its 4 neighbors (using a `Set<Integer>`).
   - Compute `candidateSize = 1 + sum(sizeOf[id] for id in distinct neighbor IDs)`.
   - Update `maxSize = max(maxSize, candidateSize)`.
5. Return `maxSize`.

---

## Java Solution

```java
class Solution {
    public int largestIsland(int[][] grid) {
        int n = grid.length;
        Map<Integer, Integer> sizeOf = new HashMap<>();
        int islandId = 2; // start labeling from 2 (0 and 1 already used)

        // Step 1: label each existing island and record its size
        for (int r = 0; r < n; r++) {
            for (int c = 0; c < n; c++) {
                if (grid[r][c] == 1) {
                    int size = labelIsland(grid, r, c, islandId);
                    sizeOf.put(islandId, size);
                    islandId++;
                }
            }
        }

        int maxSize = 0;
        for (int size : sizeOf.values()) {
            maxSize = Math.max(maxSize, size);
        }

        int[][] directions = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};

        // Step 2: try flipping each 0, summing distinct neighboring island sizes
        for (int r = 0; r < n; r++) {
            for (int c = 0; c < n; c++) {
                if (grid[r][c] == 0) {
                    Set<Integer> neighborIslands = new HashSet<>();

                    for (int[] dir : directions) {
                        int nr = r + dir[0], nc = c + dir[1];
                        if (nr >= 0 && nr < n && nc >= 0 && nc < n && grid[nr][nc] > 1) {
                            neighborIslands.add(grid[nr][nc]);
                        }
                    }

                    int candidateSize = 1;
                    for (int id : neighborIslands) {
                        candidateSize += sizeOf.get(id);
                    }

                    maxSize = Math.max(maxSize, candidateSize);
                }
            }
        }

        return maxSize;
    }

    // Labels the entire island starting at (r, c) with the given id, returns its size
    private int labelIsland(int[][] grid, int r, int c, int id) {
        int n = grid.length;

        if (r < 0 || r >= n || c < 0 || c >= n || grid[r][c] != 1) {
            return 0;
        }

        grid[r][c] = id;
        int size = 1;

        size += labelIsland(grid, r + 1, c, id);
        size += labelIsland(grid, r - 1, c, id);
        size += labelIsland(grid, r, c + 1, id);
        size += labelIsland(grid, r, c - 1, id);

        return size;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n²)
- Step 1 (labeling islands) visits every cell once, O(n²). Step 2 (trying each 0) also visits every cell once, doing O(1) (at most 4 neighbor lookups) work per cell.

**Space Complexity:** O(n²)
- The grid is modified in place; the `sizeOf` map holds at most O(n²) entries in the worst case (many tiny islands), and recursion depth for labeling can be O(n²) in the worst case.

---

## Additional Notes

- **Edge Cases:**
  - Grid with no `0`s at all (answer is `n * n`, the whole grid is already one island — no flip needed or possible).
  - Grid with no `1`s at all (answer is 1, since flipping any single `0` creates an island of size 1).
  - A `0` cell surrounded by the *same* island on multiple sides (must count that island's size only once — this is exactly why a `Set` is used for neighbor IDs).
  - A `0` cell with no adjacent land at all (flipping it gives an island of size 1).
- **Common Mistakes:**
  - Forgetting to deduplicate neighboring island IDs, which would double-count an island's size if the flipped cell touches it from two different sides.
  - Not handling the all-`1`s or all-`0`s edge cases explicitly (though the general algorithm actually handles both correctly if implemented carefully).
  - Re-running a full flood fill for every candidate `0` cell instead of precomputing island sizes once — correct but far too slow (O(n⁴) worst case).
- **Alternative Approaches:**
  - **Union-Find:** Union all adjacent `1` cells first, tracking set sizes. For each `0`, sum the sizes of distinct neighboring roots — functionally equivalent to the DFS-labeling approach, just using Union-Find instead of flood-fill IDs.
