# Sort Colors

## Problem Description

Given an array `nums` with `n` objects colored red, white, or blue, sort them **in-place** so that objects of the same color are adjacent, with the colors in the order red, white, and blue.

We will use the integers `0`, `1`, and `2` to represent the color red, white, and blue, respectively.

You must solve this problem without using the library's sort function.

**Constraints:**
- n == nums.length
- 1 <= n <= 300
- nums[i] is either 0, 1, or 2

---

## Examples

### Example 1:
```
Input: nums = [2,0,2,1,1,0]
Output: [0,0,1,1,2,2]
Explanation: After sorting, all 0s come first, then all 1s, then all 2s
```

### Example 2:
```
Input: nums = [2,0,1]
Output: [0,1,2]
Explanation: The array has one of each color, sorted order is 0,1,2
```

### Example 3:
```
Input: nums = [0]
Output: [0]
Explanation: Single element array is already sorted
```

---

## Approach/Intuition

This is the classic **Dutch National Flag problem**, proposed by Edsger Dijkstra. Since there are only three distinct values (0, 1, 2), we don't need a general-purpose sorting algorithm — we can partition the array into three regions in a **single pass** using three pointers.

**Key Insight:** Maintain three regions in the array as we scan:
- `[0, low)` → all 0s (red), already placed
- `[low, mid)` → all 1s (white), already placed
- `[mid, high]` → unknown, not yet processed
- `(high, n-1]` → all 2s (blue), already placed

We scan with `mid` and decide where each element belongs, swapping it into the correct region and shrinking the "unknown" window until `mid` crosses `high`.

**Why two pointers/three pointers works here:** Because there are only 3 possible values, we can classify and place each element in O(1) work per element instead of comparison-based sorting, giving O(n) time with a single pass — better than the O(n log n) a generic sort would give.

---

## Algorithm Steps

1. Initialize three pointers: `low = 0`, `mid = 0`, `high = n - 1`
2. While `mid <= high`:
   - If `nums[mid] == 0`: swap `nums[low]` and `nums[mid]`, then increment both `low` and `mid` (the swapped-in element at `low` is already known to be correctly placed relative to `mid`, and the element now at `mid` was previously at `low`, which is always 0 or 1, safe to advance both)
   - If `nums[mid] == 1`: it's already in the correct middle region, just increment `mid`
   - If `nums[mid] == 2`: swap `nums[mid]` and `nums[high]`, then decrement `high` only (do **not** increment `mid`, because the element swapped in from `high` hasn't been classified yet)
3. Loop terminates when `mid > high` — the array is now partitioned into 0s, 1s, 2s

---

## Java Solution

**Dutch National Flag - One Pass, Three Pointers**
```java
class Solution {
    public void sortColors(int[] nums) {
        int low = 0;          // boundary: end of the 0s region
        int mid = 0;          // current element being examined
        int high = nums.length - 1;  // boundary: start of the 2s region

        while (mid <= high) {
            if (nums[mid] == 0) {
                // Current element is red -> swap into the low region
                swap(nums, low, mid);
                low++;
                mid++;  // safe to advance: nums[low] before swap was 0 or 1
            } else if (nums[mid] == 1) {
                // Current element is already in place (white region)
                mid++;
            } else { // nums[mid] == 2
                // Current element is blue -> swap into the high region
                swap(nums, mid, high);
                high--;
                // Do NOT increment mid here: the swapped-in value is unexamined
            }
        }
    }

    private void swap(int[] nums, int i, int j) {
        int temp = nums[i];
        nums[i] = nums[j];
        nums[j] = temp;
    }
}
```

**Alternative: Counting Sort (Two Pass)**
```java
class Solution {
    public void sortColors(int[] nums) {
        // Pass 1: count occurrences of each color
        int[] count = new int[3];
        for (int num : nums) {
            count[num]++;
        }

        // Pass 2: overwrite the array using the counts
        int index = 0;
        for (int color = 0; color < 3; color++) {
            for (int i = 0; i < count[color]; i++) {
                nums[index++] = color;
            }
        }
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Dutch National Flag: single pass, each index is visited a bounded number of times (`mid` always advances or the window shrinks from `high`)
- Counting sort: two passes over the array, still O(n)

**Space Complexity:** O(1)
- Dutch National Flag sorts in-place using only three integer pointers
- Counting sort uses O(1) extra space (a fixed-size count array of size 3)

---

## Additional Notes

- **Edge Cases:**
  - Array with a single element
  - Array already sorted
  - Array with only one distinct color (all 0s, all 1s, or all 2s)
  - Array sorted in reverse order (all 2s before 0s)

- **Common Mistakes:**
  - Incrementing `mid` after swapping with `high` — the swapped-in element hasn't been classified yet and must be re-examined
  - Using `mid < high` instead of `mid <= high` as the loop condition, which can skip processing the last element
  - Forgetting that when swapping `low` and `mid`, it's always safe to advance both pointers (because everything between `low` and `mid` before the swap can only be 1s, so the value moved to `mid` is never a 2)
  - Trying to use a comparison-based sort (technically works but misses the point of the problem — it should be solved in one pass without library sort)

- **Visualization:**
  ```
  nums = [2, 0, 2, 1, 1, 0]
           low=0
           mid=0
                              high=5

  mid=0: nums[0]=2 -> swap(0,5) -> [0,0,2,1,1,2], high=4
  mid=0: nums[0]=0 -> swap(0,0) -> [0,0,2,1,1,2], low=1, mid=1
  mid=1: nums[1]=0 -> swap(1,1) -> [0,0,2,1,1,2], low=2, mid=2
  mid=2: nums[2]=2 -> swap(2,4) -> [0,0,1,1,2,2], high=3
  mid=2: nums[2]=1 -> mid=3
  mid=3: nums[3]=1 -> mid=4
  mid=4 > high=3 -> stop

  Result: [0,0,1,1,2,2]
  ```

- **Alternative Approaches:**
  - Counting sort (two-pass): simpler to reason about but requires two passes
  - Generic comparison sort (`Arrays.sort`): O(n log n), disallowed by the problem statement and unnecessary given only 3 distinct values

- **Similar Problems:**
  - Move Zeroes
  - Partition Array According to Given Pivot
  - Segregate 0s and 1s (two-color variant)
  - Wiggle Sort

- **Follow-up:**
  - Could you generalize your algorithm to sort an array with `k` distinct values? (Extend to a generalized "k-way" partitioning, often via counting sort for larger `k`)
