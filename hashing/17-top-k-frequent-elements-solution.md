# Top K Frequent Elements

## Problem Description

Given an integer array `nums` and an integer `k`, return the `k` most frequent elements. The answer can be returned **in any order**.

**Constraints:**
- 1 <= nums.length <= 10^5
- -10^4 <= nums[i] <= 10^4
- `k` is in the range `[1, the number of distinct elements in nums]`
- It is **guaranteed** that the answer is unique (no ties that would make the top-k ambiguous)

**Follow-up:** Your algorithm's time complexity must be better than `O(n log n)`, where `n` is the array's size (i.e., don't just sort by frequency).

---

## Examples

### Example 1:
```
Input: nums = [1,1,1,2,2,3], k = 2
Output: [1,2]
Explanation: 1 appears 3 times, 2 appears 2 times, 3 appears 1 time.
The 2 most frequent elements are 1 and 2.
```

### Example 2:
```
Input: nums = [1], k = 1
Output: [1]
Explanation: There is only one distinct element, so it is trivially the most frequent.
```

### Example 3:
```
Input: nums = [4,1,-1,2,-1,2,3], k = 2
Output: [-1,2]
Explanation: -1 appears 2 times, 2 appears 2 times, everything else appears once.
The 2 most frequent elements are -1 and 2 (order doesn't matter).
```

---

## Approach/Intuition

**Brute Force (O(n²) or O(n log n)):** Count frequencies with a HashMap (O(n)), then sort all distinct elements by frequency (O(d log d) where `d` is the number of distinct elements) and take the top `k`. This works but violates the "better than O(n log n)" follow-up when `d` is close to `n`.

**Key Insight — We don't need a full sort, just the top k:** Sorting gives us more information than we need (a total order over *all* elements) when we only care about the `k` largest by frequency. Two classic techniques avoid the full sort:

1. **Min-Heap of size k:** Maintain a heap of at most `k` (frequency, value) pairs. For each distinct element, if the heap has fewer than `k` elements, add it; otherwise, compare against the heap's smallest frequency and replace if the current element is more frequent. This keeps the heap size bounded at `k`, giving `O(n log k)` — better than `O(n log n)` when `k < n`.

2. **Bucket Sort (O(n)):** Since frequency can range only from `1` to `n` (an element can appear at most `n` times), we can create `n + 1` buckets indexed by frequency, where `bucket[f]` holds all elements that occur exactly `f` times. Then we scan buckets from highest frequency (`n`) down to `1`, collecting elements until we have `k` of them. This achieves true `O(n)` time since there's no comparison-based sorting at all — frequencies are bounded integers, enabling counting-sort-style placement.

**Why hashing works here:**
- Both approaches start by counting frequencies with a `HashMap<Integer, Integer>` (value → count), which requires O(1) average insertion/lookup per element, giving an O(n) frequency count pass.
- The choice between heap and bucket sort is about *how to extract the top k* from that frequency map efficiently, not about the counting step itself.

**Strategy (Bucket Sort — the fully optimal O(n) approach):**
1. Count frequency of each element using a HashMap.
2. Create an array of buckets, `buckets[i]` = list of elements with frequency exactly `i`, for `i` from `0` to `n`.
3. Walk buckets from `n` down to `1`, collecting elements into the result until `k` elements have been gathered.

---

## Algorithm Steps

**Bucket Sort approach:**

1. Build a `HashMap<Integer, Integer>` called `freq`, counting occurrences of each value in `nums`.
2. Create `List<Integer>[] buckets` of size `n + 1` (index = frequency, 0 to n), each initialized as an empty list.
3. For each entry `(value, count)` in `freq`, add `value` to `buckets[count]`.
4. Initialize an empty result list.
5. Iterate `i` from `n` down to `1`:
   - For each `value` in `buckets[i]`:
     - Add `value` to the result.
     - If result size reaches `k`, return the result immediately (converted to `int[]`).
6. Return the result.

**Min-Heap approach (alternative):**

1. Build the same `freq` HashMap.
2. Create a min-heap (`PriorityQueue`) ordered by frequency, comparing `freq.get(a)` vs `freq.get(b)`.
3. For each distinct value in `freq`:
   - Push it onto the heap.
   - If heap size exceeds `k`, pop the smallest-frequency element.
4. The heap now contains exactly the `k` most frequent elements; extract them into the result array.

---

## Java Solution

**Optimal: Bucket Sort — O(n) Time**
```java
class Solution {
    public int[] topKFrequent(int[] nums, int k) {
        int n = nums.length;

        // Step 1: Count frequency of each element
        Map<Integer, Integer> freq = new HashMap<>();
        for (int num : nums) {
            freq.put(num, freq.getOrDefault(num, 0) + 1);
        }

        // Step 2: Bucket sort — bucket[i] holds all elements with frequency exactly i.
        // Frequency can range from 1 to n, so we need n+1 buckets (index 0 unused/empty).
        List<Integer>[] buckets = new List[n + 1];
        for (int i = 0; i <= n; i++) {
            buckets[i] = new ArrayList<>();
        }
        for (Map.Entry<Integer, Integer> entry : freq.entrySet()) {
            buckets[entry.getValue()].add(entry.getKey());
        }

        // Step 3: Walk buckets from highest frequency to lowest, collecting top k
        int[] result = new int[k];
        int index = 0;
        for (int i = n; i >= 1 && index < k; i--) {
            for (int value : buckets[i]) {
                result[index++] = value;
                if (index == k) break;
            }
        }

        return result;
    }
}
```

**Alternative: Min-Heap of Size K — O(n log k)**
```java
class Solution {
    public int[] topKFrequent(int[] nums, int k) {
        // Step 1: Count frequency of each element
        Map<Integer, Integer> freq = new HashMap<>();
        for (int num : nums) {
            freq.put(num, freq.getOrDefault(num, 0) + 1);
        }

        // Step 2: Min-heap ordered by frequency; keep at most k elements
        PriorityQueue<Integer> minHeap = new PriorityQueue<>(
            (a, b) -> freq.get(a) - freq.get(b)
        );

        for (int value : freq.keySet()) {
            minHeap.offer(value);
            if (minHeap.size() > k) {
                minHeap.poll();  // Remove the least frequent element to keep heap size == k
            }
        }

        // Step 3: Extract results from the heap
        int[] result = new int[k];
        for (int i = k - 1; i >= 0; i--) {
            result[i] = minHeap.poll();
        }

        return result;
    }
}
```

---

## Complexity Analysis

**Time Complexity:**
- Bucket Sort: **O(n)** — counting frequencies is O(n), building buckets is O(d) ≤ O(n) where `d` is the number of distinct elements, and scanning buckets visits each element at most once, O(n) total.
- Min-Heap: **O(n log k)** — counting is O(n); each of the `d` distinct elements does an O(log k) heap operation.
- Brute-force sort: O(n log n) for counting + full sort, which fails the follow-up requirement.

**Space Complexity:** O(n)
- The frequency map stores up to `n` distinct entries.
- Bucket Sort: buckets collectively hold at most `n` elements (one slot per original array element, redistributed across frequency buckets), plus the `n+1`-sized bucket array itself.
- Min-Heap: heap holds at most `k` elements, but the frequency map dominates space at O(n).

---

## Additional Notes

- **Edge Cases:**
  - `k` equals the number of distinct elements — return all distinct elements.
  - All elements identical — one bucket holds everything; the frequency equals `n`.
  - All elements distinct (`k <= n`, every frequency is 1) — all elements live in `buckets[1]`; any `k` of them technically tie, but the problem guarantees a unique answer, so this scenario wouldn't appear in valid test cases requiring a strict order.
  - `k = 1` — return just the single most frequent element.

- **Common Mistakes:**
  - Sorting all distinct elements by frequency (O(n log n) or O(d log d)) when the follow-up explicitly asks for better than O(n log n) — bucket sort or a size-bounded heap is required for full credit.
  - Off-by-one when sizing the bucket array — frequencies range from `1` to `n`, so the array needs size `n + 1` to allow indexing up to `n`.
  - Using a **max-heap** with all `d` elements instead of a **min-heap capped at size k** — a max-heap of all elements costs O(n log n) to build and doesn't save time over sorting; the min-heap trick only pays off when its size is bounded to `k`.
  - Forgetting to stop early once `k` elements have been collected in the bucket-sort walk, which wastes time scanning remaining buckets unnecessarily (a minor inefficiency, not a correctness bug, but worth avoiding).

- **Visualization (Bucket Sort):**
  ```
  nums = [1,1,1,2,2,3], k = 2, n = 6

  freq = {1:3, 2:2, 3:1}

  buckets (index = frequency):
    buckets[0] = []
    buckets[1] = [3]
    buckets[2] = [2]
    buckets[3] = [1]
    buckets[4..6] = []

  Scan from i=6 down to i=1:
    i=6,5,4: empty
    i=3: buckets[3] = [1]  -> result = [1]
    i=2: buckets[2] = [2]  -> result = [1,2]  (size == k, stop)

  Output: [1, 2]
  ```

- **Alternative Approaches:**
  - **Quickselect (O(n) average, O(n²) worst case):** Partition distinct (value, frequency) pairs around a pivot frequency, similar to finding the kth largest element, recursively narrowing down to the top k. Average O(n) but with worse worst-case behavior than bucket sort, and more complex to implement correctly.
  - **TreeMap (sorted map) by frequency:** Could maintain frequencies in a `TreeMap<Integer, List<Integer>>` for ordered traversal, but this incurs O(log n) per insertion, no better than the heap approach.

- **Similar Problems:**
  - Sort Characters By Frequency
  - Kth Largest Element in an Array
  - Top K Frequent Words
  - K Closest Points to Origin

- **Follow-up:**
  - What if the data was a continuous stream and you needed the top k at any point in time? A min-heap of size k (updated incrementally) is well-suited for streaming since bucket sort requires knowing all frequencies upfront.
  - What if ties needed a secondary tiebreak (e.g., smaller value first)? Adjust the heap's comparator or the bucket-scanning order accordingly.
