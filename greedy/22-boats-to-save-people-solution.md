# Boats to Save People

## Problem Description

You are given an array `people` where `people[i]` is the weight of the `i`th person, and an infinite number of boats where each boat can carry a maximum weight of `limit`. Each boat carries at most **two people** at the same time, provided the sum of the weight of those people is at most `limit`.

Return the minimum number of boats to carry every given person.

**Constraints:**
- 1 <= people.length <= 5 * 10^4
- 1 <= people[i] <= limit <= 3 * 10^4

---

## Examples

### Example 1:
```
Input: people = [1,2], limit = 3
Output: 1
Explanation: 1 boat (1, 2)
```

### Example 2:
```
Input: people = [3,2,2,1], limit = 3
Output: 3
Explanation: 3 boats (1, 2), (2) and (3)
```

### Example 3:
```
Input: people = [3,5,3,4], limit = 5
Output: 4
Explanation: 4 boats (3), (3), (4), (5)
Every person is close to the limit, so no two people can ever be paired together.
```

---

## Approach/Intuition

**Greedy + Two Pointers** is the optimal strategy here.

**Key Insight:** To minimize the number of boats, we should always try to pair the **heaviest** remaining person with the **lightest** remaining person. If the heaviest person can share a boat with the lightest person, pair them. If the heaviest person is too heavy to share with even the lightest person, they must go alone.

**Why greedy works (exchange argument):**
- Sort the array. Consider the heaviest person `H`. Some boat must carry `H`, and that boat can hold at most one other person.
- The best possible partner for `H` is the lightest available person `L`, because if `L` cannot fit with `H` (`weight[L] + weight[H] > limit`), then **no one** can fit with `H` (everyone else is at least as heavy as `L`). So `H` must ride alone in that case, and taking `H` out alone is never worse than any other choice.
- If `L` *can* fit with `H`, pairing them is always at least as good as any other pairing: it uses up the heaviest and lightest remaining person in a single boat, and there is no configuration that could rescue "two" people using fewer boats than this optimal pairing (exchange argument: if some optimal solution pairs `H` with a different, heavier person `L'` instead of `L`, we can swap `L` into that boat and move `L'` elsewhere without increasing the boat count, since `L <= L'`).
- Repeating this argument inductively (remove the two matched people and solve the smaller subproblem) proves the greedy two-pointer approach is optimal.

**Strategy:**
1. Sort `people` in ascending order.
2. Use two pointers: `light` at the start, `heavy` at the end.
3. Repeatedly try to pair `people[light]` with `people[heavy]`:
   - If their sum fits within `limit`, pair them (advance both pointers).
   - Otherwise, the heaviest person rides alone (advance only `heavy`).
4. Count one boat per iteration until pointers cross.

---

## Algorithm Steps

1. Sort the `people` array in ascending order.
2. Initialize `light = 0`, `heavy = people.length - 1`, and `boats = 0`.
3. While `light <= heavy`:
   - If `people[light] + people[heavy] <= limit`, this pair shares a boat: increment `light`.
   - Always decrement `heavy` (the heaviest remaining person always leaves in this boat, either alone or paired).
   - Increment `boats` by 1.
4. Return `boats`.

---

## Java Solution

```java
class Solution {
    public int numRescueBoats(int[] people, int limit) {
        // Sort so we can greedily pair lightest with heaviest
        Arrays.sort(people);

        int light = 0;                     // pointer to the lightest unassigned person
        int heavy = people.length - 1;      // pointer to the heaviest unassigned person
        int boats = 0;

        while (light <= heavy) {
            // If the lightest person can share a boat with the heaviest, pair them
            if (people[light] + people[heavy] <= limit) {
                light++;
            }
            // The heaviest remaining person always departs in this boat
            // (either alone, or paired with 'light' if the condition above held)
            heavy--;

            boats++;
        }

        return boats;
    }
}
```

**Brute-force / simulation approach (for comparison)**
```java
class Solution {
    public int numRescueBoats(int[] people, int limit) {
        Arrays.sort(people);
        Deque<Integer> deque = new ArrayDeque<>();
        for (int p : people) deque.addLast(p);

        int boats = 0;
        while (!deque.isEmpty()) {
            int heavy = deque.pollLast();      // take heaviest
            if (!deque.isEmpty() && deque.peekFirst() + heavy <= limit) {
                deque.pollFirst();             // pair with lightest if possible
            }
            boats++;
        }
        return boats;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n log n)
- Sorting the array dominates the runtime: O(n log n).
- The two-pointer scan afterward is O(n).

**Space Complexity:** O(log n) to O(n)
- Depends on the sorting algorithm's internal stack/auxiliary space (Java's `Arrays.sort` on primitives uses a dual-pivot quicksort, O(log n) auxiliary space on average).
- No extra data structures are needed beyond the sorted array itself.

---

## Additional Notes

- **Edge Cases:**
  - Single person: `people = [5], limit = 5` -> 1 boat.
  - Every person exactly at the limit: no pairing possible, each needs their own boat.
  - All people can pair up perfectly: `n / 2` boats (or `n/2 + 1` if odd count remains).

- **Common Mistakes:**
  - Forgetting that a boat holds **at most 2** people — trying to pack 3 or more is invalid.
  - Decrementing `heavy` conditionally instead of unconditionally — the heaviest remaining person always leaves on the current boat.
  - Not sorting first — the two-pointer greedy only works on sorted input.

- **Visualization:**
  ```
  people = [3, 5, 3, 4], limit = 5
  sorted  = [3, 3, 4, 5]
             ^        ^
           light     heavy

  Step 1: 3 + 5 = 8 > 5 -> heavy alone, boats=1, heavy moves to index 2
  Step 2: 3 + 4 = 7 > 5 -> heavy alone, boats=2, heavy moves to index 1
  Step 3: 3 + 3 = 6 > 5 -> heavy alone, boats=3, heavy moves to index 0
  Step 4: light == heavy (index 0) -> 3 alone, boats=4

  Result: 4 boats
  ```

- **Alternative Approaches:**
  - A deque-based simulation (shown above) achieves the same result but with more overhead than raw index pointers.
  - Counting sort / bucket approach possible since `limit <= 3 * 10^4`, giving O(n + limit) time instead of O(n log n), useful if `n` is very large relative to `limit`.

- **Similar Problems:**
  - Two Sum II - Input Array Is Sorted
  - Container With Most Water
  - Minimum Number of Refueling Stops (different greedy pattern, uses a heap)

- **Follow-up:**
  - What if a boat could carry more than 2 people (up to `k`)? (Becomes a more complex bin-packing variant, no longer solvable by simple two-pointer greedy.)
