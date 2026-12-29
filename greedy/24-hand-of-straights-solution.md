# Hand of Straights

## Problem Description

Alice has some cards and she wants to rearrange them into groups so that each group is of size `groupSize`, and consists of `groupSize` **consecutive** cards.

Given an integer array `hand` where `hand[i]` is the value written on the `i`th card and an integer `groupSize`, return `true` if she can rearrange the cards, or `false` otherwise.

**Constraints:**
- 1 <= hand.length <= 10^4
- 0 <= hand[i] <= 10^9
- 1 <= groupSize <= hand.length

---

## Examples

### Example 1:
```
Input: hand = [1,2,3,6,2,3,4,7,8], groupSize = 3
Output: true
Explanation: Alice's hand can be rearranged as [1,2,3],[2,3,4],[6,7,8]
```

### Example 2:
```
Input: hand = [1,2,3,4,5], groupSize = 4
Output: false
Explanation: Alice's hand can not be rearranged into groups of 4.
```

### Example 3:
```
Input: hand = [1,2,3,4,5,6], groupSize = 2
Output: true
Explanation: Alice's hand can be rearranged as [1,2],[3,4],[5,6]
```

---

## Approach/Intuition

**Greedy + Frequency Map (TreeMap) / Min-Heap** is the standard optimal strategy.

**Key Insight:** First, if `hand.length` is not divisible by `groupSize`, it's immediately impossible. Otherwise, think about the **smallest** remaining card value at any point — call it `m`. Since `m` is the smallest card left, it **cannot** be the second, third, ... or last element of any consecutive run, because that would require an even smaller card to exist earlier in that run, contradicting that `m` is currently the minimum. So `m` **must** be the start of some group: `[m, m+1, ..., m+groupSize-1]`.

**Why greedy works (exchange argument):**
- Since the smallest available card is forced to start a group, we can greedily always take the current minimum, form the run `[m, m+1, ..., m+groupSize-1]`, and remove one occurrence of each of those values (if any is missing or has zero count, immediately return `false`).
- This decision is not just *a* valid choice — it is the *only* valid choice for what happens to the smallest card, so no exchange argument is even needed for optimality; greedily forming the group starting at the minimum is forced by correctness, not merely efficiency.
- Repeating this process (always processing the new minimum) either successfully consumes all cards into valid consecutive groups or proves impossibility.

**Strategy:**
1. Count the frequency of each card value using a `TreeMap` (sorted by key) or a min-heap.
2. Repeatedly take the smallest available value `m`, and try to remove one copy each of `m, m+1, ..., m+groupSize-1` from the frequency map.
3. If any required value is missing (frequency 0 or absent), return `false`.
4. If all cards are successfully grouped, return `true`.

---

## Algorithm Steps

1. If `hand.length % groupSize != 0`, return `false` immediately (impossible to partition evenly).
2. Build a frequency map `count` of each card value (e.g., `TreeMap<Integer, Integer>` to get sorted keys, or a regular `HashMap` combined with a min-heap of distinct keys).
3. While there are cards left to process:
   - Get the smallest key `m` currently in the map with count > 0.
   - For `i` from `0` to `groupSize - 1`:
     - Check that `count.get(m + i)` exists and is `> 0`; if not, return `false`.
     - Decrement `count.get(m + i)` by 1; remove the key if it reaches 0.
4. If the loop completes without failure, return `true`.

---

## Java Solution

```java
class Solution {
    public boolean isNStraightHand(int[] hand, int groupSize) {
        int n = hand.length;

        // Quick check: total cards must be evenly divisible into groups
        if (n % groupSize != 0) {
            return false;
        }

        // TreeMap keeps keys sorted, so firstKey() gives the current minimum in O(log n)
        TreeMap<Integer, Integer> count = new TreeMap<>();
        for (int card : hand) {
            count.merge(card, 1, Integer::sum);
        }

        while (!count.isEmpty()) {
            int start = count.firstKey();   // smallest remaining card MUST start a new group

            for (int card = start; card < start + groupSize; card++) {
                // If the required consecutive card is missing, no valid grouping exists
                if (!count.containsKey(card)) {
                    return false;
                }

                int freq = count.get(card);
                if (freq == 1) {
                    count.remove(card);      // fully used up, remove from map
                } else {
                    count.put(card, freq - 1);
                }
            }
        }

        return true;
    }
}
```

**Alternative: HashMap + Min-Heap of distinct values**
```java
class Solution {
    public boolean isNStraightHand(int[] hand, int groupSize) {
        int n = hand.length;
        if (n % groupSize != 0) {
            return false;
        }

        Map<Integer, Integer> count = new HashMap<>();
        for (int card : hand) {
            count.merge(card, 1, Integer::sum);
        }

        // Min-heap of distinct card values for O(log n) access to current minimum
        PriorityQueue<Integer> minHeap = new PriorityQueue<>(count.keySet());

        while (!minHeap.isEmpty()) {
            int start = minHeap.peek();
            // Skip values that have already been fully consumed
            if (count.get(start) == 0) {
                minHeap.poll();
                continue;
            }

            for (int card = start; card < start + groupSize; card++) {
                int freq = count.getOrDefault(card, 0);
                if (freq == 0) {
                    return false;
                }
                count.put(card, freq - 1);
            }
        }

        return true;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n log n)
- Building the frequency map: O(n).
- The `TreeMap` approach performs O(n) total removals, each costing O(log n) due to `firstKey()`/`remove()`/`put()` operations on a balanced tree, giving O(n log n) overall.
- The heap-based approach is similar: O(n log n) due to heap operations, though it may push duplicate stale entries (handled via lazy skip).

**Space Complexity:** O(n)
- The frequency map stores up to `n` distinct card values.
- The heap (in the alternative approach) stores up to `n` distinct values as well.

---

## Additional Notes

- **Edge Cases:**
  - `groupSize == 1`: always `true` (every single card is trivially its own "run").
  - `hand.length` not divisible by `groupSize`: immediately `false`.
  - Duplicate values, e.g. `[1,1,2,2,3,3]` with `groupSize = 3`: should succeed as `[1,2,3],[1,2,3]`.
  - Cards with large gaps, e.g. `[1,2,3,100]` with `groupSize = 2`: fails since `100` and `101` (or similar) cannot form a pair.

- **Common Mistakes:**
  - Not checking the divisibility condition upfront — can lead to unnecessary work or subtly wrong answers.
  - Using a plain (unsorted) `HashMap` and scanning for the minimum manually each iteration — degrades to O(n^2) or worse.
  - Forgetting to remove keys with zero count from a `TreeMap`, which would corrupt subsequent `firstKey()` results.
  - Confusing this problem with "Divide Array in Sets of K Consecutive Numbers" — they are actually the same problem, just phrased differently (LeetCode 1296 vs 846).

- **Visualization:**
  ```
  hand = [1,2,3,6,2,3,4,7,8], groupSize = 3
  counts: {1:1, 2:2, 3:2, 4:1, 6:1, 7:1, 8:1}

  Step 1: min = 1 -> form [1,2,3] -> counts: {2:1, 3:1, 4:1, 6:1, 7:1, 8:1}
  Step 2: min = 2 -> form [2,3,4] -> counts: {6:1, 7:1, 8:1}
  Step 3: min = 6 -> form [6,7,8] -> counts: {}

  All cards grouped successfully -> true
  ```

- **Alternative Approaches:**
  - Sorting the array and using a `Deque` per starting value (LeetCode's "Deque of open groups" technique) is another valid O(n log n) approach.
  - A pure `HashMap` with manual repeated linear scans for the minimum works but is asymptotically worse (O(n^2) in the worst case).

- **Similar Problems:**
  - Divide Array in Sets of K Consecutive Numbers (identical problem, different LeetCode number)
  - Longest Consecutive Sequence
  - Course Schedule III (different domain, same "process by sorted key" greedy flavor)

- **Follow-up:**
  - What if you also needed to *output* the actual groups, not just a boolean? (Track which cards go into which group using indices instead of only counts.)
