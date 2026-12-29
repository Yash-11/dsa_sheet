# Validate Binary Search Tree

## Problem Description

Given the `root` of a binary tree, determine if it is a valid binary search tree (BST).

A valid BST is defined as follows:
- The left subtree of a node contains only nodes with keys less than the node's key
- The right subtree of a node contains only nodes with keys greater than the node's key
- Both left and right subtrees must also be binary search trees

**Constraints:**
- Number of nodes in tree is in range [1, 10^4]
- -2^31 <= Node.val <= 2^31 - 1

---

## Examples

### Example 1:
```
Input: root = [2,1,3]
Output: true

    2
   / \
  1   3
```

### Example 2:
```
Input: root = [5,1,4,null,null,3,6]
Output: false
Explanation: Root's right child is 4, but 4 < 5

    5
   / \
  1   4
     / \
    3   6
```

### Example 3:
```
Input: root = [5,4,6,null,null,3,7]
Output: false
Explanation: Node 3 is in right subtree of 5, but 3 < 5

    5
   / \
  4   6
     / \
    3   7
```

---

## Approach/Intuition

**Common Mistake:** Just checking `left.val < node.val < right.val` is NOT enough!

**Key Insight:** Every node must satisfy constraints from ALL its ancestors.

**Valid Range Approach:**
- Each node must be within a valid range [min, max]
- Left child's range: [min, node.val)
- Right child's range: (node.val, max]

**Inorder Traversal Approach:**
- Inorder traversal of BST produces sorted sequence
- Keep track of previous value
- If current <= previous, not a valid BST

---

## Algorithm Steps

**Approach 1: Range Validation**
1. Start with root, range = [-∞, +∞]
2. For each node, check if value is within range
3. Recurse on left child with range [min, node.val]
4. Recurse on right child with range [node.val, max]

**Approach 2: Inorder Traversal**
1. Perform inorder traversal
2. Track previous node value
3. Ensure current > previous at each step

---

## Java Solution

**Approach 1: Range Validation (Recommended)**
```java
class Solution {
    public boolean isValidBST(TreeNode root) {
        return validate(root, null, null);
    }

    private boolean validate(TreeNode node, Integer min, Integer max) {
        // Empty tree is valid
        if (node == null) {
            return true;
        }

        // Check if current node violates range constraints
        if ((min != null && node.val <= min) ||
            (max != null && node.val >= max)) {
            return false;
        }

        // Validate left subtree (upper bound is current value)
        // and right subtree (lower bound is current value)
        return validate(node.left, min, node.val) &&
               validate(node.right, node.val, max);
    }
}
```

**Approach 2: Inorder Traversal**
```java
class Solution {
    private Integer prev = null;

    public boolean isValidBST(TreeNode root) {
        return inorder(root);
    }

    private boolean inorder(TreeNode node) {
        if (node == null) {
            return true;
        }

        // Check left subtree
        if (!inorder(node.left)) {
            return false;
        }

        // Check current node
        if (prev != null && node.val <= prev) {
            return false;
        }
        prev = node.val;

        // Check right subtree
        return inorder(node.right);
    }
}
```

**Approach 3: Iterative Inorder**
```java
class Solution {
    public boolean isValidBST(TreeNode root) {
        Stack<TreeNode> stack = new Stack<>();
        TreeNode current = root;
        Integer prev = null;

        while (current != null || !stack.isEmpty()) {
            // Go to leftmost node
            while (current != null) {
                stack.push(current);
                current = current.left;
            }

            current = stack.pop();

            // Check if current value > previous value
            if (prev != null && current.val <= prev) {
                return false;
            }
            prev = current.val;

            current = current.right;
        }

        return true;
    }
}
```

---

## Complexity Analysis

**All Approaches:**
- **Time Complexity:** O(n)
  - Visit each node exactly once

- **Space Complexity:**
  - Range validation: O(h) - recursion stack (h = height)
  - Recursive inorder: O(h)
  - Iterative inorder: O(h) - explicit stack

---

## Additional Notes

- **Edge Cases:**
  - Empty tree (valid BST)
  - Single node (valid BST)
  - All values same (invalid)
  - Integer overflow (use Long or null)
  - Negative values

- **Common Mistakes:**
  ```java
  // WRONG: Only checks immediate children
  boolean isValidBST(TreeNode node) {
      if (node == null) return true;
      if (node.left != null && node.left.val >= node.val) return false;
      if (node.right != null && node.right.val <= node.val) return false;
      return isValidBST(node.left) && isValidBST(node.right);
  }

  // Fails for:
  //     5
  //    / \
  //   1   6
  //      / \
  //     3   7
  // Node 3 is in right subtree of 5, but 3 < 5!
  ```

- **Why Range Approach Works:**
  ```
  Tree:     5
           / \
          3   8
         / \
        1   4

  Node 5: range [-∞, +∞] ✓
  Node 3: range [-∞, 5] ✓
  Node 8: range [5, +∞] ✓
  Node 1: range [-∞, 3] ✓
  Node 4: range [3, 5] ✓
  ```

- **Why Use Integer (nullable) instead of int:**
  ```java
  // Problem: If tree contains Integer.MIN_VALUE or MAX_VALUE
  // Using Long.MIN_VALUE and Long.MAX_VALUE works
  // OR use null to represent no bound
  ```

- **Inorder Traversal Property:**
  ```
  BST inorder: [1, 3, 4, 5, 8] (strictly increasing)
  Invalid: [1, 3, 3, 5, 8] (3 appears twice - not strictly increasing)
  ```

- **Visualization of Invalid BST:**
  ```
      10
     /  \
    5   15
       /  \
      6   20

  Node 6 is in right subtree of 10, but 6 < 10 ✗
  ```

- **Similar Problems:**
  - Validate Binary Tree (not BST)
  - Kth Smallest Element in BST
  - Inorder Successor in BST
  - Recover Binary Search Tree

- **Follow-up:**
  - What if some nodes can be equal? (need to adjust <= to <)
  - How to fix an invalid BST? (depends on what's invalid)
  - Find the node that violates BST property

- **Interview Tips:**
  - Explain why checking only children doesn't work
  - Draw the invalid example (Example 3)
  - Discuss both range and inorder approaches
  - Mention edge case with Integer min/max values
  - Range validation is usually preferred

- **Which Approach to Use:**
  - **Range Validation:** More intuitive, directly checks BST property
  - **Inorder Traversal:** Leverages BST property elegantly
  - Both are equally valid, choose based on comfort
