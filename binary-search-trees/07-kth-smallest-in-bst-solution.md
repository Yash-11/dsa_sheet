# Kth Smallest Element in a BST

## Problem Description

Given the `root` of a binary search tree, and an integer `k`, return the `kth` smallest value (1-indexed) of all the values of the nodes in the tree.

**Constraints:**
- Number of nodes in tree is n
- 1 <= k <= n <= 10^4
- 0 <= Node.val <= 10^4

**Follow-up:** If the BST is modified often (insert/delete operations) and you need to find the kth smallest frequently, how would you optimize?

---

## Examples

### Example 1:
```
Input: root = [3,1,4,null,2], k = 1
Output: 1

    3
   / \
  1   4
   \
    2

Inorder: [1, 2, 3, 4]
1st smallest = 1
```

### Example 2:
```
Input: root = [5,3,6,2,4,null,null,1], k = 3
Output: 3

      5
     / \
    3   6
   / \
  2   4
 /
1

Inorder: [1, 2, 3, 4, 5, 6]
3rd smallest = 3
```

---

## Approach/Intuition

**Key Insight:** Inorder traversal of BST gives elements in sorted (ascending) order.

**Strategy:**
1. Perform inorder traversal
2. Count nodes visited
3. When count reaches k, that's the answer

**Optimization:** Stop traversal once kth element is found (no need to traverse entire tree).

---

## Algorithm Steps

**Iterative Inorder (Recommended):**
1. Use stack for iterative inorder traversal
2. Keep count of nodes visited
3. When count == k, return current node's value

**Recursive Inorder:**
1. Recursively traverse left → process node → traverse right
2. Maintain counter
3. Return when counter reaches k

---

## Java Solution

**Approach 1: Iterative Inorder (Optimal)**
```java
class Solution {
    public int kthSmallest(TreeNode root, int k) {
        Stack<TreeNode> stack = new Stack<>();
        TreeNode current = root;
        int count = 0;

        while (current != null || !stack.isEmpty()) {
            // Go to leftmost node
            while (current != null) {
                stack.push(current);
                current = current.left;
            }

            // Process current node
            current = stack.pop();
            count++;

            // Check if this is the kth element
            if (count == k) {
                return current.val;
            }

            // Move to right subtree
            current = current.right;
        }

        return -1;  // Should never reach here if k is valid
    }
}
```

**Approach 2: Recursive Inorder**
```java
class Solution {
    private int count = 0;
    private int result = -1;

    public int kthSmallest(TreeNode root, int k) {
        inorder(root, k);
        return result;
    }

    private void inorder(TreeNode node, int k) {
        if (node == null) {
            return;
        }

        // Traverse left subtree
        inorder(node.left, k);

        // Process current node
        count++;
        if (count == k) {
            result = node.val;
            return;
        }

        // Traverse right subtree
        inorder(node.right, k);
    }
}
```

**Approach 3: Store All Elements (Not Optimal)**
```java
class Solution {
    public int kthSmallest(TreeNode root, int k) {
        List<Integer> sorted = new ArrayList<>();
        inorder(root, sorted);
        return sorted.get(k - 1);  // k is 1-indexed
    }

    private void inorder(TreeNode node, List<Integer> sorted) {
        if (node == null) return;
        inorder(node.left, sorted);
        sorted.add(node.val);
        inorder(node.right, sorted);
    }
}
```

**Follow-up: Augmented BST (Frequent Queries)**
```java
// Add size field to TreeNode
class TreeNodeWithSize {
    int val;
    TreeNodeWithSize left, right;
    int size;  // Size of subtree rooted at this node

    TreeNodeWithSize(int val) {
        this.val = val;
        this.size = 1;
    }
}

class Solution {
    public int kthSmallest(TreeNodeWithSize root, int k) {
        // Size of left subtree
        int leftSize = (root.left != null) ? root.left.size : 0;

        if (k <= leftSize) {
            // kth smallest is in left subtree
            return kthSmallest(root.left, k);
        } else if (k == leftSize + 1) {
            // Current node is the kth smallest
            return root.val;
        } else {
            // kth smallest is in right subtree
            // Adjust k by excluding left subtree and current node
            return kthSmallest(root.right, k - leftSize - 1);
        }
    }
}
```

---

## Complexity Analysis

**Iterative/Recursive Inorder:**
- **Time Complexity:** O(h + k)
  - h = height of tree
  - Go down to leftmost node: O(h)
  - Process k nodes: O(k)
  - Best case: O(k) when k is small
  - Worst case: O(n) when k = n

- **Space Complexity:** O(h)
  - Stack/recursion depth

**Storing All Elements:**
- **Time Complexity:** O(n)
- **Space Complexity:** O(n)

**Augmented BST (Follow-up):**
- **Time Complexity:** O(h)
  - Direct path to kth element
- **Space Complexity:** O(1) for query
  - O(n) for storing size information

---

## Additional Notes

- **Edge Cases:**
  - k = 1 (smallest element - leftmost node)
  - k = n (largest element - rightmost node)
  - Single node tree
  - Skewed tree (all left or all right)

- **Common Mistakes:**
  - Forgetting k is 1-indexed
  - Not stopping traversal after finding kth element
  - Using 0-indexed when accessing list
  - Not handling null nodes

- **Why Inorder Traversal:**
  ```
  BST inorder property:
  Left → Root → Right gives sorted order

  Tree:     5
           / \
          3   7
         / \
        2   4

  Inorder: [2, 3, 4, 5, 7] (sorted!)
  ```

- **Step-by-step Example:**
  ```
  Tree:     5        k = 3
           / \
          3   7
         / \
        2   4

  Step 1: Go left to 2
  Step 2: Process 2 (count=1)
  Step 3: Go to 3
  Step 4: Process 3 (count=2)
  Step 5: Go to 4
  Step 6: Process 4 (count=3) → k=3, return 4 ✓
  ```

- **Optimizations:**
  ```
  1. Early termination: Stop when k is found
  2. Augmented BST: Store subtree sizes
  3. Morris Traversal: O(1) space inorder (more complex)
  ```

- **Follow-up Solution Explanation:**
  ```
  With size information:
  - If k <= leftSize: answer in left subtree
  - If k == leftSize + 1: current node is answer
  - Otherwise: answer in right subtree

  Example:
      5 (size=5)
     / \
    3   7 (size=2)
   / \
  2   4

  Find 4th smallest:
  At root: leftSize=3, k=4 > 3, go right with k=4-3-1=0
  ```

- **Similar Problems:**
  - Kth Largest Element in BST
  - Binary Search Tree Iterator
  - Inorder Successor in BST
  - Validate BST

- **Kth Largest Solution:**
  ```java
  // Reverse inorder: Right → Root → Left
  // OR: kthLargest = kthSmallest(root, n - k + 1)
  ```

- **Interview Tips:**
  - Mention inorder traversal property immediately
  - Discuss optimization of early stopping
  - For follow-up, explain augmented BST approach
  - Compare time complexities of different approaches
  - Draw small example to verify logic

- **When to Use Which Approach:**
  - **Single query:** Iterative inorder (clean, efficient)
  - **Multiple queries on static tree:** Store inorder array
  - **Frequent queries on dynamic tree:** Augmented BST
