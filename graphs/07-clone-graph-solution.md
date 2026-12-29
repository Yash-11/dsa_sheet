# Clone Graph

## Problem Description

Given a reference to a node in a connected undirected graph, return a **deep copy** (clone) of the graph. Each node contains a value (`int`) and a list of its neighbors (`List<Node>`).

**Constraints:**
- The number of nodes in the graph is in the range [0, 100]
- 1 <= Node.val <= 100
- Node.val is unique for each node
- There are no repeated edges and no self-loops
- The graph is connected, and can be traversed starting from the given node

---

## Examples

### Example 1:
```
Input: adjList = [[2,4],[1,3],[2,4],[1,3]]
Output: [[2,4],[1,3],[2,4],[1,3]]
Explanation: Node 1's neighbors are 2, 4; node 2's neighbors are 1, 3; etc. A structurally identical but entirely new set of node objects is returned.
```

### Example 2:
```
Input: adjList = [[]]
Output: [[]]
Explanation: The graph has one node with no neighbors; the clone should mirror this.
```

### Example 3:
```
Input: adjList = []
Output: []
Explanation: An empty graph clones to an empty graph.
```

---

## Approach/Intuition

- Use **DFS (or BFS)** to traverse the original graph while building the clone simultaneously.
- The core challenge: nodes can have cycles back to already-visited nodes (since the graph is undirected, e.g., `1 -> 2` also means `2 -> 1`), so we must avoid infinite recursion and avoid creating duplicate clones of the same original node.
- Use a hash map from **original node → cloned node** to remember clones already created, so revisiting an original node just returns its existing clone instead of creating a new one.

**Key Insight:** The hash map serves two purposes at once: it prevents infinite recursion on cycles (acting as a "visited" set), and it lets multiple neighbors correctly reference the *same* clone object for a shared original node, preserving the graph's structure exactly.

---

## Algorithm Steps

1. If the input node is `null`, return `null`.
2. Create a hash map `visited` from `Node` (original) to `Node` (clone).
3. Define `dfs(node)`:
   - If `node` is already in `visited`, return `visited.get(node)` (already cloned).
   - Create a new clone node with the same value, and store it in `visited` **before** recursing into neighbors (this breaks cycles).
   - For each neighbor of `node`, recursively clone it and add the result to the clone's neighbor list.
   - Return the clone.
4. Call `dfs(originalNode)` and return the result.

---

## Java Solution

```java
class Solution {
    public Node cloneGraph(Node node) {
        if (node == null) {
            return null;
        }

        Map<Node, Node> visited = new HashMap<>();
        return dfs(node, visited);
    }

    private Node dfs(Node node, Map<Node, Node> visited) {
        if (visited.containsKey(node)) {
            return visited.get(node);
        }

        // Create the clone and register it BEFORE recursing, to handle cycles
        Node clone = new Node(node.val);
        visited.put(node, clone);

        for (Node neighbor : node.neighbors) {
            clone.neighbors.add(dfs(neighbor, visited));
        }

        return clone;
    }
}

// Definition for a Node.
class Node {
    public int val;
    public List<Node> neighbors;

    public Node() {
        val = 0;
        neighbors = new ArrayList<>();
    }

    public Node(int val) {
        this.val = val;
        neighbors = new ArrayList<>();
    }

    public Node(int val, ArrayList<Node> neighbors) {
        this.val = val;
        this.neighbors = neighbors;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(V + E)
- Every node (V) is visited once, and every edge (E) is traversed once while copying neighbor lists.

**Space Complexity:** O(V)
- The `visited` hash map stores one entry per original node, plus recursion stack depth up to O(V) in the worst case.

---

## Additional Notes

- **Edge Cases:**
  - Empty graph (`node == null`, return `null`).
  - Single node with no neighbors.
  - Graph with a cycle back to the starting node.
- **Common Mistakes:**
  - Registering the clone in the `visited` map **after** recursing into neighbors instead of before — causes infinite recursion on cycles.
  - Returning references to the original nodes instead of creating actual copies (not a "deep" clone).
  - Not handling the `null` input case.
- **Alternative Approaches:**
  - **BFS with a queue:** Use the same `visited` map technique, but process nodes level by level using a queue instead of recursion — avoids potential stack overflow on very large graphs.
