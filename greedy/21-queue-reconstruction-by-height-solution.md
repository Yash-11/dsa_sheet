# Queue Reconstruction by Height

## Problem Description

You are given an array of people, `people`, which are the attributes of some people in a queue (not necessarily in order). Each `people[i] = [h_i, k_i]` represents the `i`-th person of height `h_i` and **exactly** `k_i` other people in front who have a height greater than or equal to `h_i`.

Reconstruct and return the queue that is represented by the input array `people`. The returned queue should be formatted as an array `queue`, where `queue[j] = [h_j, k_j]` is the attributes of the `j`-th person in the queue (`queue[0]` is the person at the front of the queue).

**Constraints:**
- 1 <= people.length <= 2000
- 0 <= h_i <= 10^6
- 0 <= k_i < people.length
- It is guaranteed that the queue can be reconstructed

---

## Examples

### Example 1:
```
Input: people = [[7,0],[4,4],[7,1],[5,0],[6,1],[5,2]]
Output: [[5,0],[7,0],[5,2],[6,1],[4,4],[7,1]]
Explanation: This is the correct arrangement, where each person's k value
(number of people in front with height >= theirs) is satisfied.
```

### Example 2:
```
Input: people = [[6,0],[5,0],[4,0],[3,2],[2,2],[1,4]]
Output: [[4,0],[5,0],[2,2],[3,2],[1,4],[6,0]]
Explanation: A valid reconstruction where each person's k constraint holds
given only the people in front of them.
```

### Example 3:
```
Input: people = [[9,0]]
Output: [[9,0]]
Explanation: Single person, trivially placed with 0 people taller or equal in front.
```

---

## Approach/Intuition

**Key Insight:** The `k_i` value ("number of people in front who are `>= h_i`") only depends on people who are **taller or equal**, and is completely unaffected by anyone shorter. This suggests a two-step greedy strategy: first fix the relative order among taller people, then insert shorter people without disturbing that order.

**Greedy Strategy:**
1. **Sort** people by height in **descending** order. For people with the same height, sort by `k` in **ascending** order.
2. **Insert** each person into the result list at index `k_i` (using the `k` value as a direct insertion position).

**Why this works (exchange argument / insertion order proof):**
- When we process people from tallest to shortest, at the moment we insert a given person, every person already placed in the result is at least as tall as them (by our sort order). So inserting this person at index `k` guarantees that **exactly** `k` people taller-or-equal are in front of them — because all currently-placed people count toward their `k`, and no one placed later (shorter people, inserted afterward) can possibly count, since they're shorter.
- Inserting a new (shorter) person later at some position doesn't disturb the previously satisfied `k` values of taller people already placed, because inserting a shorter person in front of a taller person doesn't add to the taller person's ">= height count" (since the inserted person is shorter, not >=).
- Same-height ties are resolved by sorting ascending on `k`, ensuring that among equal-height people, the one meant to have fewer people in front of them (smaller `k`) is placed correctly relative to their same-height peers.

This greedy insertion strategy is a classic "process from most-constrained/most-important first, insert directly at target position" pattern, similar in spirit to other greedy interval/ordering problems.

---

## Algorithm Steps

1. Sort `people` by height descending; for ties in height, sort by `k` ascending.
   - Comparator: if `a[0] != b[0]`, compare `b[0] - a[0]` (descending height); otherwise compare `a[1] - b[1]` (ascending k).
2. Initialize an empty result list.
3. For each person `[h, k]` in the sorted order:
   - Insert `[h, k]` into the result list at index `k` (shifting subsequent elements right).
4. Convert the result list to a 2D array and return it.

---

## Java Solution

```java
class Solution {
    public int[][] reconstructQueue(int[][] people) {
        // Step 1: Sort by height descending; for ties, sort by k ascending
        Arrays.sort(people, (a, b) -> {
            if (a[0] != b[0]) {
                return b[0] - a[0];  // taller people first
            }
            return a[1] - b[1];      // among same height, smaller k first
        });

        // Step 2: Greedily insert each person at index k
        List<int[]> result = new LinkedList<>();
        for (int[] person : people) {
            result.add(person[1], person);  // insert at position k
        }

        return result.toArray(new int[result.size()][]);
    }
}
```

**Alternative: array-based shifting insert (avoids LinkedList overhead for smaller inputs)**
```java
class Solution {
    public int[][] reconstructQueue(int[][] people) {
        Arrays.sort(people, (a, b) -> a[0] != b[0] ? b[0] - a[0] : a[1] - b[1]);

        int n = people.length;
        int[][] result = new int[n][];

        for (int[] person : people) {
            int k = person[1];
            // Shift everything from position k onward one slot right
            for (int i = n - 1; i > k; i--) {
                if (result[i - 1] != null) {
                    result[i] = result[i - 1];
                }
            }
            result[k] = person;
        }

        return result;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n^2)
- Sorting takes O(n log n).
- Each insertion into a `LinkedList` at index `k` requires traversing up to `k` elements to reach the insertion point: O(n) per insertion in the worst case.
- With `n` insertions, the total insertion cost is O(n^2), which dominates the O(n log n) sort.
- (A `LinkedList`'s `add(index, element)` still has to walk to the index — it's only the actual insertion/shifting that's O(1); traversal itself is O(n) per call in the worst case, so the theoretical complexity remains O(n^2) overall, same as the array-shifting alternative.)

**Space Complexity:** O(n)
- The result list/array holds all `n` people.
- Sorting `people` in place uses O(log n) to O(n) auxiliary space depending on the sort algorithm used by the JVM for object arrays (TimSort).

---

## Additional Notes

- **Edge Cases:**
  - Single person: `[[9,0]]` → unchanged, trivially satisfies `k=0`.
  - All people the same height, e.g., `[[5,0],[5,1],[5,2]]` → sorting by `k` ascending places them directly in order `[[5,0],[5,1],[5,2]]`.
  - `k = 0` for the tallest person(s) — they get inserted at the very front among already-placed people.
  - Large `k` values relative to remaining insertions — guaranteed feasible per problem constraints, so no need to handle invalid input.

- **Common Mistakes:**
  - Sorting by height ascending instead of descending — breaks the core invariant that every already-placed person is at least as tall as the person being inserted.
  - For same-height ties, forgetting to sort by `k` ascending (or sorting descending instead) — leads to incorrect relative ordering among people of equal height.
  - Using an `ArrayList` for insertion — while it works correctly, insertion at arbitrary index requires shifting elements, which is O(n) per insert just like the array-based approach (no complexity benefit over `LinkedList`, but can be marginally faster in practice due to memory locality).
  - Trying to solve by inserting shortest-first — this does not work because the `k` value's meaning ("people in front who are >= height") depends on people not yet placed if shorter people are handled first.

- **Alternative Approaches:**
  - **Binary Indexed Tree (Fenwick Tree) for O(n log n):** sort people ascending by height, then for same-height ties process together; use a BIT to binary-search for the `(k+1)`-th available empty slot, achieving O(n log n) overall — useful when `n` is large enough that O(n^2) becomes too slow (e.g., n > 10^5, though this problem's constraints cap n at 2000, making O(n^2) sufficient).
  - **Segment Tree with counting:** similar idea to the BIT approach — track counts of filled/unfilled slots and binary search for the correct empty position.

- **Similar Problems:**
  - Count of Smaller Numbers After Self
  - Reverse Pairs
  - Meeting Rooms II
  - Non-overlapping Intervals

- **Follow-up:**
  - How would you optimize this to O(n log n) for very large inputs? Use a Fenwick Tree (Binary Indexed Tree) to efficiently find the `(k+1)`-th empty slot when inserting each person, avoiding the O(n) shift/traversal per insertion.
  - What if heights could be negative or non-integer? The algorithm's correctness doesn't depend on the specific numeric domain, only on the strict/consistent ordering — so it would work unchanged with any comparable height type.
