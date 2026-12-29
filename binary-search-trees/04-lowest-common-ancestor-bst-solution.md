# Lowest Common Ancestor of a BST

## Problem Description

Given a binary search tree (BST), find the lowest common ancestor (LCA) of two given nodes in the BST. According to the definition of LCA: "The lowest common ancestor is defined between two nodes `p` and `q` as the lowest node in the tree that has both `p` and `q` as descendants (where we allow a node to be a descendant of itself)."

**Constraints:**
- Number of nodes in tree is in range [2, 10^5]
- -10^9 <= Node.val <= 10^9
- All Node.val are unique
- p != q
- p and q exist in the BST

---

## Examples

### Example 1:
```
Input: root = [6,2,8,0,4,7,9,null,null,3,5], p = 2, q = 8
Output: 6
Explanation: LCA of nodes 2 and 8 is 6

        6
       / \
      2   8
     / \ / \
    0  4 7  9
      / \
     3   5
```

### Example 2:
```
Input: root = [6,2,8,0,4,7,9,null,null,3,5], p = 2, q = 4
Output: 2
Explanation: LCA of 2 and 4 is 2 (a node can be ancestor of itself)

        6
       / \
      2   8
     / \ / \
    0  4 7  9
      / \
     3   5
```

### Example 3:
```
Input: root = [2,1], p = 2, q = 1
Output: 2
```

---

## Approach/Intuition

**BST Property Advantage:** BST ordering allows efficient LCA finding without exploring both subtrees.

**Key Insight:**
- If both p and q are less than current node → LCA is in left subtree
- If both p and q are greater than current node → LCA is in right subtree
- Otherwise → current node is the LCA

**Why this works:**
- LCA is the split point where p and q diverge to different subtrees
- OR one of them is ancestor of the other

---

## Algorithm Steps

1. Start from root
2. Compare p and q with current node:
   - If both < current: go left
   - If both > current: go right
   - Otherwise: current is LCA (split point)
3. Return the LCA node

---

## Java Solution

**Iterative Approach (Optimal)**
```java
class Solution {
    public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
        TreeNode current = root;

        while (current != null) {
            // Both nodes are in left subtree
            if (p.val < current.val && q.val < current.val) {
                current = current.left;
            }
            // Both nodes are in right subtree
            else if (p.val > current.val && q.val > current.val) {
                current = current.right;
            }
            // Split point found or one is ancestor of other
            else {
                return current;
            }
        }

        return null;  // Should never reach here
    }
}
```

**Recursive Approach**
```java
class Solution {
    public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
        // Both in left subtree
        if (p.val < root.val && q.val < root.val) {
            return lowestCommonAncestor(root.left, p, q);
        }

        // Both in right subtree
        if (p.val > root.val && q.val > root.val) {
            return lowestCommonAncestor(root.right, p, q);
        }

        // Split point or one is ancestor of other
        return root;
    }
}
```

**One-liner Recursive**
```java
class Solution {
    public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
        return (p.val < root.val && q.val < root.val) ?
                lowestCommonAncestor(root.left, p, q) :
               (p.val > root.val && q.val > root.val) ?
                lowestCommonAncestor(root.right, p, q) :
                root;
    }
}
```

---

## Complexity Analysis

**Iterative Approach:**
- **Time Complexity:** O(h)
  - h = height of tree
  - Single path from root to LCA
  - Balanced BST: O(log n)
  - Skewed BST: O(n)

- **Space Complexity:** O(1)
  - Only using one pointer variable

**Recursive Approach:**
- **Time Complexity:** O(h)
- **Space Complexity:** O(h)
  - Recursion stack depth

---

## Additional Notes

- **Edge Cases:**
  - p or q is root
  - p is ancestor of q (or vice versa)
  - p and q are in different subtrees
  - Minimum tree (2 nodes)

- **Common Mistakes:**
  - Not leveraging BST property (treating as binary tree)
  - Comparing node objects instead of values
  - Not handling case where one node is ancestor of other

- **Why Current Node is LCA:**
  ```
  Three cases for current node being LCA:

  1. p in left, q in right (or vice versa)
  2. p == current, q in left or right
  3. q == current, p in left or right

  All handled by: !(both left) && !(both right)
  ```

- **Visualization:**
  ```
        6
       / \
      2   8
     / \ / \
    0  4 7  9

  LCA(2, 8):
  At 6: 2 < 6 < 8 → Split point → Return 6

  LCA(2, 4):
  At 6: both < 6 → Go left
  At 2: 2 == 2 → Return 2 (2 is ancestor of 4)

  LCA(7, 9):
  At 6: both > 6 → Go right
  At 8: 7 < 8 < 9 → Split point → Return 8
  ```

- **Comparison with Binary Tree LCA:**
  ```
  Binary Tree LCA: O(n) time - must explore both subtrees
  BST LCA: O(h) time - ordering allows single path

  BST property makes this much more efficient!
  ```

- **Split Point Concept:**
  ```
  LCA is the deepest node where:
  - One value is in left subtree
  - Other value is in right subtree
  - OR current node is one of the values
  ```

- **Step-by-step Example:**
  ```
  Tree:     6
           / \
          2   8
         /
        0

  Find LCA(0, 8):

  Step 1: At 6
          0 < 6, 8 > 6 → Different sides → 6 is LCA ✓

  Find LCA(0, 2):

  Step 1: At 6
          both < 6 → Go left

  Step 2: At 2
          0 < 2, 2 == 2 → 2 is LCA ✓
  ```

- **Similar Problems:**
  - Lowest Common Ancestor of Binary Tree (harder - no BST property)
  - Distance Between BST Nodes
  - Path Sum BST

- **Follow-up:**
  - What if nodes might not exist in tree? (need to verify existence)
  - Find distance between two nodes (find LCA first)
  - Multiple LCA queries (can we optimize?)

- **Interview Tips:**
  - Immediately mention BST property advantage
  - Explain why this is simpler than binary tree version
  - Draw example showing split point
  - Discuss iterative vs recursive tradeoffs
  - Mention O(h) vs O(n) for binary tree

- **When to Use Iterative vs Recursive:**
  - **Iterative:** Preferred (O(1) space, simple loop)
  - **Recursive:** Cleaner code, easier to understand
  - Both have same time complexity
