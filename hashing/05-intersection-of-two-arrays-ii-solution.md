# Intersection of Two Arrays II

## Problem Description

Given two integer arrays `nums1` and `nums2`, return an array of their **intersection**. Each element in the result must appear as many times as it shows in **both** arrays (i.e., matching the minimum frequency present in each array), and you may return the result in **any order**.

**Constraints:**
- 1 <= nums1.length, nums2.length <= 1000
- 0 <= nums1[i], nums2[i] <= 1000

**Follow-up (as posed by LeetCode):**
- What if the given array is already sorted? How would you optimize your algorithm?
- What if `nums1`'s size is small compared to `nums2`'s size? Which algorithm is better?
- What if elements of `nums2` are stored on disk, and the memory is limited such that you cannot load all elements into memory at once?

---

## Examples

### Example 1:
```
Input: nums1 = [1,2,2,1], nums2 = [2,2]
Output: [2,2]
Explanation: 2 appears twice in nums1 and twice in nums2, so it appears twice in the result (min(2,2) = 2)
```

### Example 2:
```
Input: nums1 = [4,9,5], nums2 = [9,4,9,8,4]
Output: [4,9]
Explanation: 9 appears once in nums1 and twice in nums2 -> min(1,2) = 1 occurrence
            4 appears once in nums1 and twice in nums2 -> min(1,2) = 1 occurrence
            [9,4] is also accepted since order does not matter
```

### Example 3:
```
Input: nums1 = [1,1,1], nums2 = [1]
Output: [1]
Explanation: 1 appears three times in nums1 but only once in nums2, so min(3,1) = 1 occurrence is included
```

---

## Approach/Intuition

This is a variation of "Intersection of Two Arrays," but here **duplicates matter** — if a value appears twice in both arrays, it should appear twice in the result, not once.

**Key Insight:** A plain `HashSet` (which only tracks presence/absence) is no longer enough, because it can't tell us *how many* times a value has already been "used up" in the intersection. We need a `HashMap<Integer, Integer>` that tracks the **remaining count** of each value from `nums1`.

**Strategy:**
1. Count the frequency of every value in `nums1` using a `HashMap<Integer, Integer>`.
2. Walk through `nums2`. For each value:
   - If it exists in the map with a count greater than zero, it's a match — add it to the result and **decrement** its count in the map (so it can't be "reused" more times than it actually appeared in `nums1`).
   - If its count is zero or it's not in the map, skip it.
3. Since we don't know the final result size in advance, collect matches into a resizable structure (e.g., an `ArrayList<Integer>` or a temporary array sized to `min(nums1.length, nums2.length)`), then convert to `int[]` at the end.

**Why decrementing matters:** Without decrementing, a value like `1` appearing three times in `nums1` but only once in `nums2` could incorrectly be counted multiple times if `nums2` also happened to have repeats we're not tracking correctly. Decrementing ensures each occurrence in `nums1` can only be "matched" once.

---

## Algorithm Steps

1. Create a `HashMap<Integer, Integer>` called `countMap`.
2. Iterate over `nums1`, incrementing `countMap.get(num)` (or initializing to 1) for each value — this records how many times each value appears in `nums1`.
3. Create a result container (e.g., an `int[]` of size `Math.min(nums1.length, nums2.length)`, plus an index counter, or an `ArrayList<Integer>`).
4. Iterate over `nums2`:
   - If `countMap` contains the current value with a count `> 0`:
     - Add the value to the result.
     - Decrement its count in `countMap` by 1.
5. Trim/convert the result to the correct-sized `int[]` and return it.

---

## Java Solution

**Optimal: HashMap with Frequency Counting**
```java
class Solution {
    public int[] intersect(int[] nums1, int[] nums2) {
        // Count occurrences of each value in nums1
        Map<Integer, Integer> countMap = new HashMap<>();
        for (int num : nums1) {
            countMap.put(num, countMap.getOrDefault(num, 0) + 1);
        }

        // Result can have at most min(nums1.length, nums2.length) elements
        int[] result = new int[Math.min(nums1.length, nums2.length)];
        int resultIndex = 0;

        for (int num : nums2) {
            Integer remaining = countMap.get(num);
            if (remaining != null && remaining > 0) {
                result[resultIndex++] = num;
                countMap.put(num, remaining - 1);  // "use up" one occurrence
            }
        }

        // Trim the array to the actual number of matches found
        return Arrays.copyOf(result, resultIndex);
    }
}
```

**Alternative: Sorting + Two Pointers**
```java
class Solution {
    public int[] intersect(int[] nums1, int[] nums2) {
        Arrays.sort(nums1);
        Arrays.sort(nums2);

        int[] result = new int[Math.min(nums1.length, nums2.length)];
        int i = 0, j = 0, k = 0;

        while (i < nums1.length && j < nums2.length) {
            if (nums1[i] == nums2[j]) {
                result[k++] = nums1[i];
                i++;
                j++;
            } else if (nums1[i] < nums2[j]) {
                i++;
            } else {
                j++;
            }
        }

        return Arrays.copyOf(result, k);
    }
}
```

---

## Complexity Analysis

**Time Complexity:**
- HashMap approach: O(n + m), where `n = nums1.length` and `m = nums2.length` — one pass to build the frequency map, one pass to check/decrement against `nums2`.
- Sorting approach: O(n log n + m log m) due to sorting both arrays, followed by an O(n + m) two-pointer scan.

**Space Complexity:**
- HashMap approach: O(min(n, m)) — the map stores at most `n` distinct keys, but practically bounded by the smaller array if built from it; the result array is at most `min(n, m)` in size.
- Sorting approach: O(min(n, m)) for the result array (ignoring in-place sort space, or O(n + m) if the input arrays can't be mutated and must be copied first).

---

## Additional Notes

- **Edge Cases:**
  - Duplicate values with different frequencies in each array (e.g., `nums1 = [1,1,1]`, `nums2 = [1]` → result `[1]`, not `[1,1,1]`).
  - No overlap at all — return an empty array.
  - One array is much smaller than the other — build the frequency map from the *smaller* array for better space efficiency (optimization for the "what if nums1 is small" follow-up).
  - Arrays already sorted — the two-pointer approach avoids extra space for a map entirely.

- **Common Mistakes:**
  - Reusing the plain-HashSet approach from "Intersection of Two Arrays I" — this loses duplicate counts and gives the wrong answer for this problem.
  - Forgetting to decrement the count after a match, which would let a value be matched more times than it actually appears in `nums1`.
  - Not trimming the result array to the actual number of matches, leaving trailing zeros in the returned array.
  - Building the frequency map from the larger array instead of the smaller one when memory is a concern (relevant to the official follow-up questions).

- **Alternative Approaches:**
  - **Sorting + Two Pointers:** Sort both arrays, then advance pointers together, collecting exact matches — naturally handles duplicate counts without an explicit frequency map. Better than hashing when memory is constrained or arrays are already sorted (per the problem's own follow-up).
  - **External sorting / chunked processing:** For the disk-based follow-up (`nums2` too large for memory), sort `nums1` in memory, then stream `nums2` from disk in chunks, binary-searching or merging against the sorted, in-memory `nums1` (or a HashMap of counts if `nums1` fits in memory but `nums2` doesn't).

- **Similar Problems:**
  - Intersection of Two Arrays (unique elements only, no duplicate counting)
  - Union of Two Arrays
  - Find Common Characters
  - Two Sum

- **Follow-up:** (directly from the original problem statement)
  - **If the arrays are already sorted:** Use the two-pointer approach — it avoids the extra space of a HashMap entirely and runs in O(n + m) after the (already-done) sort.
  - **If `nums1`'s size is small compared to `nums2`'s:** Build the HashMap from the smaller array (`nums1`) to minimize memory usage, then stream through `nums2` (which could even come from an iterator/stream rather than a fully-loaded array).
  - **If `nums2` is stored on disk and can't fit in memory:** Load `nums1` into an in-memory HashMap of counts (assuming it fits), then read `nums2` from disk in manageable chunks, checking/decrementing against the in-memory map as each chunk streams in — never needing all of `nums2` in memory at once.
