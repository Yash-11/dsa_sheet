# Binary Search Trees (BST) - Solution Files Progress

## Overview
This folder contains solution files for important BST problems for interview preparation.

## Solutions Created (5 out of 20)

### Easy (3/6)
- [x] 01 - Search in a BST ✓
- [ ] 02 - Minimum / Maximum Element in BST
- [x] 03 - Validate Binary Search Tree ✓
- [x] 04 - Lowest Common Ancestor of a BST ✓
- [ ] 05 - Convert Sorted Array to BST
- [ ] 06 - Two Sum IV (BST input)

### Medium (2/14)
- [x] 07 - Kth Smallest Element in a BST ✓
- [ ] 08 - Kth Largest Element in a BST
- [ ] 09 - Inorder Successor in BST
- [ ] 10 - Inorder Predecessor in BST
- [ ] 11 - Floor and Ceil in a BST
- [x] 12 - Delete Node in a BST ✓
- [ ] 13 - Insert into a BST
- [ ] 14-20 - Other medium problems

## Key Concepts Covered

### ✅ BST Fundamentals
- BST property and validation
- Search operations
- Traversal techniques

### ✅ BST Modifications
- Deletion (3 cases)
- Maintaining BST property

### ✅ Advanced Operations
- Kth smallest/largest
- Lowest common ancestor
- Range validation

### ⏳ Not Yet Covered
- Construction from traversals
- BST Iterator
- Balancing operations
- Conversion problems

## BST Properties Reference

### Core Property
```
For every node:
- All left subtree values < node.val
- All right subtree values > node.val
- Both subtrees are also BSTs
```

### Important Characteristics
- **Inorder Traversal:** Gives sorted sequence
- **Search:** O(h) where h is height
- **Height:**
  - Balanced: O(log n)
  - Skewed: O(n)

## Common BST Operations

### Search
```java
TreeNode search(TreeNode root, int val) {
    if (root == null || root.val == val) return root;
    return val < root.val ?
           search(root.left, val) :
           search(root.right, val);
}
```

### Insert
```java
TreeNode insert(TreeNode root, int val) {
    if (root == null) return new TreeNode(val);
    if (val < root.val) root.left = insert(root.left, val);
    else root.right = insert(root.right, val);
    return root;
}
```

### Find Min/Max
```java
TreeNode findMin(TreeNode root) {
    while (root.left != null) root = root.left;
    return root;
}

TreeNode findMax(TreeNode root) {
    while (root.right != null) root = root.right;
    return root;
}
```

### Inorder Traversal
```java
void inorder(TreeNode root, List<Integer> result) {
    if (root == null) return;
    inorder(root.left, result);
    result.add(root.val);
    inorder(root.right, result);
}
```

## Priority Problems (Must Know)

### Core Operations ✅
- Search in BST ✓
- Validate BST ✓
- Insert into BST
- Delete from BST ✓

### Common Queries ✅
- Kth Smallest ✓
- Kth Largest
- LCA in BST ✓
- Inorder Successor

### Construction
- Convert Sorted Array to BST
- Construct from Preorder
- BST Iterator

## Solution File Format

Each solution includes:
1. **Problem Description** - BST-specific constraints
2. **Examples** - Tree visualizations
3. **Approach/Intuition** - How BST property helps
4. **Algorithm Steps** - Iterative and recursive
5. **Java Solutions** - Multiple approaches
6. **Complexity Analysis** - O(h) vs O(n) discussions
7. **Additional Notes** - BST vs Binary Tree comparisons

## BST vs Binary Tree

| Operation | Binary Tree | BST |
|-----------|-------------|-----|
| Search | O(n) | O(h) |
| Insert | O(n) | O(h) |
| Delete | O(n) | O(h) |
| Find Min/Max | O(n) | O(h) |
| Kth Smallest | O(n) | O(h + k) |
| Validate | O(n) | O(n) |

## Common Patterns

### 1. BST Search Pattern
```java
// Leverage ordering to eliminate half of tree
if (target < root.val) search left
else if (target > root.val) search right
else found
```

### 2. Inorder Traversal Pattern
```java
// For problems needing sorted order
// Or comparing with previous node
```

### 3. Range Validation Pattern
```java
// Track valid range [min, max] for each node
// Essential for validation and construction
```

### 4. Successor/Predecessor Pattern
```java
// Successor: leftmost in right subtree
// Predecessor: rightmost in left subtree
```

## Three Cases of Deletion

### Case 1: Leaf Node
```
Simply remove (return null)
```

### Case 2: One Child
```
Replace node with its child
```

### Case 3: Two Children
```
Replace with inorder successor/predecessor
Then delete successor/predecessor
```

## Study Tips

1. **Understand BST Property:**
   - Every operation leverages ordering
   - Can eliminate subtrees without exploring

2. **Master Inorder Traversal:**
   - Sorted sequence property
   - Used in many BST problems

3. **Practice All 3 Deletion Cases:**
   - Most complex BST operation
   - Tests understanding of BST structure

4. **Compare with Binary Tree:**
   - Know when BST property helps
   - Understand complexity improvements

## Common Mistakes

1. **Validation:**
   - Only checking immediate children (WRONG)
   - Must check entire subtree constraints

2. **Deletion:**
   - Not handling all 3 cases
   - Not maintaining BST property

3. **Search:**
   - Searching entire tree instead of using BST property
   - Not leveraging O(h) time

## Interview Tips

1. **Always Mention BST Property:**
   - "Since this is a BST, we can..."
   - Explain how it helps

2. **Discuss Time Complexity:**
   - Best case: O(log n) for balanced
   - Worst case: O(n) for skewed
   - Average case: O(log n)

3. **Consider Both Approaches:**
   - Iterative: O(1) space
   - Recursive: Cleaner code

4. **Draw Examples:**
   - Visualize tree structure
   - Show BST property

## Generate More Solutions

Use prompt from `../prompts-and-templates.md`:

```
Create a solution file for: [BST_QUESTION_NAME]
Include: problem description, tree examples,
approach using BST property, Java solution,
complexity analysis for balanced/skewed trees
```

## Related Topics
- Binary Trees (prerequisite)
- Tree Traversals (inorder, preorder, postorder)
- Balanced Trees (AVL, Red-Black)
- Binary Search (similar logic)

## Next Steps
- Complete basic operations (insert, min/max)
- Practice successor/predecessor
- Learn construction problems
- Study BST Iterator pattern
