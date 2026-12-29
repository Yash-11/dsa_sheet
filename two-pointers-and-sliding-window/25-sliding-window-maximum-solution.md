# Sliding Window Maximum

## Problem Description

You are given an array of integers `nums`, and a sliding window of size `k` which is moving from the very left of the array to the very right. You can only see the `k` numbers in the window. Each time the sliding window moves right by one position.

Return an array of the maximum value in each window.

**Constraints:**
- 1 <= nums.length <= 10^5
- -10^4 <= nums[i] <= 10^4
- 1 <= k <= nums.length

---

## Examples

### Example 1:
```
Input: nums = [1,3,-1,-3,5,3,6,7], k = 3
Output: [3,3,5,5,6,7]
Explanation:
Window position                Max
---------------               -----
[1  3  -1] -3  5  3  6  7       3
 1 [3  -1  -3] 5  3  6  7       3
 1  3 [-1  -3  5] 3  6  7       5
 1  3  -1 [-3  5  3] 6  7       5
 1  3  -1  -3 [5  3  6] 7       6
 1  3  -1  -3  5 [3  6  7]      7
```

### Example 2:
```
Input: nums = [1], k = 1
Output: [1]
Explanation: Only one window, containing the single element.
```

### Example 3:
```
Input: nums = [9,8,7,6,5], k = 2
Output: [9,8,7,6]
Explanation: The array is strictly decreasing, so the max of each window is always its leftmost (earliest) element.
```

---

## Approach/Intuition

The naive approach — scan all `k` elements of every window to find its max — costs O(n·k), which is too slow when both `n` and `k` are large (worst case O(n²)). We need a way to track "the current window's maximum" that updates in **amortized O(1)** as the window slides.

**Key Insight — Monotonic Deque:** Maintain a **double-ended queue of indices** (not values) into `nums`, with the invariant that **the values at those indices are in strictly decreasing order from front to back**. Under this invariant, the front of the deque is *always* the index of the maximum value currently in the window.

**Why a decreasing deque works:** Suppose we're about to add `nums[i]` to the back of the deque, and the current back of the deque has a smaller-or-equal value. That back element can **never be the answer for any future window** — because `nums[i]` is both *more recent* (will stay in the window at least as long) and *at least as large*. It is therefore useless and can be safely discarded. Repeating this eviction (pop from the back while the back's value ≤ `nums[i]`) before pushing `i` maintains the decreasing invariant, and guarantees we never throw away a value that could still be a future window's maximum.

**The front of the deque expires, not just shrinks:** As the window slides right, the leftmost index may fall out of the window's range. We check if the deque's front index is `<= right - k` (i.e., outside the current window `[right - k + 1, right]`) and pop it from the front if so. Because indices are stored in increasing order (front to back, oldest to newest) and values are stored in decreasing order (front to back), popping expired indices from the front and popping smaller values from the back are both correct O(1) operations.

**Small trace** for `nums = [1,3,-1,-3,5,3,6,7], k = 3` (deque stores indices, shown with values in parentheses):
```
i=0 (val=1):  deque=[0]                       -> window not full yet
i=1 (val=3):  1's value(1) <= 3, pop 0.
              deque=[1]                        -> window not full yet
i=2 (val=-1): -1 < 3, just push.
              deque=[1,2]  (values 3,-1)        -> window full [0,1,2], max=nums[1]=3
i=3 (val=-3): -3 < -1, just push.
              deque=[1,2,3] (values 3,-1,-3)
              front index 1 still in window [1,3] -> max=nums[1]=3
i=4 (val=5):  pop 3(-3<=5), pop 2(-1<=5), pop 1(3<=5).
              deque=[4] (value 5)
              window [2,4] -> max=nums[4]=5
i=5 (val=3):  3 <= 3? front-of-back is 5>3, just push.
              deque=[4,5] (values 5,3)
              window [3,5] -> max=nums[4]=5
i=6 (val=6):  pop 5(3<=6), pop 4(5<=6).
              deque=[6] (value 6)
              window [4,6] -> max=nums[6]=6
i=7 (val=7):  pop 6(6<=7).
              deque=[7] (value 7)
              window [5,7] -> max=nums[7]=7

Result: [3,3,5,5,6,7]  matches expected output
```

---

## Algorithm Steps

1. Create an empty `Deque<Integer>` to hold **indices** of `nums`, and a result array of size `n - k + 1`.
2. For each index `i` from `0` to `n - 1`:
   - **Shrink from front:** while the deque is not empty and its front index is `<= i - k` (out of the current window), remove it from the front.
   - **Shrink from back:** while the deque is not empty and `nums[deque.peekLast()] <= nums[i]`, remove from the back (those values can never be a max again).
   - **Push:** add index `i` to the back of the deque.
   - **Record:** once `i >= k - 1` (the first full window has formed), the current window's maximum is `nums[deque.peekFirst()]` — append it to the result.
3. Return the result array.

---

## Java Solution

**Monotonic Deque (Optimal, O(n))**
```java
import java.util.ArrayDeque;
import java.util.Deque;

class Solution {
    public int[] maxSlidingWindow(int[] nums, int k) {
        int n = nums.length;
        int[] result = new int[n - k + 1];
        int resultIndex = 0;

        // Deque holds INDICES into nums, values at those indices are kept
        // in strictly decreasing order from front to back.
        // Front of the deque is always the index of the current window's max.
        Deque<Integer> deque = new ArrayDeque<>();

        for (int i = 0; i < n; i++) {
            // 1. Evict indices that have fallen out of the window on the left.
            //    Window is [i - k + 1, i], so any index <= i - k is stale.
            while (!deque.isEmpty() && deque.peekFirst() <= i - k) {
                deque.pollFirst();
            }

            // 2. Evict indices from the back whose values are <= nums[i].
            //    They can never be the max again since nums[i] is newer and >=.
            while (!deque.isEmpty() && nums[deque.peekLast()] <= nums[i]) {
                deque.pollLast();
            }

            // 3. Push the current index; it's now a candidate max.
            deque.offerLast(i);

            // 4. Once the first window is fully formed, record its max.
            if (i >= k - 1) {
                result[resultIndex++] = nums[deque.peekFirst()];
            }
        }

        return result;
    }
}
```

**Alternative: Max-Heap (Priority Queue) Approach — O(n log n)**
```java
import java.util.PriorityQueue;

class Solution {
    public int[] maxSlidingWindow(int[] nums, int k) {
        int n = nums.length;
        int[] result = new int[n - k + 1];

        // Max-heap of [value, index] pairs, ordered by value descending
        PriorityQueue<int[]> heap = new PriorityQueue<>((a, b) -> b[0] - a[0]);

        for (int i = 0; i < k; i++) {
            heap.offer(new int[]{nums[i], i});
        }
        result[0] = heap.peek()[0];

        for (int i = k; i < n; i++) {
            heap.offer(new int[]{nums[i], i});

            // Lazily discard heap-top entries whose index has fallen out of the window
            while (heap.peek()[1] <= i - k) {
                heap.poll();
            }

            result[i - k + 1] = heap.peek()[0];
        }

        return result;
    }
}
```

**Brute Force: Scan Every Window — O(n·k)**
```java
class Solution {
    public int[] maxSlidingWindow(int[] nums, int k) {
        int n = nums.length;
        int[] result = new int[n - k + 1];

        for (int i = 0; i + k <= n; i++) {
            int max = Integer.MIN_VALUE;
            for (int j = i; j < i + k; j++) {
                max = Math.max(max, nums[j]);
            }
            result[i] = max;
        }

        return result;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Each index is pushed onto the deque exactly once and popped at most once (either from the front when it expires, or from the back when a larger value displaces it), so the total number of deque operations across the whole run is bounded by O(2n) = O(n).
- The max-heap alternative is O(n log n) since every insertion/removal costs O(log n).
- The brute force is O(n·k), which degrades to O(n²) when `k` is close to `n`.

**Space Complexity:** O(k)
- The deque holds at most `k` indices at any time (it can never grow past the window size, since the front-eviction step removes anything that would exceed the window).
- The output array of size `n - k + 1` is the required return value and typically not counted as extra space.

---

## Additional Notes

- **Edge Cases:**
  - `k == 1` — every element is its own window's max; result equals `nums` unchanged
  - `k == n` — a single window spanning the whole array; result has exactly one element, the global max
  - Strictly increasing array — deque always ends up holding just the single most recent index (everything before gets popped from the back)
  - Strictly decreasing array — deque grows to hold up to `k` indices at once, each expiring one at a time from the front
  - Duplicate values — using `<=` (not `<`) in the back-eviction step is important; it correctly keeps only the *most recent* occurrence of a repeated max value, which matters for when older duplicates would expire from the window sooner

- **Common Mistakes:**
  - Storing **values** instead of **indices** in the deque — without indices you can't tell when the front has expired out of the window
  - Using `<` instead of `<=` when evicting from the back — this keeps stale duplicate maxima around longer than necessary (not incorrect, but wasteful; with `<=` the deque stays smaller)
  - Forgetting to check `i >= k - 1` before recording a result — would record maxes for incomplete windows
  - Using a regular `Queue`/`Stack` instead of a `Deque` — the algorithm needs to remove from **both** ends efficiently, which only a deque supports in O(1)

- **Why the Deque Invariant Holds:**
  ```
  Invariant: nums[deque[0]] > nums[deque[1]] > ... > nums[deque[last]]
             (strictly decreasing values, front to back)
             AND deque[0] < deque[1] < ... < deque[last]
             (strictly increasing indices, front to back)

  This means:
  - The front is always the largest value currently "alive" in the window
  - Every element still in the deque is a valid candidate for SOME future window's max
    (nothing "useless" is ever kept)
  ```

- **Alternative Approaches:**
  - Max-heap (priority queue) with lazy deletion: O(n log n) time, O(n) space — simpler to reason about but asymptotically slower than the deque
  - Sparse table / Segment tree for range-maximum queries: O(n log n) preprocessing, O(1) or O(log n) per query — overkill for a single left-to-right sliding pass, more useful if arbitrary range-max queries are needed afterward
  - Brute force: O(n·k) — acceptable only for small `k`

- **Similar Problems:**
  - Sliding Window Median
  - Shortest Subarray with Sum at Least K
  - Constrained Subsequence Sum
  - Jump Game VI

- **Follow-up:**
  - What if you also needed the sliding window **minimum** simultaneously? (Maintain a second monotonic deque, increasing instead of decreasing)
  - What if the window size `k` could change dynamically between slides? (The deque approach still works, but front-eviction logic must use the current `k` instead of a fixed one)
