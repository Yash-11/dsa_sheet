# Koko Eating Bananas

## Problem Description

Koko loves to eat bananas. There are `n` piles of bananas, the `ith` pile has `piles[i]` bananas. The guards have gone and will come back in `h` hours. Koko can decide her bananas-per-hour eating speed of `k`. Each hour, she chooses some pile of bananas and eats `k` bananas from that pile. If the pile has less than `k` bananas, she eats all of them and will not eat any more bananas during that hour.

Return the minimum integer `k` such that she can eat all the bananas within `h` hours.

**Constraints:**
- 1 <= piles.length <= 10^4
- piles.length <= h <= 10^9
- 1 <= piles[i] <= 10^9

---

## Examples

### Example 1:
```
Input: piles = [3,6,7,11], h = 8
Output: 4
Explanation:
- At speed 4: takes 1+2+2+3 = 8 hours
- At speed 3: takes 1+2+3+4 = 10 hours (too slow)
```

### Example 2:
```
Input: piles = [30,11,23,4,20], h = 5
Output: 30
Explanation: At speed 30, she can finish each pile in 1 hour.
```

### Example 3:
```
Input: piles = [30,11,23,4,20], h = 6
Output: 23
```

---

## Approach/Intuition

**Binary Search on Answer** pattern.

**Key Insight:** We're not searching in the array, but searching for the optimal value of `k` (eating speed).

**Observation:**
- Minimum possible speed: 1 banana/hour
- Maximum needed speed: max(piles) bananas/hour
- If we can finish with speed `k`, we can finish with speed `k+1` (monotonic property)
- Find minimum `k` where we can finish in `h` hours

**Strategy:**
1. Binary search on the range [1, max(piles)]
2. For each mid value, check if Koko can finish in `h` hours
3. If yes, try smaller speed (search left)
4. If no, need higher speed (search right)

---

## Algorithm Steps

1. Set `left = 1`, `right = max(piles)`
2. While `left < right`:
   - Calculate `mid` (candidate speed)
   - Calculate hours needed at speed `mid`
   - If `hoursNeeded <= h`, try smaller speed: `right = mid`
   - Else need faster speed: `left = mid + 1`
3. Return `left` (minimum valid speed)

**Helper Function:** Calculate hours needed for given speed
- For each pile: `hours += ceil(pile / speed) = (pile + speed - 1) / speed`

---

## Java Solution

```java
class Solution {
    public int minEatingSpeed(int[] piles, int h) {
        // Find the maximum pile size
        int left = 1;
        int right = 0;
        for (int pile : piles) {
            right = Math.max(right, pile);
        }

        // Binary search on eating speed
        while (left < right) {
            int mid = left + (right - left) / 2;

            // Check if we can finish all piles in h hours at speed mid
            if (canFinish(piles, mid, h)) {
                right = mid;  // Try slower speed
            } else {
                left = mid + 1;  // Need faster speed
            }
        }

        return left;
    }

    private boolean canFinish(int[] piles, int speed, int h) {
        long hoursNeeded = 0;

        for (int pile : piles) {
            // Calculate hours needed for this pile
            // Ceiling division: (pile + speed - 1) / speed
            hoursNeeded += (pile + speed - 1) / speed;

            // Early termination if already exceeded h
            if (hoursNeeded > h) {
                return false;
            }
        }

        return hoursNeeded <= h;
    }
}
```

**Alternative: Using Math.ceil**
```java
class Solution {
    public int minEatingSpeed(int[] piles, int h) {
        int left = 1;
        int right = 0;
        for (int pile : piles) {
            right = Math.max(right, pile);
        }

        while (left < right) {
            int mid = left + (right - left) / 2;

            long hours = 0;
            for (int pile : piles) {
                hours += Math.ceil((double) pile / mid);
            }

            if (hours <= h) {
                right = mid;
            } else {
                left = mid + 1;
            }
        }

        return left;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n * log m)
- n = number of piles
- m = max(piles)
- Binary search iterations: O(log m)
- Each iteration checks all piles: O(n)

**Space Complexity:** O(1)
- Only using constant extra variables

---

## Additional Notes

- **Edge Cases:**
  - Single pile
  - h equals number of piles (must use max speed)
  - h is very large (minimum speed of 1 works)
  - All piles same size

- **Common Mistakes:**
  - Using `left <= right` instead of `left < right`
  - Integer overflow when calculating hours (use long)
  - Wrong ceiling division formula
  - Not finding minimum speed (finding any valid speed)

- **Ceiling Division Without Math.ceil:**
  ```java
  // Instead of: (int) Math.ceil((double) pile / speed)
  // Use: (pile + speed - 1) / speed

  Why it works:
  pile = 7, speed = 3
  Math.ceil(7/3) = Math.ceil(2.33) = 3
  (7 + 3 - 1) / 3 = 9 / 3 = 3 ✓
  ```

- **Step-by-step Example:**
  ```
  piles = [3,6,7,11], h = 8

  left=1, right=11

  Step 1: mid=6
          hours: 1+1+2+2 = 6 <= 8 ✓
          Can finish, try slower: right=6

  Step 2: left=1, right=6, mid=3
          hours: 1+2+3+4 = 10 > 8 ✗
          Too slow, need faster: left=4

  Step 3: left=4, right=6, mid=5
          hours: 1+2+2+3 = 8 <= 8 ✓
          Can finish, try slower: right=5

  Step 4: left=4, right=5, mid=4
          hours: 1+2+2+3 = 8 <= 8 ✓
          Can finish, try slower: right=4

  Step 5: left=4, right=4 → exit
  Answer: 4
  ```

- **Binary Search on Answer Pattern:**
  ```
  When to use:
  1. Find minimum/maximum value that satisfies a condition
  2. Condition has monotonic property
  3. Can check if a value works in reasonable time

  Template:
  - left = minimum possible answer
  - right = maximum possible answer
  - Binary search to find optimal answer
  ```

- **Similar Problems:**
  - Capacity to Ship Packages Within D Days
  - Split Array Largest Sum
  - Minimize Max Distance to Gas Station
  - Allocate Minimum Number of Pages
  - Painter's Partition Problem

- **Follow-up:**
  - What if Koko can eat from multiple piles in an hour?
  - What if different piles have different eating times?
  - Minimize the maximum eating time instead?

- **Interview Tips:**
  - Recognize "binary search on answer" pattern
  - Explain the monotonic property
  - Draw the search space
  - Walk through the canFinish() logic
