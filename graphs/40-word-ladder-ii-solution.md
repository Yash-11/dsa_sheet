# Word Ladder II

## Problem Description

Given two words `beginWord` and `endWord`, and a dictionary `wordList`, return **all shortest transformation sequences** from `beginWord` to `endWord`, such that only one letter can be changed at a time, and each transformed word must exist in `wordList`. Return an empty list if no such sequence exists.

**Constraints:**
- 1 <= beginWord.length <= 5
- endWord.length == beginWord.length
- 1 <= wordList.length <= 1000
- All words have the same length and consist of lowercase English letters
- `beginWord != endWord`
- All words in `wordList` are unique

---

## Examples

### Example 1:
```
Input: beginWord = "hit", endWord = "cog", wordList = ["hot","dot","dog","lot","log","cog"]
Output: [["hit","hot","dot","dog","cog"],["hit","hot","lot","log","cog"]]
Explanation: Both paths have the shortest length (5 words); both are returned.
```

### Example 2:
```
Input: beginWord = "hit", endWord = "cog", wordList = ["hot","dot","dog","lot","log"]
Output: []
Explanation: endWord "cog" is not in wordList, so no sequence exists.
```

---

## Approach/Intuition

- This extends **Word Ladder I** (which only needs the shortest *length*) to require **all** shortest paths — a classic **BFS + backtracking (DFS)** combination:
  1. **BFS phase:** From `beginWord`, run BFS level by level, but instead of just marking words visited, record for each word the set of **predecessor(s)** that led to it at the shortest distance. Stop BFS as soon as `endWord` is reached (its level is now the confirmed shortest distance) — but let all words at that same level finish processing to ensure all shortest paths are found (don't stop mid-level).
  2. **Backtracking phase:** Starting from `endWord`, use the recorded predecessor map to reconstruct all paths back to `beginWord` via DFS/backtracking, then reverse each found path.

**Key Insight:** BFS naturally finds shortest distances, but standard BFS only tracks *one* predecessor per node. To find **all** shortest paths, we must track *every* predecessor that reaches a node at the shortest distance (not just the first one found), and critically, we must only add a word to the "visited this level" set *after* the entire level finishes processing — otherwise, we might incorrectly block a same-level word from being recorded as a valid predecessor for another same-level word.

---

## Algorithm Steps

1. Put `wordList` into a `HashSet` for O(1) lookup; if `endWord` isn't present, return `[]`.
2. Build a `Map<String, List<String>> predecessors` (word → list of words that lead to it at the shortest distance).
3. Run BFS from `beginWord`, level by level:
   - Track words visited in the **current** level separately from the overall visited set (to avoid same-level words blocking each other).
   - For each word in the current level, generate all one-letter-different candidates; if a candidate is in the word set and not yet visited (in a previous level), record the current word as one of its predecessors, and queue it for the next level (avoiding duplicate queueing within the same level using a temporary set).
   - After processing the whole level, remove all newly-visited words from the word set (mark them globally visited) and move to the next level.
   - Stop once `endWord` has been reached (found at the end of some level).
4. If `endWord` was never reached, return `[]`.
5. Backtrack from `endWord` to `beginWord` using the `predecessors` map, collecting all paths (built in reverse, then reversed before adding to the result).

---

## Java Solution

```java
class Solution {
    public List<List<String>> findLadders(String beginWord, String endWord, List<String> wordList) {
        List<List<String>> result = new ArrayList<>();
        Set<String> wordSet = new HashSet<>(wordList);

        if (!wordSet.contains(endWord)) {
            return result;
        }

        Map<String, List<String>> predecessors = new HashMap<>();
        Set<String> currentLevel = new HashSet<>();
        currentLevel.add(beginWord);
        wordSet.remove(beginWord);

        boolean found = false;

        while (!currentLevel.isEmpty() && !found) {
            Set<String> nextLevel = new HashSet<>();

            // Remove this level's words from wordSet only AFTER processing the whole level
            for (String word : currentLevel) {
                wordSet.remove(word);
            }

            for (String word : currentLevel) {
                char[] chars = word.toCharArray();

                for (int i = 0; i < chars.length; i++) {
                    char original = chars[i];

                    for (char c = 'a'; c <= 'z'; c++) {
                        if (c == original) continue;
                        chars[i] = c;
                        String candidate = new String(chars);

                        if (wordSet.contains(candidate)) {
                            nextLevel.add(candidate);
                            predecessors.computeIfAbsent(candidate, k -> new ArrayList<>()).add(word);

                            if (candidate.equals(endWord)) {
                                found = true;
                            }
                        }
                    }

                    chars[i] = original;
                }
            }

            currentLevel = nextLevel;
        }

        if (found) {
            List<String> path = new ArrayList<>();
            path.add(endWord);
            backtrack(endWord, beginWord, predecessors, path, result);
        }

        return result;
    }

    private void backtrack(String word, String beginWord, Map<String, List<String>> predecessors,
                            List<String> path, List<List<String>> result) {
        if (word.equals(beginWord)) {
            List<String> completePath = new ArrayList<>(path);
            Collections.reverse(completePath);
            result.add(completePath);
            return;
        }

        if (!predecessors.containsKey(word)) {
            return;
        }

        for (String pred : predecessors.get(word)) {
            path.add(pred);
            backtrack(pred, beginWord, predecessors, path, result);
            path.remove(path.size() - 1);
        }
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(N * L² * 26 + P * L)
- N = wordList size, L = word length. The BFS phase costs O(N * L * 26) for generating candidates. The backtracking phase can, in the worst case, explore many paths P, each of length up to L words — this part can be exponential in the number of shortest paths, though bounded by the actual number of valid sequences.

**Space Complexity:** O(N * L)
- The word set, predecessor map, and BFS levels all scale with the dictionary size and word length.

---

## Additional Notes

- **Edge Cases:**
  - `endWord` not in `wordList` (return `[]` immediately).
  - No valid transformation path at all (BFS never reaches `endWord`, return `[]`).
  - Multiple shortest paths of the same length (all must be returned, which is exactly what the predecessor-tracking + backtracking approach handles).
- **Common Mistakes:**
  - Removing words from `wordSet` immediately upon visiting (rather than after the whole level finishes) — this can prevent same-level words from correctly recording each other as valid predecessors, missing valid shortest paths.
  - Not stopping BFS as soon as `endWord` is found at the end of a level (continuing further levels wastes time and could incorrectly extend the predecessor map with longer, non-shortest paths).
  - Building paths forward during backtracking without reversing them at the end (since backtracking naturally goes from `endWord` back to `beginWord`).
- **Alternative Approaches:**
  - **Build the full graph layer by layer, then a separate DFS to enumerate paths:** Functionally similar to the combined approach here, just more explicitly separated into two distinct phases.
