# Search in a BST

## Problem Description

You are given the `root` of a binary search tree (BST) and an integer `val`. Find the node in the BST whose value equals `val` and return the subtree rooted at that node. If such a node does not exist, return `null`.

**Constraints:**
- Number of nodes in the tree is in range [1, 5000]
- 1 <= Node.val <= 10^7
- root is a binary search tree
- 1 <= val <= 10^7

---

## Examples

### Example 1:
```
Input: root = [4,2,7,1,3], val = 2
Output: [2,1,3]

Tree:
      4
     / \
    2   7
   / \
  1   3

Found node 2 with its subtree
```

### Example 2:
```
Input: root = [4,2,7,1,3], val = 5
Output: null
Explanation: 5 doesn't exist in the tree
```

---

## Approach/Intuition

**BST Property:** For any node:
- Left subtree contains only nodes with values < node.val
- Right subtree contains only nodes with values > node.val

**Key Insight:** Use BST property to navigate directly to target, similar to binary search in array.

**Strategy:**
- If current node value == target, found it
- If target < current value, search left subtree
- If target > current value, search right subtree

---

## Algorithm Steps

1. Start from root
2. While current node is not null:
   - If current.val == val, return current node
   - If val < current.val, go to left child
   - If val > current.val, go to right child
3. If not found, return null

---

## Java Solution

**Iterative Approach (Recommended)**
```java
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
    public TreeNode searchBST(TreeNode root, int val) {
        TreeNode current = root;

        while (current != null) {
            if (current.val == val) {
                return current;  // Found the node
            } else if (val < current.val) {
                current = current.left;  // Search left
            } else {
                current = current.right;  // Search right
            }
        }

        return null;  // Not found
    }
}
```

**Recursive Approach**
```java
class Solution {
    public TreeNode searchBST(TreeNode root, int val) {
        // Base case: empty tree or found
        if (root == null || root.val == val) {
            return root;
        }

        // Recursive case: search left or right
        if (val < root.val) {
            return searchBST(root.left, val);
        } else {
            return searchBST(root.right, val);
        }
    }
}
```

**One-liner Recursive**
```java
class Solution {
    public TreeNode searchBST(TreeNode root, int val) {
        return root == null || root.val == val ? root :
               val < root.val ? searchBST(root.left, val) :
                              searchBST(root.right, val);
    }
}
```

---

## Complexity Analysis

**Iterative Approach:**
- **Time Complexity:** O(h) where h is height
  - Best case (balanced): O(log n)
  - Worst case (skewed): O(n)

- **Space Complexity:** O(1)
  - Only using one pointer variable

**Recursive Approach:**
- **Time Complexity:** O(h)
  - Same as iterative

- **Space Complexity:** O(h)
  - Recursion stack depth
  - Best case: O(log n)
  - Worst case: O(n)

---

## Additional Notes

- **Edge Cases:**
  - Empty tree (root is null)
  - Single node tree
  - Target is root
  - Target is leaf
  - Target doesn't exist

- **Common Mistakes:**
  - Searching entire tree instead of using BST property
  - Not handling null nodes
  - Returning wrong subtree
  - Modifying the tree while searching

- **BST Property Verification:**
  ```
  For valid BST search:
  - Every comparison eliminates a subtree
  - Path from root to target is unique
  - No need to backtrack
  ```

- **Visualization:**
  ```
  Tree:     4
           / \
          2   7
         / \
        1   3

  Search for 3:
  Start at 4: 3 < 4 → go left
  At node 2: 3 > 2 → go right
  At node 3: 3 == 3 → found!
  ```

- **Comparison with Binary Tree Search:**
  ```
  Binary Tree: Must check all nodes → O(n)
  BST: Use ordering property → O(h)
  ```

- **Similar Problems:**
  - Insert into a BST
  - Delete Node in a BST
  - Validate Binary Search Tree
  - Closest BST Value
  - Search in a Sorted Array (similar logic)

- **Follow-up:**
  - What if we want to find the closest value to target?
  - What if we want to find all nodes in a range?
  - How to handle duplicate values?

- **Interview Tips:**
  - Mention BST property explicitly
  - Compare to binary search in array
  - Discuss time complexity for balanced vs skewed trees
  - Iterative is preferred for O(1) space

- **When to Use Which Approach:**
  - **Iterative:** Preferred for space efficiency
  - **Recursive:** Cleaner code, easier to understand
  - Both have same time complexity
