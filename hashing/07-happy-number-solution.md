# Happy Number

## Problem Description

Write an algorithm to determine if a number `n` is happy.

A **happy number** is a number defined by the following process:
- Starting with any positive integer, replace the number by the sum of the squares of its digits.
- Repeat the process until the number equals 1 (where it will stay), or it **loops endlessly in a cycle** which does not include 1.
- Those numbers for which this process **ends in 1** are happy.

Return `true` if `n` is a happy number, and `false` if not.

**Constraints:**
- 1 <= n <= 2^31 - 1

---

## Examples

### Example 1:
```
Input: n = 19
Output: true
Explanation: 1^2 + 9^2 = 82
             8^2 + 2^2 = 68
             6^2 + 8^2 = 100
             1^2 + 0^2 + 0^2 = 1
```

### Example 2:
```
Input: n = 2
Output: false
Explanation: 2 -> 4 -> 16 -> 37 -> 58 -> 89 -> 145 -> 42 -> 20 -> 4 -> ...
             The sequence enters a cycle (4 -> 16 -> ... -> 4) that never reaches 1.
```

### Example 3:
```
Input: n = 1
Output: true
Explanation: n is already 1, so it is trivially happy.
```

---

## Approach/Intuition

The core question is: does repeatedly applying "sum of squares of digits" eventually reach 1, or does it fall into an infinite loop?

**Key Insight:** If the sequence of transformed numbers ever repeats a value it has seen before (other than reaching 1), it is guaranteed to cycle forever, because the transformation is a pure function of the current value — the same input always produces the same output. So instead of worrying about detecting an "infinite" loop, we only need to detect a **repeated value**.

This is exactly the "cycle detection" pattern, and a **HashSet** is the natural tool: keep track of every number we've already visited. If we're about to process a number we've seen before, we know we're stuck in a cycle that doesn't include 1, so the answer is `false`. If we ever land on 1, the answer is `true`.

**Why does this terminate at all?** For any number with `d` digits, the maximum possible sum of squared digits is `d * 9^2`. Once a number reaches 3 or more digits, this transformation actually produces a smaller number than the original (e.g., a 4-digit number maxes out at 4*81=324, a 3-digit number), so the sequence is bounded and eventually enters a small cycle of numbers below 243ish. This guarantees the process either reaches 1 or starts repeating — it can never grow unboundedly, which is why the HashSet approach is guaranteed to terminate.

**Alternative (O(1) space):** Floyd's Cycle Detection ("tortoise and hare") can detect the cycle without storing all seen values, trading a HashSet for two pointers moving at different speeds.

---

## Algorithm Steps

1. Create an empty `HashSet<Integer>` called `seen` to store numbers we've already visited.
2. While `n != 1` and `n` is not already in `seen`:
   - Add `n` to `seen`.
   - Replace `n` with the sum of the squares of its digits.
3. If the loop exits because `n == 1`, return `true`.
4. If the loop exits because `n` was found in `seen` (a repeat, cycle detected), return `false`.

---

## Java Solution

**HashSet Cycle Detection**
```java
class Solution {
    public boolean isHappy(int n) {
        // Track numbers we've already seen to detect cycles
        Set<Integer> seen = new HashSet<>();

        while (n != 1 && !seen.contains(n)) {
            seen.add(n);          // Mark current number as visited
            n = sumOfSquaredDigits(n);  // Transform to next number in sequence
        }

        // If we exited because n == 1, it's happy; otherwise we hit a cycle
        return n == 1;
    }

    // Computes the sum of the squares of each digit of n
    private int sumOfSquaredDigits(int n) {
        int sum = 0;
        while (n > 0) {
            int digit = n % 10;
            sum += digit * digit;
            n /= 10;
        }
        return sum;
    }
}
```

**Floyd's Cycle Detection (O(1) Space)**
```java
class Solution {
    public boolean isHappy(int n) {
        int slow = n;
        int fast = n;

        // Move slow by 1 step, fast by 2 steps, like Floyd's cycle detection in a linked list
        do {
            slow = sumOfSquaredDigits(slow);
            fast = sumOfSquaredDigits(sumOfSquaredDigits(fast));
        } while (slow != fast);

        // If the cycle converges on 1, n is happy
        return slow == 1;
    }

    private int sumOfSquaredDigits(int n) {
        int sum = 0;
        while (n > 0) {
            int digit = n % 10;
            sum += digit * digit;
            n /= 10;
        }
        return sum;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(log n) per transformation, and the number of transformations before termination is bounded by a small constant in practice
- Computing the digit-square-sum of a number takes O(log n) time (proportional to the number of digits).
- Once numbers drop below 1000, they enter a bounded cycle space, so the total number of iterations is effectively O(1) amortized for the HashSet approach — commonly cited as O(log n) overall for interview purposes.

**Space Complexity:**
- **HashSet approach:** O(log n) — in the worst case we store every distinct number seen before hitting 1 or a repeat, and each number has at most ~10 digits for the given constraints.
- **Floyd's cycle detection:** O(1) — only two pointer variables are used, no extra data structure.

---

## Additional Notes

- **Edge Cases:**
  - `n = 1` → trivially happy, returned immediately since the loop condition `n != 1` is false.
  - Single-digit numbers other than 1 and 7 (e.g., 2, 3, 4, 5, 6, 8, 9) all eventually cycle.
  - Large values of `n` near `2^31 - 1` still shrink quickly to a small number after the first transformation.

- **Common Mistakes:**
  - Forgetting to check for cycles and assuming the loop always terminates (it can run forever for unhappy numbers without cycle detection).
  - Off-by-one digit extraction errors, e.g., using `n % 10` incorrectly or forgetting to update `n /= 10`.
  - Using recursion without memoization/visited tracking, which risks stack overflow on unhappy numbers.

- **Alternative Approaches:**
  - **Memoized cycle set:** Same as the HashSet approach — the known cycle is `{4, 16, 37, 58, 89, 145, 42, 20}`, so you can hardcode this set and check membership instead of dynamically tracking seen values.
  - **Floyd's Tortoise and Hare:** Detects the cycle with O(1) space, same trick used in Linked List Cycle II.

- **Similar Problems:**
  - Linked List Cycle (cycle detection with Floyd's algorithm)
  - Linked List Cycle II
  - Find the Duplicate Number

- **Follow-up:**
  - Can you solve it without extra space? (Yes — Floyd's cycle detection.)
  - What if the transformation were sum of cubes instead of squares? (Same technique applies; different fixed cycle.)
