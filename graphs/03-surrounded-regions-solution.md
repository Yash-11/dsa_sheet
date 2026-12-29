# Surrounded Regions

## Problem Description

Given an `m x n` matrix `board` containing `'X'` and `'O'`, capture all regions of `'O'`s that are 4-directionally surrounded by `'X'`s, by flipping them to `'X'`. A region is not captured if it's connected to an `'O'` on the border of the board (directly or through other `'O'`s).

**Constraints:**
- m == board.length, n == board[i].length
- 1 <= m, n <= 200
- `board[i][j]` is `'X'` or `'O'`

---

## Examples

### Example 1:
```
Input: board = [["X","X","X","X"],["X","O","O","X"],["X","X","O","X"],["X","O","X","X"]]
Output: [["X","X","X","X"],["X","X","X","X"],["X","X","X","X"],["X","O","X","X"]]
Explanation: The 'O's in the middle are surrounded and get captured. The 'O' at the bottom is connected to the border and survives.
```

### Example 2:
```
Input: board = [["X"]]
Output: [["X"]]
Explanation: No 'O's to process.
```

---

## Approach/Intuition

- The key realization: an `'O'` is **safe** (not captured) if and only if it is connected — directly or via a chain of adjacent `'O'`s — to the border of the board. Every other `'O'` gets captured.
- Instead of checking each internal `'O'` for whether it's surrounded (hard to do directly), work backward: start flood-fills from every border `'O'`, marking all `'O'`s reachable from the border as "safe" (e.g., temporarily marked `'#'`).
- After marking all safe regions, do a single pass: any remaining `'O'` (not marked safe) gets flipped to `'X'`, and every `'#'` gets restored back to `'O'`.

**Key Insight:** It's much easier to identify the "safe" `'O'`s (those touching the border, transitively) than to check each region for being "fully surrounded." Flipping the problem — flood fill from the border inward — turns an otherwise fiddly boundary-checking problem into a straightforward multi-source flood fill.

---

## Algorithm Steps

1. For every cell on the border (`r == 0`, `r == rows-1`, `c == 0`, `c == cols-1`) that is `'O'`, run DFS/BFS, marking every connected `'O'` as `'#'` (temporarily safe marker).
2. Scan the entire board:
   - If a cell is `'O'` (never reached from the border), flip it to `'X'` (captured).
   - If a cell is `'#'` (was safe), flip it back to `'O'`.
3. Return the modified board.

---

## Java Solution

```java
class Solution {
    public void solve(char[][] board) {
        if (board == null || board.length == 0) {
            return;
        }

        int rows = board.length, cols = board[0].length;

        // Step 1: Mark all 'O's connected to the border as safe ('#')
        for (int r = 0; r < rows; r++) {
            markSafe(board, r, 0);
            markSafe(board, r, cols - 1);
        }
        for (int c = 0; c < cols; c++) {
            markSafe(board, 0, c);
            markSafe(board, rows - 1, c);
        }

        // Step 2: Flip remaining 'O's to 'X', restore '#' back to 'O'
        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (board[r][c] == 'O') {
                    board[r][c] = 'X';
                } else if (board[r][c] == '#') {
                    board[r][c] = 'O';
                }
            }
        }
    }

    private void markSafe(char[][] board, int r, int c) {
        int rows = board.length, cols = board[0].length;

        if (r < 0 || r >= rows || c < 0 || c >= cols || board[r][c] != 'O') {
            return;
        }

        board[r][c] = '#';

        markSafe(board, r + 1, c);
        markSafe(board, r - 1, c);
        markSafe(board, r, c + 1);
        markSafe(board, r, c - 1);
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(m * n)
- Each cell is visited a constant number of times: once during the border flood-fills (at most), and once during the final cleanup scan.

**Space Complexity:** O(m * n)
- Worst-case recursion depth if most of the board is one connected `'O'` region.

---

## Additional Notes

- **Edge Cases:**
  - Board with no `'O'`s at all (no changes).
  - Board where every `'O'` touches the border (nothing gets captured).
  - Single-row or single-column board (every `'O'` is on the border, so nothing is captured).
- **Common Mistakes:**
  - Trying to check each `'O'` region individually for being "surrounded" via a bottom-up check — much more error-prone than the border-first flood-fill approach.
  - Forgetting to restore `'#'` markers back to `'O'` after the border flood-fill.
  - Not covering all four border edges when seeding the initial flood-fills.
- **Alternative Approaches:**
  - **BFS with a queue** seeded with all border `'O'` cells at once (multi-source BFS) instead of recursive DFS per border cell.
  - **Union-Find:** Union all `'O'`s with a virtual "border" node; after processing, any `'O'` not connected to the border node gets captured.
