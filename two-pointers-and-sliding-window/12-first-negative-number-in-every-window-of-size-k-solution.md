# First Negative Number in Every Window of Size K

## Problem Description

Given an array `arr` of integers and a positive integer `k`, find the first negative number in every contiguous window (subarray) of size `k`. If a window does not contain a negative number, the answer for that window is `0`.

Return a list (or array) of these answers, one per window, in order.

**Constraints:**
- 1 <= arr.length <= 10^5
- 1 <= k <= arr.length
- -10^5 <= arr[i] <= 10^5

---

## Examples

### Example 1:
```
Input: arr = [12, -1, -7, 8, -15, 30, 16, 28], k = 3
Output: [-1, -1, -7, -15, -15, 0]
Explanation:
Window [12,-1,-7]  -> first negative: -1
Window [-1,-7,8]   -> first negative: -1
Window [-7,8,-15]  -> first negative: -7
Window [8,-15,30]  -> first negative: -15
Window [-15,30,16] -> first negative: -15
Window [30,16,28]  -> no negative: 0
```

### Example 2:
```
Input: arr = [-8, 2, 3, -6, 10], k = 2
Output: [-8, 0, -6, -6]
Explanation:
Window [-8,2]  -> -8
Window [2,3]   -> 0 (no negative)
Window [3,-6]  -> -6
Window [-6,10] -> -6
```

### Example 3:
```
Input: arr = [5, 5, 5], k = 2
Output: [0, 0]
Explanation: No negative numbers exist anywhere in the array, so every window's answer is 0
```

---

## Approach/Intuition

**Brute force** would scan all `k` elements of each window looking for the first negative number, giving O(n * k) time in the worst case.

**Key Insight:** We don't need to rescan the whole window every time — we only care about **negative number indices** that currently fall inside the window, and specifically the **earliest** one. This is a perfect fit for a **Deque (double-ended queue)** used as a sliding index buffer:

- We push the index of every negative number we encounter onto the back of the deque
- The front of the deque always holds the index of the *first* negative number within the current window (since we only ever add indices in increasing order, the front is always the earliest)
- When the window slides forward, if the index at the front of the deque has fallen out of the window's left boundary, we pop it from the front
- The answer for the current window is `arr[deque.front()]` if the deque is non-empty, else `0`

**Why sliding window (with deque) works here:** The window size is fixed at `k`, so this is another fixed-size sliding window problem, similar to Maximum Sum Subarray of Size K, but instead of maintaining a running sum, we maintain a running **candidate list of relevant indices** using a deque so that removing stale entries (that fell out of the window) and finding the front element are both O(1) amortized operations.

---

## Algorithm Steps

1. Initialize an empty `Deque<Integer>` to store indices of negative numbers currently within the window, and a result list
2. **Process the first window** (indices `0` to `k-1`):
   - For each index `i`, if `arr[i] < 0`, add `i` to the back of the deque
3. After processing the first window, record the answer: `arr[deque.peekFirst()]` if deque is non-empty, else `0`
4. **Slide the window** for `right` from `k` to `n - 1`:
   - If the front of the deque is now outside the window (i.e., `deque.peekFirst() <= right - k`), remove it from the front
   - If `arr[right] < 0`, add `right` to the back of the deque
   - Record the answer for this window: `arr[deque.peekFirst()]` if deque is non-empty, else `0`
5. Return the list of recorded answers

---

## Java Solution

**Sliding Window with Deque - O(n)**
```java
class Solution {
    public List<Long> printFirstNegativeInteger(int[] arr, int k) {
        List<Long> result = new ArrayList<>();
        Deque<Integer> negativeIndices = new ArrayDeque<>();  // stores indices of negatives in current window
        int n = arr.length;

        // Step 1: process the first window [0, k-1]
        for (int i = 0; i < k; i++) {
            if (arr[i] < 0) {
                negativeIndices.addLast(i);
            }
        }

        // Record answer for first window
        if (!negativeIndices.isEmpty()) {
            result.add((long) arr[negativeIndices.peekFirst()]);
        } else {
            result.add(0L);
        }

        // Step 2: slide the window across the rest of the array
        for (int right = k; right < n; right++) {
            // Remove indices that have fallen out of the window's left boundary
            while (!negativeIndices.isEmpty() && negativeIndices.peekFirst() <= right - k) {
                negativeIndices.pollFirst();
            }

            // Add the new element's index if it's negative
            if (arr[right] < 0) {
                negativeIndices.addLast(right);
            }

            // Record the answer for this window
            if (!negativeIndices.isEmpty()) {
                result.add((long) arr[negativeIndices.peekFirst()]);
            } else {
                result.add(0L);
            }
        }

        return result;
    }
}
```

**Brute Force (for comparison, not optimal)**
```java
class Solution {
    public List<Long> printFirstNegativeInteger(int[] arr, int k) {
        List<Long> result = new ArrayList<>();
        int n = arr.length;

        // For each window, scan all k elements looking for the first negative
        for (int start = 0; start + k <= n; start++) {
            long firstNegative = 0L;
            for (int i = start; i < start + k; i++) {
                if (arr[i] < 0) {
                    firstNegative = arr[i];
                    break;  // stop at the first negative found
                }
            }
            result.add(firstNegative);
        }

        return result;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Sliding window with deque: each index is added to the deque at most once and removed at most once, so total deque operations across the whole algorithm are O(n), giving overall O(n) time
- Brute force: O(n * k) in the worst case, since each of the O(n) windows can require scanning up to k elements

**Space Complexity:** O(k)
- The deque holds at most `k` indices at any time (bounded by the window size)
- The result list itself uses O(n) space, but that's required for the output regardless of approach

---

## Additional Notes

- **Edge Cases:**
  - No negative numbers anywhere in the array: every window's answer is `0`
  - All numbers negative: every window's answer is `arr[start]` of that window (the earliest index always stays at the front)
  - `k == arr.length`: only one window, one answer
  - `k == 1`: each window is a single element; answer is that element if negative, else `0`

- **Common Mistakes:**
  - Using a simple queue/list and scanning it linearly to find/remove the front index — still correct but loses the O(n) guarantee if done carelessly (should be O(1) amortized per operation with proper deque usage)
  - Off-by-one error in the "index fell out of window" check — should be `index <= right - k`, i.e., index is at or before the window's new left boundary
  - Forgetting to use `Long`/`long` in languages where numbers could overflow `int` in edge cases (not an issue here given constraints, but good defensive practice consistent with the GfG-style signature)
  - Not handling the empty deque case, causing a `NoSuchElementException` when peeking

- **Visualization:**
  ```
  arr = [12, -1, -7, 8, -15, 30, 16, 28], k = 3

  Window [12,-1,-7] (indices 0,1,2): deque=[1,2] -> answer arr[1]=-1
  Slide right=3 (arr[3]=8): front idx=1 still in window (1 > 0) -> no pop
                              8 not negative -> deque=[1,2] -> answer arr[1]=-1
  Slide right=4 (arr[4]=-15): front idx=1 falls out (1 <= 4-3=1) -> pop -> deque=[2]
                               -15 is negative -> deque=[2,4] -> answer arr[2]=-7
  Slide right=5 (arr[5]=30): front idx=2 falls out (2 <= 5-3=2) -> pop -> deque=[4]
                              30 not negative -> deque=[4] -> answer arr[4]=-15
  Slide right=6 (arr[6]=16): front idx=4 still in window (4 > 3) -> no pop
                              16 not negative -> deque=[4] -> answer arr[4]=-15
  Slide right=7 (arr[7]=28): front idx=4 falls out (4 <= 7-3=4) -> pop -> deque=[]
                              28 not negative -> deque=[] -> answer 0

  Result: [-1, -1, -7, -15, -15, 0]
  ```

- **Alternative Approaches:**
  - Brute force scanning each window: simple but O(n*k), too slow for large inputs
  - Using an `ArrayDeque<Integer>` (as shown) is preferred over `LinkedList` for performance since it avoids node allocation overhead

- **Similar Problems:**
  - Sliding Window Maximum
  - Maximum Sum Subarray of Size K
  - First Unique Character in a String (different technique, related "track first occurrence" idea)

- **Follow-up:**
  - Can you solve it with O(1) extra space (ignoring the deque)? (Generally not possible while maintaining O(n) time, since we need to track multiple candidate negative indices)
  - What if you needed the *last* negative number in every window instead? (Simplifies to tracking just the most recent negative index seen, no deque needed)
