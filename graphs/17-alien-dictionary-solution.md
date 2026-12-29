# Alien Dictionary (Order of Characters)

## Problem Description

There is a new alien language that uses the English alphabet, but the order among the letters is unknown. You are given a list of `words` sorted lexicographically according to this alien language's rules. Derive the order of letters in this language. If the order is invalid (e.g., contradictory constraints, or a longer word appears as a prefix before its own shorter prefix), return an empty string. If there are multiple valid orders, return any of them.

**Constraints:**
- 1 <= words.length <= 100
- 1 <= words[i].length <= 100
- `words[i]` consists of only lowercase English letters

---

## Examples

### Example 1:
```
Input: words = ["wrt","wrf","er","ett","rftt"]
Output: "wertf"
Explanation: Comparing adjacent words gives constraints: t<f (wrt vs wrf), w<e (wrt vs er), r<t (er vs ett), e<r (ett vs rftt).
```

### Example 2:
```
Input: words = ["z","x"]
Output: "zx"
Explanation: Comparing "z" and "x" gives z < x directly.
```

### Example 3:
```
Input: words = ["z","x","z"]
Output: ""
Explanation: z < x from the first pair, but x < z is implied by the second pair — contradictory, so invalid.
```

---

## Approach/Intuition

- Compare each pair of **adjacent** words to extract character ordering constraints: find the first position where they differ; that gives an edge `words[i][k] -> words[i+1][k]` (the first character comes before the second in the alien alphabet).
- This forms a directed graph over the 26 letters. A valid alien alphabet order is any **topological sort** of this graph.
- Special invalid case: if `words[i]` is longer than `words[i+1]` but `words[i+1]` is a prefix of `words[i]` (e.g., `"abc"` before `"ab"`), this is impossible in a correctly sorted dictionary — return `""` immediately.

**Key Insight:** Only adjacent word pairs need to be compared — comparing every pair would be redundant, since ordering constraints are transitive and adjacent comparisons already capture every necessary direct relationship implied by the overall sorted list. The problem reduces exactly to "topological sort with cycle detection."

---

## Algorithm Steps

1. Initialize an adjacency list/set and in-degree map for all unique characters appearing in `words`.
2. For each pair of adjacent words `(w1, w2)`:
   - Find the first index `k` where `w1[k] != w2[k]`.
   - If found, add edge `w1[k] -> w2[k]` (if not already present, to avoid duplicate in-degree increments) and break out of the character comparison for this pair.
   - If no differing character is found and `w1.length() > w2.length()`, return `""` (invalid: a word can't be a "prefix extension" appearing before its own prefix).
3. Run Kahn's Algorithm (BFS topological sort) over the character graph.
4. If the resulting order includes all unique characters, return it as a string; otherwise (cycle detected), return `""`.

---

## Java Solution

```java
class Solution {
    public String alienOrder(String[] words) {
        Map<Character, Set<Character>> adj = new HashMap<>();
        Map<Character, Integer> inDegree = new HashMap<>();

        // Initialize all unique characters
        for (String word : words) {
            for (char c : word.toCharArray()) {
                adj.putIfAbsent(c, new HashSet<>());
                inDegree.putIfAbsent(c, 0);
            }
        }

        // Build edges by comparing adjacent words
        for (int i = 0; i < words.length - 1; i++) {
            String w1 = words[i], w2 = words[i + 1];
            int minLen = Math.min(w1.length(), w2.length());
            boolean foundDifference = false;

            for (int k = 0; k < minLen; k++) {
                char c1 = w1.charAt(k), c2 = w2.charAt(k);

                if (c1 != c2) {
                    if (!adj.get(c1).contains(c2)) {
                        adj.get(c1).add(c2);
                        inDegree.put(c2, inDegree.get(c2) + 1);
                    }
                    foundDifference = true;
                    break;
                }
            }

            // Invalid case: longer word is a "prefix extension" appearing before its prefix
            if (!foundDifference && w1.length() > w2.length()) {
                return "";
            }
        }

        // Kahn's algorithm (BFS topological sort)
        Queue<Character> queue = new LinkedList<>();
        for (char c : inDegree.keySet()) {
            if (inDegree.get(c) == 0) {
                queue.offer(c);
            }
        }

        StringBuilder result = new StringBuilder();

        while (!queue.isEmpty()) {
            char c = queue.poll();
            result.append(c);

            for (char neighbor : adj.get(c)) {
                inDegree.put(neighbor, inDegree.get(neighbor) - 1);
                if (inDegree.get(neighbor) == 0) {
                    queue.offer(neighbor);
                }
            }
        }

        // If not all characters were processed, a cycle exists => invalid order
        return result.length() == inDegree.size() ? result.toString() : "";
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(C)
- Where `C` is the total number of characters across all words (bounded by comparing adjacent word pairs character-by-character until the first difference). The topological sort itself is O(V + E), where V <= 26 and E <= 26² — effectively constant given the fixed alphabet size, so the dominant cost is building the constraints from the words.

**Space Complexity:** O(1) to O(26²)
- The graph has at most 26 nodes and 26² possible edges, both bounded constants; the words themselves take O(C) space if counted.

---

## Additional Notes

- **Edge Cases:**
  - Single word input (no constraints can be derived; any order of its unique characters, or even the empty constraint set, is valid — return any permutation, commonly just the characters seen).
  - Invalid prefix case, e.g. `["abc", "ab"]` (return `""`).
  - Contradictory constraints forming a cycle, e.g. `["z","x","z"]` (return `""`).
  - Words with entirely disjoint character sets (still valid — just no constraints between those characters, order among them is arbitrary).
- **Common Mistakes:**
  - Comparing all pairs of words instead of only adjacent ones (unnecessary and can introduce incorrect assumptions).
  - Forgetting the "longer word before its own prefix" invalid case, which isn't a cycle but is still invalid.
  - Adding duplicate edges without checking, which would incorrectly inflate in-degree counts and break Kahn's algorithm.
  - Forgetting to initialize in-degree entries for characters with no incoming edges (they should still start at 0 and be included in the initial queue).
- **Alternative Approaches:**
  - **DFS-based topological sort with cycle detection:** Using `visited`/`inStack` tracking, equally valid, and can be more natural if you also want to detect exactly where a cycle occurs.
