# 4Sum II

## Problem Description

Given four integer arrays `nums1`, `nums2`, `nums3`, and `nums4`, all of the same length `n`, return the number of tuples `(i, j, k, l)` such that:

```
nums1[i] + nums2[j] + nums3[k] + nums4[l] == 0
```

The indices `i`, `j`, `k`, `l` are chosen independently from each array (each ranges over `0` to `n - 1`) — they do **not** need to be distinct across arrays, and the four arrays are separate collections (not one combined array).

**Constraints:**
- n == nums1.length == nums2.length == nums3.length == nums4.length
- 1 <= n <= 200
- -2^28 <= nums1[i], nums2[i], nums3[i], nums4[i] <= 2^28

---

## Examples

### Example 1:
```
Input: nums1 = [1,2], nums2 = [-2,-1], nums3 = [-1,2], nums4 = [0,2]
Output: 2
Explanation: The two tuples are:
1. (0, 0, 0, 1) -> nums1[0] + nums2[0] + nums3[0] + nums4[1] = 1 + (-2) + (-1) + 2 = 0
2. (1, 1, 0, 0) -> nums1[1] + nums2[1] + nums3[0] + nums4[0] = 2 + (-1) + (-1) + 0 = 0
```

### Example 2:
```
Input: nums1 = [0], nums2 = [0], nums3 = [0], nums4 = [0]
Output: 1
Explanation: The only tuple is (0,0,0,0): 0+0+0+0 = 0.
```

---

## Approach/Intuition

**Brute Force (O(n⁴)):** Use four nested loops, one over each array, and check whether the four chosen elements sum to zero. With `n` up to 200, `n⁴ = 1.6` billion — far too slow.

**Improve to O(n³):** Fix `i`, `j`, `k` with three nested loops, then binary search (or use a set) for the required `nums4[l] = -(nums1[i] + nums2[j] + nums3[k])`. Still too slow for larger inputs, though workable for very small `n`.

**Key Insight — Split into two halves and meet with a HashMap:** Since we're counting tuples from **four independent arrays** (not one array split into subarrays), we can precompute all pairwise sums from the first two arrays and all pairwise sums from the last two arrays, then match them up:

```
nums1[i] + nums2[j] + nums3[k] + nums4[l] = 0
  =>  (nums1[i] + nums2[j]) = -(nums3[k] + nums4[l])
```

- Compute every possible sum `nums1[i] + nums2[j]` for all `i, j` pairs (there are `n²` of them), and store their **frequencies** in a `HashMap<Integer, Integer>`.
- Then, for every pair `nums3[k] + nums4[l]`, look up how many times `-(nums3[k] + nums4[l])` appeared in the first map, and add that count to the answer.
- This works because each matching pair from the first map combines with each matching pair from the second map to form a valid, distinct tuple — so we simply multiply/accumulate counts instead of enumerating every 4-tuple explicitly.

**Why hashing works here:**
- We need fast frequency lookups: "how many `(i,j)` pairs produced sum `S`?" A `HashMap<Integer, Integer>` (sum → count) gives O(1) average lookup and update.
- This reduces the problem from O(n⁴) brute force to O(n²): compute all `n²` pair-sums for the first two arrays (O(n²)), then for each of the `n²` pair-sums of the last two arrays, do an O(1) average lookup (O(n²)).

**Strategy:**
1. Build a frequency map `sumCount` of all values `nums1[i] + nums2[j]` for every `i, j`.
2. Iterate over every `k, l` pair, compute `target = -(nums3[k] + nums4[l])`, and add `sumCount.getOrDefault(target, 0)` to the running total.

---

## Algorithm Steps

1. Create a `HashMap<Integer, Integer>` called `sumCount`.
2. For each `i` in `nums1` and each `j` in `nums2`:
   - Compute `sum = nums1[i] + nums2[j]`.
   - Increment `sumCount[sum]` by 1 (using `getOrDefault` or `merge`).
3. Initialize `result = 0`.
4. For each `k` in `nums3` and each `l` in `nums4`:
   - Compute `target = -(nums3[k] + nums4[l])`.
   - Add `sumCount.getOrDefault(target, 0)` to `result`.
5. Return `result`.

---

## Java Solution

**Optimal: Split into Pair-Sums + HashMap of Frequencies**
```java
class Solution {
    public int fourSumCount(int[] nums1, int[] nums2, int[] nums3, int[] nums4) {
        int n = nums1.length;

        // Map: (nums1[i] + nums2[j]) -> number of (i, j) pairs producing that sum
        Map<Integer, Integer> sumCount = new HashMap<>();

        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                int sum = nums1[i] + nums2[j];
                sumCount.put(sum, sumCount.getOrDefault(sum, 0) + 1);
            }
        }

        int result = 0;

        // For every pair (k, l), we need nums3[k] + nums4[l] + sum == 0
        // i.e. sum == -(nums3[k] + nums4[l])
        for (int k = 0; k < n; k++) {
            for (int l = 0; l < n; l++) {
                int target = -(nums3[k] + nums4[l]);
                result += sumCount.getOrDefault(target, 0);
            }
        }

        return result;
    }
}
```

**Brute Force: Four Nested Loops, O(n⁴)**
```java
class Solution {
    public int fourSumCount(int[] nums1, int[] nums2, int[] nums3, int[] nums4) {
        int n = nums1.length;
        int result = 0;

        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                for (int k = 0; k < n; k++) {
                    for (int l = 0; l < n; l++) {
                        if (nums1[i] + nums2[j] + nums3[k] + nums4[l] == 0) {
                            result++;
                        }
                    }
                }
            }
        }

        return result;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n²)
- Optimal: Building `sumCount` takes O(n²) (nested loop over `nums1` × `nums2`). The second nested loop over `nums3` × `nums4` also takes O(n²), with O(1) average HashMap lookups. Total: O(n²).
- Brute force (for comparison): O(n⁴), infeasible for `n = 200` (1.6 billion operations).

**Space Complexity:** O(n²)
- In the worst case, all `n²` pairwise sums from `nums1`/`nums2` are distinct, so `sumCount` stores up to `n²` entries.

---

## Additional Notes

- **Edge Cases:**
  - All arrays contain only zeros — every combination is valid; result is `n⁴` conceptually but computed efficiently as `n² * n²` matched via the map.
  - Arrays with large positive/negative values that could overflow `int` when summed — with constraints up to `2^28` in magnitude, four such values can approach `2^30`, which still safely fits in a 32-bit `int` (max ~2.1 × 10^9), so no overflow occurs here, but it's worth checking the bounds for a given problem variant.
  - `n = 1`: only one tuple possible; check if the single combination sums to 0.

- **Common Mistakes:**
  - Attempting a single HashMap approach across all four arrays directly (trying to look up individual elements) instead of first combining pairs — the four arrays are independent, and combining any single array with a 3-way search still leaves an O(n³) component.
  - Forgetting to negate the target sum: we need `sum1_2 == -(sum3_4)`, not `sum1_2 == sum3_4`.
  - Using a `HashSet` instead of a `HashMap` with counts — since multiple `(i,j)` pairs can produce the same sum, we must track *frequency*, not just presence/absence.
  - Confusing this problem with 4Sum (LeetCode 18), which operates on a *single* array and requires finding unique quadruples of indices/values (with duplicate handling and sorting), whereas 4Sum II counts tuples across four separate arrays and index reuse across arrays is fine.

- **Visualization:**
  ```
  nums1=[1,2], nums2=[-2,-1], nums3=[-1,2], nums4=[0,2]

  Pair sums from nums1 x nums2:
    1+(-2)=-1, 1+(-1)=0, 2+(-2)=0, 2+(-1)=1
  sumCount = { -1:1, 0:2, 1:1 }

  Pair sums from nums3 x nums4, looking for -(sum):
    -1+0=-1  -> need sumCount[1]  = 1  -> result += 1
    -1+2=1   -> need sumCount[-1] = 1  -> result += 1
    2+0=2    -> need sumCount[-2] = 0  -> result += 0
    2+2=4    -> need sumCount[-4] = 0  -> result += 0

  Total result = 2, matching Example 1.
  ```

- **Alternative Approaches:**
  - **O(n³) with binary search:** Fix three indices via nested loops, sort the fourth array, and binary search for the needed complement. Simpler to reason about but asymptotically worse than the O(n²) hashmap approach.
  - **Meet in the middle generalizes further:** For a "kSum count across k arrays" variant, you can split into two halves of `k/2` arrays each, recursively enumerate all sums of each half, and match with a hashmap — this is a general technique beyond just 4 arrays.

- **Similar Problems:**
  - Two Sum
  - 3Sum
  - 4Sum
  - Subarray Sum Equals K

- **Follow-up:**
  - What if you needed the actual tuples, not just the count? You'd need to store lists of `(i,j)` index pairs per sum instead of just counts, increasing space usage.
  - What if there were 6 arrays instead of 4? Generalize the meet-in-the-middle split: precompute all sums from the first 3 arrays (O(n³)) into a hashmap, then match against all sums from the last 3 arrays (O(n³)) — better than the O(n⁶) brute force, though the split point should be chosen to balance the two halves.
