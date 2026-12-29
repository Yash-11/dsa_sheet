# Boats to Save People

## Problem Description

You are given an array `people` where `people[i]` is the weight of the `i-th` person, and an infinite number of boats where each boat can carry a maximum weight of `limit`. Each boat carries at most two people at the same time, provided the sum of the weight of those people is at most `limit`.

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
Explanation: 3 boats (1, 2), (2) , (3)
```

### Example 3:
```
Input: people = [3,5,3,4], limit = 5
Output: 4
Explanation: 4 boats (3), (3), (4), (5)
```

---

## Approach/Intuition

This is a classic **greedy + two pointers** problem. Since each boat can carry at most 2 people, the best strategy is to try to always pair the **heaviest remaining person** with the **lightest remaining person**.

**Key Insight:** If we sort the array, the heaviest person `people[hi]` either:
- Can share a boat with the lightest remaining person `people[lo]` (if their combined weight fits within `limit`), which is the best possible outcome since pairing the heaviest with anyone lighter than the lightest available person is impossible
- Or cannot be paired with anyone (even the lightest person makes the boat overweight), so the heaviest person must go alone

Either way, once we've decided the fate of the heaviest remaining person, we never need to reconsider them. This greedy choice is safe because: if the heaviest person *can* pair with the lightest, pairing them together is never worse than pairing the heaviest with any other (heavier) person — pairing heaviest with lightest "frees up" the more moderate-weight people to pair with each other later.

**Why two pointers works here:** After sorting, we use `lo` starting at the lightest person and `hi` starting at the heaviest. We greedily try to pair them; if it works, both pointers move inward; if not, only the heavy pointer moves inward (that person sails alone). This process only moves pointers toward each other, giving a single O(n) pass after sorting.

---

## Algorithm Steps

1. Sort the `people` array in ascending order
2. Initialize `lo = 0`, `hi = people.length - 1`, `boats = 0`
3. While `lo <= hi`:
   - If `people[lo] + people[hi] <= limit`: the lightest and heaviest person can share a boat, so increment `lo`
   - Always decrement `hi` (the heaviest remaining person always leaves, either alone or paired with `lo`)
   - Increment `boats` by 1 (one boat used per iteration)
4. Return `boats`

---

## Java Solution

**Sort + Two Pointer (Greedy Pairing)**
```java
class Solution {
    public int numRescueBoats(int[] people, int limit) {
        // Step 1: sort so we can pair lightest with heaviest
        Arrays.sort(people);

        int lo = 0;                      // pointer to lightest remaining person
        int hi = people.length - 1;      // pointer to heaviest remaining person
        int boats = 0;

        while (lo <= hi) {
            // Try to pair the lightest person with the heaviest person
            if (people[lo] + people[hi] <= limit) {
                lo++;  // lightest person is paired, move inward
            }
            // Heaviest person always departs this round,
            // either paired with lo, or alone if pairing doesn't fit
            hi--;
            boats++;
        }

        return boats;
    }
}
```

**Brute Force (for comparison, not optimal)**
```java
class Solution {
    public int numRescueBoats(int[] people, int limit) {
        Arrays.sort(people);
        int n = people.length;
        boolean[] used = new boolean[n];
        int boats = 0;

        // For each unpaired heaviest person, try to find the lightest
        // unpaired person that fits with them (O(n^2) scan)
        for (int hi = n - 1; hi >= 0; hi--) {
            if (used[hi]) continue;
            used[hi] = true;
            boats++;
            for (int lo = 0; lo < hi; lo++) {
                if (!used[lo] && people[lo] + people[hi] <= limit) {
                    used[lo] = true;
                    break;
                }
            }
        }

        return boats;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n log n)
- Sorting the array dominates: O(n log n)
- The two-pointer pass afterward is O(n), since `lo` and `hi` together move at most n times total
- Total: O(n log n)

**Space Complexity:** O(1) extra (excluding sort's internal space)
- Only a constant number of pointer/counter variables are used
- Sorting in Java uses O(log n) auxiliary stack space for primitives (dual-pivot quicksort)

---

## Additional Notes

- **Edge Cases:**
  - Single person: always needs exactly 1 boat
  - Every person's weight equals `limit`: no one can share a boat, answer equals `people.length`
  - All people can pair up two at a time (e.g., all weights are small): answer is `ceil(n / 2)`
  - `people[i] == limit` for some person: that person must go alone in a boat (still counts as 1 boat, still valid since `limit <= limit`)

- **Common Mistakes:**
  - Forgetting to decrement `hi` on every iteration — the heaviest person always leaves the pool of remaining people, whether paired or alone
  - Incrementing `boats` inconsistently or double-counting when a pair is formed
  - Not sorting first, which breaks the safety of the greedy heaviest+lightest pairing strategy
  - Using `lo < hi` instead of `lo <= hi`, which would skip processing the middle element when `n` is odd

- **Visualization:**
  ```
  people = [3, 2, 2, 1], limit = 3
  Sorted: [1, 2, 2, 3]
           lo=0        hi=3

  Iter 1: people[0]+people[3] = 1+3 = 4 > 3 -> don't pair, hi-- -> hi=2, boats=1
  Iter 2: people[0]+people[2] = 1+2 = 3 <= 3 -> pair, lo++ -> lo=1, hi-- -> hi=1, boats=2
  Iter 3: lo=1 <= hi=1: people[1]+people[1] = 2+2 = 4 > 3 -> don't pair, hi-- -> hi=0, boats=3
  Loop ends (lo=1 > hi=0)

  Result: 3 boats
  ```

- **Alternative Approaches:**
  - Greedy with a two-pointer scan (shown above) is optimal at O(n log n)
  - A brute-force pairing search is O(n^2) and unnecessary given the greedy proof

- **Similar Problems:**
  - Container With Most Water
  - Assign Cookies
  - Two City Scheduling
  - Minimize Maximum Pair Sum in Array

- **Follow-up:**
  - What if each boat could carry more than 2 people? (Becomes a more complex bin-packing style problem, no longer solvable purely with two pointers)
  - What if you needed to also minimize total boat trips over time rather than boat count? (Different optimization objective)
