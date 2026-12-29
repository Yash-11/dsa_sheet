# Intersection of Two Arrays

## Problem Description

Given two integer arrays `nums1` and `nums2`, return an array of their **intersection**. Each element in the result must be **unique**, and you may return the result in **any order**.

**Constraints:**
- 1 <= nums1.length, nums2.length <= 1000
- 0 <= nums1[i], nums2[i] <= 1000

---

## Examples

### Example 1:
```
Input: nums1 = [1,2,2,1], nums2 = [2,2]
Output: [2]
Explanation: 2 appears in both arrays, and the result must contain unique values, so [2] is returned (not [2,2])
```

### Example 2:
```
Input: nums1 = [4,9,5], nums2 = [9,4,9,8,4]
Output: [9,4]
Explanation: 9 and 4 appear in both arrays. Order does not matter, so [4,9] is also accepted
```

### Example 3:
```
Input: nums1 = [1,2,3], nums2 = [4,5,6]
Output: []
Explanation: No elements are shared between the two arrays, so the intersection is empty
```

---

## Approach/Intuition

We need to find which values appear in **both** arrays, but the result should contain each such value only **once**, regardless of how many times it repeats in either input.

**Key Insight:** A `HashSet` is perfect here because it naturally enforces uniqueness *and* gives O(1) average-time membership testing. If we put all of `nums1`'s values into a set, then checking "does this value from `nums2` also appear in `nums1`?" becomes a simple, fast lookup instead of an O(n) linear scan.

**Strategy:**
1. Load every value of `nums1` into a `HashSet` (this automatically deduplicates `nums1`'s own values too).
2. Walk through `nums2`, and for each value, check whether it exists in that set.
3. If it does, add it to a **result set** (again, a `HashSet`, to avoid adding the same matching value more than once even if `nums2` has duplicates of it).
4. Convert the result set to an array to return.

**Why not sort and two-pointer?** Sorting both arrays and using two pointers also works (and uses less extra space in some formulations), but the hashing approach is simpler to reason about, avoids mutating/copying for sorting, and is the standard "hashing" pattern for this problem category.

---

## Algorithm Steps

1. Create a `HashSet<Integer>` called `set1` and add every element of `nums1` to it.
2. Create an empty `HashSet<Integer>` called `resultSet`.
3. Iterate over each `num` in `nums2`:
   - If `set1.contains(num)` is true, add `num` to `resultSet`.
4. Convert `resultSet` into an `int[]` array and return it.

---

## Java Solution

**Optimal: HashSet**
```java
class Solution {
    public int[] intersection(int[] nums1, int[] nums2) {
        // Store all unique values from nums1 for O(1) lookup
        Set<Integer> set1 = new HashSet<>();
        for (int num : nums1) {
            set1.add(num);
        }

        // Collect matches in a set to avoid duplicate entries in the result
        Set<Integer> resultSet = new HashSet<>();
        for (int num : nums2) {
            if (set1.contains(num)) {
                resultSet.add(num);
            }
        }

        // Convert the result set back into an int[] array
        int[] result = new int[resultSet.size()];
        int index = 0;
        for (int num : resultSet) {
            result[index++] = num;
        }

        return result;
    }
}
```

**Alternative: Sorting + Two Pointers**
```java
class Solution {
    public int[] intersection(int[] nums1, int[] nums2) {
        Arrays.sort(nums1);
        Arrays.sort(nums2);

        Set<Integer> resultSet = new HashSet<>();
        int i = 0, j = 0;

        while (i < nums1.length && j < nums2.length) {
            if (nums1[i] == nums2[j]) {
                resultSet.add(nums1[i]);
                i++;
                j++;
            } else if (nums1[i] < nums2[j]) {
                i++;
            } else {
                j++;
            }
        }

        int[] result = new int[resultSet.size()];
        int index = 0;
        for (int num : resultSet) {
            result[index++] = num;
        }
        return result;
    }
}
```

---

## Complexity Analysis

**Time Complexity:**
- HashSet approach: O(n + m), where `n = nums1.length` and `m = nums2.length` — one pass to build `set1`, one pass to check `nums2` against it.
- Sorting approach: O(n log n + m log m) due to sorting both arrays, followed by an O(n + m) merge-style scan.

**Space Complexity:**
- HashSet approach: O(n + m) — `set1` can hold up to `n` unique elements, and `resultSet` can hold up to `min(n, m)` elements.
- Sorting approach: O(min(n, m)) for the result set (ignoring the space used by the sort itself, which may be O(log n) to O(n) depending on the algorithm).

---

## Additional Notes

- **Edge Cases:**
  - No overlap between the two arrays — return an empty array.
  - One array is a subset of the other.
  - Arrays with many internal duplicates (e.g., `nums1 = [1,1,1,1]`) — the HashSet naturally collapses these to unique values.
  - Arrays of very different sizes — for best performance, build the set from the *smaller* array to minimize memory usage (a micro-optimization).

- **Common Mistakes:**
  - Using a `List<Integer>` and calling `.contains()` in a loop instead of a `HashSet`, which degrades lookups from O(1) to O(n).
  - Forgetting that the result must contain **unique** values — directly collecting into a `List` without deduplication would produce `[2,2]` instead of `[2]` for arrays like `[1,2,2,1]` and `[2,2]`.
  - Manually converting `Set<Integer>` to `int[]` incorrectly (e.g., trying to use `toArray()` directly, which returns `Object[]` or `Integer[]`, not `int[]` — needs an explicit loop or stream mapping).
  - Not considering which array to build the set from — building it from the larger array wastes memory unnecessarily.

- **Alternative Approaches:**
  - **Sorting + Two Pointers:** Sort both arrays, then advance two pointers, adding matches to a result set. Uses less "extra" hashing space at the cost of O(n log n) time instead of O(n).
  - **Sorting + Binary Search:** Sort one array, then binary-search for each element of the other array in it — O((n + m) log n).
  - **Frequency counting (for the follow-up "Intersection II"):** Not needed here since duplicates in the result aren't wanted, but relevant for the related problem below.

- **Similar Problems:**
  - Intersection of Two Arrays II (duplicates are allowed in the result, matching frequency)
  - Union of Two Arrays
  - Two Sum
  - Contains Duplicate

- **Follow-up:**
  - What if the result should include duplicates matching the minimum frequency in both arrays? (See Intersection of Two Arrays II.)
  - What if `nums1`'s size is small compared to `nums2`'s, and `nums2` is stored on disk / can't fit in memory? (Sort-and-merge or external sorting strategies become more relevant.)
  - What if the arrays are already sorted? (Two-pointer approach becomes more attractive, avoiding hashing overhead entirely.)
