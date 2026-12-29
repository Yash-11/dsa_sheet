# Word Ladder

## Problem Description

Given two words `beginWord` and `endWord`, and a dictionary `wordList`, return the number of words in the **shortest transformation sequence** from `beginWord` to `endWord`, such that only one letter can be changed at a time, and each transformed word must exist in `wordList`. Return 0 if no such sequence exists. Note that `beginWord` does not need to be in `wordList`.

**Constraints:**
- 1 <= beginWord.length <= 10
- endWord.length == beginWord.length
- 1 <= wordList.length <= 5000
- wordList[i].length == beginWord.length
- `beginWord`, `endWord`, and `wordList[i]` consist of lowercase English letters
- `beginWord != endWord`
- All words in `wordList` are unique

---

## Examples

### Example 1:
```
Input: beginWord = "hit", endWord = "cog", wordList = ["hot","dot","dog","lot","log","cog"]
Output: 5
Explanation: One shortest transformation is "hit" -> "hot" -> "dot" -> "dog" -> "cog", which has 5 words.
```

### Example 2:
```
Input: beginWord = "hit", endWord = "cog", wordList = ["hot","dot","dog","lot","log"]
Output: 0
Explanation: endWord "cog" is not in wordList, so no valid transformation sequence exists.
```

---

## Approach/Intuition

- Model each word as a **node** in a graph, with an edge between two words if they differ by exactly one letter. The shortest transformation sequence is then the shortest path from `beginWord` to `endWord` in this unweighted graph — a job for **BFS**.
- Rather than explicitly building the graph (expensive — comparing every pair of words is O(n² * L)), generate neighbors **on the fly**: for each word, try changing each letter position to every other letter of the alphabet, and check if the result is in the word set.
- Track the path length (number of transformations + 1) using BFS levels; the first time `endWord` is reached, that level is the answer.

**Key Insight:** Generating candidate neighbors by trying all 26 letters at each of the word's positions (`L * 26` candidates per word) is far cheaper than comparing against every other word in the dictionary, especially when the dictionary is large — this turns an implicit graph traversal into an efficient BFS.

---

## Algorithm Steps

1. Put all words from `wordList` into a `HashSet` for O(1) lookup. If `endWord` is not in this set, return 0.
2. Initialize a BFS queue with `beginWord`, and a level counter `level = 1`.
3. While the queue is non-empty:
   - Process one full level (all words at the current transformation distance):
     - For each word dequeued, if it equals `endWord`, return `level`.
     - Otherwise, for each position in the word, try substituting each of the 26 letters:
       - If the resulting candidate word is in the word set, remove it from the set (mark visited) and enqueue it.
   - Increment `level`.
4. If the queue empties without reaching `endWord`, return 0.

---

## Java Solution

```java
class Solution {
    public int ladderLength(String beginWord, String endWord, List<String> wordList) {
        Set<String> wordSet = new HashSet<>(wordList);

        if (!wordSet.contains(endWord)) {
            return 0;
        }

        Queue<String> queue = new LinkedList<>();
        queue.offer(beginWord);
        wordSet.remove(beginWord); // Avoid revisiting beginWord

        int level = 1;

        while (!queue.isEmpty()) {
            int size = queue.size();

            for (int i = 0; i < size; i++) {
                String word = queue.poll();

                if (word.equals(endWord)) {
                    return level;
                }

                char[] chars = word.toCharArray();

                // Try changing each position to every other letter
                for (int pos = 0; pos < chars.length; pos++) {
                    char original = chars[pos];

                    for (char c = 'a'; c <= 'z'; c++) {
                        if (c == original) continue;

                        chars[pos] = c;
                        String candidate = new String(chars);

                        if (wordSet.contains(candidate)) {
                            wordSet.remove(candidate); // Mark visited
                            queue.offer(candidate);
                        }
                    }

                    chars[pos] = original; // Restore before trying next position
                }
            }

            level++;
        }

        return 0;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(N * L * 26)
- N is the number of words in `wordList`, L is the word length. For each word processed in BFS, we try `L * 26` candidate transformations, each requiring O(L) to build/hash the candidate string.

**Space Complexity:** O(N * L)
- The word set and BFS queue store up to N words of length L.

---

## Additional Notes

- **Edge Cases:**
  - `endWord` not present in `wordList` (return 0 immediately).
  - `beginWord` equal to `endWord` (guaranteed not to happen per constraints, but would trivially be length 1 if allowed).
  - No valid transformation path exists (BFS exhausts without reaching `endWord`, return 0).
- **Common Mistakes:**
  - Not removing words from the set once visited, which can cause revisiting and incorrect (non-shortest) results or infinite loops.
  - Forgetting to check if `beginWord` itself should be removed from the set (it doesn't need to be in `wordList`, but if it happens to be, it shouldn't be revisited).
  - Off-by-one in level counting — the answer counts the number of *words* in the sequence, so `level` should start at 1 (representing `beginWord` itself).
- **Alternative Approaches:**
  - **Bidirectional BFS:** Simultaneously search forward from `beginWord` and backward from `endWord`, meeting in the middle — significantly reduces the search space for large dictionaries and long paths.
