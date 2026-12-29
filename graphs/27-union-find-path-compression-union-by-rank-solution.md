# Implement Union-Find with Path Compression and Union by Rank

## Problem Description

Implement a **Disjoint Set Union (DSU) / Union-Find** data structure supporting two operations efficiently over `n` elements (labeled `0` to `n-1`):
- `find(x)`: return the representative (root) of the set containing `x`.
- `union(x, y)`: merge the sets containing `x` and `y`.

Optimize using **path compression** (in `find`) and **union by rank** (in `union`) to achieve near-constant amortized time per operation.

**Constraints:**
- 1 <= n <= 10^5
- Up to 10^5 union/find operations

---

## Examples

### Example 1:
```
Operations: union(0,1), union(1,2), find(0), find(2)
Output: find(0) == find(2) (true, both return the same root)
Explanation: After unioning 0-1 and 1-2, all three elements belong to the same connected set.
```

### Example 2:
```
Operations: union(0,1), find(2)
Output: find(2) == 2
Explanation: Element 2 hasn't been unioned with anything, so it's its own root.
```

---

## Approach/Intuition

- **Naive Union-Find:** Each element points to a parent; `find` walks up parent pointers until reaching a node that is its own parent (the root). Without optimization, chains can grow long (O(n) per `find` in the worst case).
- **Path Compression:** During `find(x)`, once the root is found, make every node along the path point *directly* to the root. This flattens the tree over time, dramatically speeding up future `find` calls.
- **Union by Rank (or size):** When merging two sets, always attach the smaller/shallower tree under the root of the larger/deeper tree, rather than arbitrarily. This keeps trees shallow, preventing the worst-case long chains that naive unioning could create.
- Together, these two optimizations give an amortized time complexity of **O(α(n))** per operation, where α is the inverse Ackermann function — effectively constant for all practical input sizes.

**Key Insight:** Path compression and union by rank complement each other: union by rank keeps trees balanced during construction, while path compression aggressively flattens trees during queries. Either optimization alone gives good (but not optimal) performance; combined, they give the near-constant-time guarantee that makes Union-Find practical for huge inputs.

---

## Algorithm Steps

**find(x):**
1. If `parent[x] == x`, return `x` (it's the root).
2. Otherwise, recursively find the root of `parent[x]`, and set `parent[x]` directly to that root (path compression) before returning it.

**union(x, y):**
1. Find the roots `rootX = find(x)` and `rootY = find(y)`.
2. If `rootX == rootY`, they're already in the same set — do nothing.
3. Otherwise, attach the root with smaller rank under the root with larger rank (union by rank). If ranks are equal, pick either as the new root and increment its rank.

---

## Java Solution

```java
class UnionFind {
    private int[] parent;
    private int[] rank;

    public UnionFind(int n) {
        parent = new int[n];
        rank = new int[n];
        for (int i = 0; i < n; i++) {
            parent[i] = i; // each element starts as its own root
        }
    }

    // Find with path compression
    public int find(int x) {
        if (parent[x] != x) {
            parent[x] = find(parent[x]); // flatten the path to the root
        }
        return parent[x];
    }

    // Union by rank
    public boolean union(int x, int y) {
        int rootX = find(x);
        int rootY = find(y);

        if (rootX == rootY) {
            return false; // already in the same set
        }

        if (rank[rootX] < rank[rootY]) {
            parent[rootX] = rootY;
        } else if (rank[rootX] > rank[rootY]) {
            parent[rootY] = rootX;
        } else {
            parent[rootY] = rootX;
            rank[rootX]++;
        }

        return true; // successfully merged two distinct sets
    }

    public boolean connected(int x, int y) {
        return find(x) == find(y);
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(α(n)) amortized per operation
- Where α is the inverse Ackermann function, which grows so slowly it's effectively a constant (< 5) for any realistic input size. Without both optimizations, worst-case `find` can degrade to O(n).

**Space Complexity:** O(n)
- The `parent[]` and `rank[]` arrays, each of size n.

---

## Additional Notes

- **Edge Cases:**
  - `union(x, x)` (unioning an element with itself — should be a no-op, correctly handled since `find(x) == find(x)`).
  - Repeated unions of already-connected elements (returns `false`, no structural change).
  - Single element (`n == 1`, trivially its own root).
- **Common Mistakes:**
  - Implementing `find` without path compression, or `union` without union by rank/size — either omission still works correctly but loses the near-constant-time guarantee.
  - In `union`, merging by comparing values directly instead of comparing `rank`, which can lead to unbalanced trees.
  - Forgetting to increment rank when merging two trees of *equal* rank (this is the only case where the resulting tree's height actually increases).
- **Alternative Approaches:**
  - **Union by size** instead of rank: track the number of elements in each set instead of tree height, and attach the smaller set under the larger — functionally equivalent performance guarantee, often considered slightly more intuitive.
  - **Iterative path compression:** Use a loop instead of recursion in `find` to avoid recursion overhead/stack depth on very large chains before compression kicks in.
