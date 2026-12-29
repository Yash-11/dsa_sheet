# Fruit Into Baskets

## Problem Description

You are visiting a farm that has a single row of fruit trees arranged from left to right. The trees are represented by an integer array `fruits` where `fruits[i]` is the **type** of fruit the `i`th tree produces.

You want to collect as much fruit as possible. However, the owner has some strict rules that you must follow:
- You only have **two baskets**, and each basket can only hold a **single type** of fruit. There is no limit on the amount of fruit each basket can hold.
- Starting from any tree of your choice, you must pick **exactly one fruit** from every tree (including the start tree) while moving to the right. The picked fruits must fit in one of your baskets.
- Once you reach a tree with fruit that cannot fit in your baskets, you must stop.

Given the integer array `fruits`, return the **maximum** number of fruits you can pick.

**Constraints:**
- 1 <= fruits.length <= 10^5
- 0 <= fruits[i] < fruits.length

---

## Examples

### Example 1:
```
Input: fruits = [1,2,1]
Output: 3
Explanation: We can pick from all 3 trees.
```

### Example 2:
```
Input: fruits = [0,1,2,2]
Output: 3
Explanation: We can pick from trees [1,2,2]. If we had started at the first tree, we would only pick from trees [0,1].
```

### Example 3:
```
Input: fruits = [1,2,3,2,2]
Output: 4
Explanation: We can pick from trees [2,3,2,2]. If we had started at the first tree, we would only pick from trees [1,2].
```

---

## Approach/Intuition

Strip away the fruit-picking story and this is exactly: **find the length of the longest contiguous subarray that contains at most 2 distinct values.** Each basket = one distinct fruit type allowed in the window.

**Key Insight:** This is the "at most K distinct" sliding window pattern, with `K = 2`. We expand the window with a right pointer, tracking the count of each fruit type currently inside the window using a hash map. As long as the map contains at most 2 distinct keys, the window is valid (fits in our two baskets). The instant a third distinct fruit type would appear, we must shrink from the left — removing fruit types entirely from the map once their count drops to zero — until we're back down to 2 or fewer types.

**Why sliding window (not brute force):** A brute-force check of every start/end pair is O(n²). Because "at most K distinct types in this window" only ever gets easier to satisfy as we shrink the window (removing elements can only remove distinct types, never add them), the two-pointer approach is monotonic: once we've found the smallest valid `left` for a given `right`, we never need to move `left` backward as `right` continues to increase. This monotonicity is exactly what makes the single-pass two-pointer sweep correct and O(n).

---

## Algorithm Steps

1. Initialize `left = 0`, an empty `HashMap<Integer, Integer>` called `basket` (maps fruit type → count in current window), and `maxFruits = 0`
2. Iterate `right` from `0` to `fruits.length - 1`:
   - Add `fruits[right]` to `basket`, incrementing its count
   - While `basket.size() > 2` (more than 2 distinct fruit types in the window):
     - Decrement the count of `fruits[left]` in `basket`
     - If that count reaches `0`, remove `fruits[left]` from `basket` entirely
     - Increment `left`
   - Update `maxFruits = max(maxFruits, right - left + 1)`
3. Return `maxFruits`

---

## Java Solution

**Sliding Window with HashMap (Optimal)**
```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    public int totalFruit(int[] fruits) {
        Map<Integer, Integer> basket = new HashMap<>(); // fruit type -> count in window
        int left = 0;
        int maxFruits = 0;

        for (int right = 0; right < fruits.length; right++) {
            // Expand window: add fruits[right] to the basket
            basket.put(fruits[right], basket.getOrDefault(fruits[right], 0) + 1);

            // Shrink window while we have more than 2 distinct fruit types
            while (basket.size() > 2) {
                int leftType = fruits[left];
                basket.put(leftType, basket.get(leftType) - 1);
                if (basket.get(leftType) == 0) {
                    basket.remove(leftType); // fully removed from window
                }
                left++;
            }

            // Window [left, right] now has at most 2 distinct fruit types
            maxFruits = Math.max(maxFruits, right - left + 1);
        }

        return maxFruits;
    }
}
```

**Optimized with Array-Based "Last Seen Index" Trick**

Since we only ever allow 2 distinct types, we can avoid the inner `while` loop entirely by tracking just the two current types and the last index of the type that's about to be evicted:
```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    public int totalFruit(int[] fruits) {
        Map<Integer, Integer> lastSeen = new HashMap<>(); // fruit type -> most recent index
        int left = 0;
        int maxFruits = 0;

        for (int right = 0; right < fruits.length; right++) {
            lastSeen.put(fruits[right], right);

            // If we've exceeded 2 distinct types, jump left forward past the
            // type whose most recent occurrence is furthest back
            if (lastSeen.size() > 2) {
                int minIndex = Integer.MAX_VALUE;
                int typeToRemove = -1;
                for (Map.Entry<Integer, Integer> entry : lastSeen.entrySet()) {
                    if (entry.getValue() < minIndex) {
                        minIndex = entry.getValue();
                        typeToRemove = entry.getKey();
                    }
                }
                lastSeen.remove(typeToRemove);
                left = minIndex + 1;
            }

            maxFruits = Math.max(maxFruits, right - left + 1);
        }

        return maxFruits;
    }
}
```

**Brute Force (for comparison)**
```java
class Solution {
    public int totalFruit(int[] fruits) {
        int n = fruits.length;
        int maxFruits = 0;

        for (int i = 0; i < n; i++) {
            java.util.Set<Integer> types = new java.util.HashSet<>();
            int j = i;
            while (j < n) {
                types.add(fruits[j]);
                if (types.size() > 2) {
                    break;
                }
                j++;
            }
            maxFruits = Math.max(maxFruits, j - i);
        }

        return maxFruits;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- The primary solution: `right` scans the array once; `left` only ever moves forward, so total pointer movement across the whole run is O(n)
- HashMap operations (`get`, `put`, `remove`) are O(1) on average
- The "last seen index" variant technically has an inner loop over at most 3 map entries, which is still O(1) per step since the map size is capped at 3, so overall still O(n)

**Space Complexity:** O(1)
- The map holds at most 3 entries at any time (2 valid types + 1 about to be evicted), which is a constant bound independent of `n`

---

## Additional Notes

- **Edge Cases:**
  - Array with only 1 distinct fruit type: entire array is a valid window, answer is `fruits.length`
  - Array of length 1: answer is `1`
  - All trees the same type: answer is `fruits.length`
  - Exactly 2 distinct types throughout: answer is `fruits.length`

- **Common Mistakes:**
  - Forgetting to remove a fruit type from the map once its count hits 0 — leaves stale keys that inflate `basket.size()` and produce wrong "too many types" decisions
  - Using a `Set` instead of counting occurrences — a set alone can't tell you when a type has left the window versus still being present elsewhere in it
  - Off-by-one when computing window length (`right - left + 1`, not `right - left`)

- **Visualization:**
  ```
  fruits = [1,2,1]

  right=0: basket={1:1}                     window=[0,0] len=1
  right=1: basket={1:1,2:1}                 window=[0,1] len=2
  right=2: basket={1:2,2:1}                 window=[0,2] len=3 (still ≤ 2 types)

  maxFruits = 3
  ```

  ```
  fruits = [0,1,2,2]

  right=0: basket={0:1}                     len=1
  right=1: basket={0:1,1:1}                 len=2
  right=2: basket={0:1,1:1,2:1} → size 3!   shrink: remove fruits[0]=0 → left=1
           basket={1:1,2:1}                 window=[1,2] len=2
  right=3: basket={1:1,2:2}                 window=[1,3] len=3

  maxFruits = 3
  ```

- **Alternative Approaches:**
  - The "last seen index" trick above avoids ever iterating multiple steps of `left` — instead it jumps directly to `minIndex + 1`, which is a nice O(1)-amortized refinement worth knowing for interviews
  - Generalizes directly to "Longest Substring with At Most K Distinct Characters" by replacing the hard-coded `2` with a parameter `k`

- **Similar Problems:**
  - Longest Substring with At Most Two Distinct Characters
  - Longest Substring with At Most K Distinct Characters
  - Max Consecutive Ones III
  - Subarrays with K Different Integers

- **Follow-up:**
  - What if you had `k` baskets instead of 2? (Direct generalization — replace the constant 2 with `k` in the window-validity check)
  - What if you needed to also report which trees were picked, not just the count? (Track the `left`/`right` values at the point `maxFruits` was last updated)
