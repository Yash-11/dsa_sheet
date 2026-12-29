# Delete Node in a BST

## Problem Description

Given a root node reference of a BST and a key, delete the node with the given key in the BST. Return the root node reference (possibly updated) of the BST.

The deletion can be divided into two stages:
1. Search for the node to remove
2. If found, delete the node

**Constraints:**
- Number of nodes in tree is in range [0, 10^4]
- -10^5 <= Node.val <= 10^5
- Each node has a unique value
- root is a valid BST
- -10^5 <= key <= 10^5

---

## Examples

### Example 1:
```
Input: root = [5,3,6,2,4,null,7], key = 3
Output: [5,4,6,2,null,null,7]

Before:      5              After:     5
           /   \                      /   \
          3     6                    4     6
         / \     \                  /       \
        2   4     7                2         7

Explanation: Delete 3, replace with 4 (inorder successor)
```

### Example 2:
```
Input: root = [5,3,6,2,4,null,7], key = 0
Output: [5,3,6,2,4,null,7]
Explanation: Key doesn't exist, tree unchanged
```

### Example 3:
```
Input: root = [], key = 0
Output: []
```

---

## Approach/Intuition

**Three Cases for Deletion:**

**Case 1: Node is a leaf (no children)**
- Simply remove the node (return null)

**Case 2: Node has one child**
- Replace node with its child

**Case 3: Node has two children**
- Find inorder successor (smallest in right subtree) OR inorder predecessor (largest in left subtree)
- Replace node's value with successor/predecessor
- Delete the successor/predecessor

**Key Insight:** For two children, we replace with inorder successor to maintain BST property.

---

## Algorithm Steps

1. **Find the node:**
   - If key < root.val, search left subtree
   - If key > root.val, search right subtree
   - If key == root.val, found it

2. **Delete the node:**
   - **No children:** Return null
   - **One child:** Return the non-null child
   - **Two children:**
     - Find inorder successor (min value in right subtree)
     - Replace node's value with successor's value
     - Delete successor from right subtree

---

## Java Solution

**Approach 1: Using Inorder Successor**
```java
class Solution {
    public TreeNode deleteNode(TreeNode root, int key) {
        if (root == null) {
            return null;
        }

        // Search for the node to delete
        if (key < root.val) {
            root.left = deleteNode(root.left, key);
        } else if (key > root.val) {
            root.right = deleteNode(root.right, key);
        } else {
            // Found the node to delete

            // Case 1: No children (leaf node)
            if (root.left == null && root.right == null) {
                return null;
            }

            // Case 2: One child
            if (root.left == null) {
                return root.right;  // Replace with right child
            }
            if (root.right == null) {
                return root.left;   // Replace with left child
            }

            // Case 3: Two children
            // Find inorder successor (smallest in right subtree)
            TreeNode successor = findMin(root.right);

            // Replace node's value with successor's value
            root.val = successor.val;

            // Delete the successor from right subtree
            root.right = deleteNode(root.right, successor.val);
        }

        return root;
    }

    private TreeNode findMin(TreeNode node) {
        while (node.left != null) {
            node = node.left;
        }
        return node;
    }
}
```

**Approach 2: Using Inorder Predecessor**
```java
class Solution {
    public TreeNode deleteNode(TreeNode root, int key) {
        if (root == null) return null;

        if (key < root.val) {
            root.left = deleteNode(root.left, key);
        } else if (key > root.val) {
            root.right = deleteNode(root.right, key);
        } else {
            // No children or one child
            if (root.left == null) return root.right;
            if (root.right == null) return root.left;

            // Two children: use predecessor (max in left subtree)
            TreeNode predecessor = findMax(root.left);
            root.val = predecessor.val;
            root.left = deleteNode(root.left, predecessor.val);
        }

        return root;
    }

    private TreeNode findMax(TreeNode node) {
        while (node.right != null) {
            node = node.right;
        }
        return node;
    }
}
```

**Iterative Approach (More Complex)**
```java
class Solution {
    public TreeNode deleteNode(TreeNode root, int key) {
        TreeNode parent = null;
        TreeNode current = root;

        // Find the node and its parent
        while (current != null && current.val != key) {
            parent = current;
            if (key < current.val) {
                current = current.left;
            } else {
                current = current.right;
            }
        }

        // Node not found
        if (current == null) return root;

        // Node has at most one child
        if (current.left == null || current.right == null) {
            TreeNode child = (current.left != null) ? current.left : current.right;

            if (parent == null) {
                return child;  // Deleting root
            }

            if (parent.left == current) {
                parent.left = child;
            } else {
                parent.right = child;
            }
        } else {
            // Node has two children
            TreeNode successorParent = current;
            TreeNode successor = current.right;

            while (successor.left != null) {
                successorParent = successor;
                successor = successor.left;
            }

            current.val = successor.val;

            if (successorParent.left == successor) {
                successorParent.left = successor.right;
            } else {
                successorParent.right = successor.right;
            }
        }

        return root;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(h)
- h = height of tree
- Search for node: O(h)
- Delete operation: O(h) in worst case (finding successor/predecessor)
- Balanced tree: O(log n)
- Skewed tree: O(n)

**Space Complexity:**
- Recursive: O(h) - recursion stack
- Iterative: O(1)

---

## Additional Notes

- **Edge Cases:**
  - Empty tree
  - Deleting root node
  - Key doesn't exist
  - Single node tree
  - Node with no children
  - Node with one child
  - Node with two children

- **Common Mistakes:**
  - Not handling all three deletion cases
  - Not updating parent pointers correctly
  - Forgetting to return updated root
  - Not maintaining BST property after deletion

- **Inorder Successor vs Predecessor:**
  ```
  Successor: Smallest in right subtree (leftmost in right)
  Predecessor: Largest in left subtree (rightmost in left)

  Both maintain BST property when replacing deleted node
  ```

- **Why Successor/Predecessor Works:**
  ```
  Tree:      5
            / \
           3   7
          / \   \
         2   4   8

  Delete 5:
  Successor = 7 (min in right subtree)
  Result:    7
            / \
           3   8
          / \
         2   4

  BST property maintained:
  - All left < 7
  - All right > 7
  ```

- **Step-by-step Example:**
  ```
  Delete 3 from:
       5
      / \
     3   6
    / \
   2   4

  Step 1: Find node 3 (has two children)
  Step 2: Find successor = min(right subtree) = 4
  Step 3: Replace 3 with 4:
       5
      / \
     4   6
    /
   2
  Step 4: Delete original 4 (leaf node)
  Final:
       5
      / \
     4   6
    /
   2
  ```

- **Visualization of Cases:**
  ```
  Case 1 (Leaf):
       5              5
      /      →       /
     3              (deleted)

  Case 2 (One child):
       5              5
      /      →       /
     3              2
    /
   2

  Case 3 (Two children):
       5              5
      / \     →      / \
     3   6          4   6
    / \            /
   2   4          2
  ```

- **Similar Problems:**
  - Insert into a BST
  - Trim a BST
  - Construct BST from Preorder
  - Recover Binary Search Tree

- **Follow-up:**
  - What if we need to delete multiple nodes?
  - How to handle duplicate values?
  - Can we delete without recursion more cleanly?

- **Interview Tips:**
  - Draw all three cases clearly
  - Explain why successor maintains BST property
  - Discuss both successor and predecessor approaches
  - Walk through example with two children case
  - Mention time complexity for balanced vs skewed trees

- **When to Use Successor vs Predecessor:**
  - Either works correctly
  - Successor is more common in interviews
  - Can alternate between both for better balance (though complex)
