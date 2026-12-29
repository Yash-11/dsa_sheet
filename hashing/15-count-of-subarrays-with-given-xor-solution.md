# Count of Subarrays with Given XOR

## Problem Description

Given an array of integers `nums` and an integer `k`, find the **total number of contiguous subarrays** whose elements, when XORed together, equal `k`.

**Constraints:**
- 1 <= nums.length <= 10^5
- 0 <= nums[i] <= 10^9
- 0 <= k <= 10^9

---

## Examples

### Example 1:
```
Input: nums = [4, 2, 2, 6, 4], k = 6
Output: 4
Explanation: The subarrays with XOR equal to 6 are:
[4,2] (4^2=6), [2,2,6] (2^2^6=6), [6] (6=6), and [4,2,2,6,4] (4^2^2^6^4=6).
So there are 4 subarrays with XOR equal to 6.
```

### Example 2:
```
Input: nums = [5, 6, 7, 8, 9], k = 5
Output: 2
Explanation: The subarrays with XOR 5 are [5] and [5,6,7,8,9] -> 5^6^7^8^9 = 5.
```

### Example 3:
```
Input: nums = [1, 1, 1], k = 1
Output: 4
Explanation: [1] (index 0), [1] (index 1), [1] (index 2) each individually XOR to 1,
and the full subarray [1,1,1] also XORs to 1 (1^1^1=1). Note [1,1] XORs to 0, so it
does not count. Total: 4 subarrays with XOR equal to 1.
```

---

## Approach/Intuition

**Brute Force (O(n²)):** For every pair of start and end indices, maintain a running XOR as the end index advances, checking whether it equals `k`. This avoids recomputing from scratch but is still quadratic.

**Key Insight — Prefix XOR:** Let `prefixXor[i]` be the XOR of all elements from `nums[0]` to `nums[i]` (inclusive). The XOR of the subarray `(i, j]` (from index `i+1` to `j`) is `prefixXor[j] XOR prefixXor[i]` — this works because XOR is its own inverse (`a XOR a = 0`), so XORing out the prefix up to `i` cancels those elements, leaving only the elements from `i+1` to `j`.

We want this subarray XOR to equal `k`:
```
prefixXor[j] XOR prefixXor[i] = k
  =>  prefixXor[i] = prefixXor[j] XOR k     (since XOR is its own inverse: if a^b=c then a=b^c)
```

So at each index `j`, we ask: "how many earlier prefix XOR values equal `prefixXor[j] XOR k`?" Every such earlier index marks the start of a valid subarray ending at `j`.

**Why hashing works here — this is the counting variant of "Subarray Sum Equals K":**
- Unlike the "longest subarray" problems (13, 14) where we only cared about the *first* occurrence of a prefix value (to maximize length), here we want to **count all subarrays**, so we need the *frequency* of each prefix XOR value seen so far, not just its first index.
- A `HashMap<Integer, Integer>` mapping `prefixXor value -> count of times seen` gives O(1) average lookup, letting us add `count(prefixXor[j] XOR k)` to our running total at each step.
- This mirrors "Subarray Sum Equals K" exactly, but with XOR replacing addition/subtraction, and `frequency map` replacing `first-index map`.

**Strategy:**
1. Maintain a running `prefixXor` and a map `freq` (prefix XOR value → number of times it has occurred).
2. At each index `j`, look up `freq.get(prefixXor XOR k)` and add it to the answer (this counts every earlier prefix that, when XORed with the current prefix, gives exactly `k`).
3. Increment `freq[prefixXor]` by 1 (record this occurrence for future indices to use).
4. Seed `freq` with `{0 -> 1}` to correctly count subarrays starting at index 0 (an empty prefix has XOR 0, occurring "once" before the array starts).

---

## Algorithm Steps

1. Create a `HashMap<Integer, Integer>` called `freq`.
2. Seed it with `freq.put(0, 1)` — an empty prefix (before index 0) has XOR value 0, and it has occurred once.
3. Initialize `prefixXor = 0` and `count = 0`.
4. For each index `j` from `0` to `n - 1`:
   - `prefixXor ^= nums[j]`.
   - Compute `need = prefixXor ^ k`.
   - `count += freq.getOrDefault(need, 0)` — every earlier occurrence of `need` marks a valid subarray ending at `j`.
   - Increment `freq.put(prefixXor, freq.getOrDefault(prefixXor, 0) + 1)`.
5. Return `count`.

---

## Java Solution

**Optimal: Prefix XOR + HashMap of Frequencies**
```java
class Solution {
    public int subarraysWithXorK(int[] nums, int k) {
        // Maps a prefix XOR value -> number of times it has occurred so far.
        // Seed with XOR value 0 occurring once (the empty prefix, before the array starts),
        // so subarrays starting at index 0 are counted correctly.
        Map<Integer, Integer> freq = new HashMap<>();
        freq.put(0, 1);

        int prefixXor = 0;
        int count = 0;

        for (int j = 0; j < nums.length; j++) {
            prefixXor ^= nums[j];

            // We want prefixXor[j] ^ prefixXor[i] == k  =>  prefixXor[i] == prefixXor[j] ^ k
            int need = prefixXor ^ k;

            // Every earlier index with this prefix XOR value forms a valid subarray ending at j
            count += freq.getOrDefault(need, 0);

            // Record this prefix XOR occurrence for future indices
            freq.put(prefixXor, freq.getOrDefault(prefixXor, 0) + 1);
        }

        return count;
    }
}
```

**Brute Force: Running XOR per Start Index, O(n²)**
```java
class Solution {
    public int subarraysWithXorK(int[] nums, int k) {
        int n = nums.length;
        int count = 0;

        for (int i = 0; i < n; i++) {
            int xorSoFar = 0;
            for (int j = i; j < n; j++) {
                xorSoFar ^= nums[j];
                if (xorSoFar == k) {
                    count++;
                }
            }
        }

        return count;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Optimal: A single pass through the array; each `getOrDefault`/`put` on the HashMap is O(1) on average.
- Brute force (for comparison): O(n²) due to the nested loop recomputing running XOR for every start index.

**Space Complexity:** O(n)
- The HashMap can store up to `n + 1` distinct prefix XOR values in the worst case.

---

## Additional Notes

- **Edge Cases:**
  - `k = 0` — counts subarrays whose XOR is 0 (i.e., subarrays where prefix XOR repeats); the seeded `{0 -> 1}` entry is essential here too.
  - All elements equal and `k` equals that value — many single-element matches (see Example 3).
  - Array with a single element equal to `k` — answer is `1`.
  - No subarray achieves XOR `k` — answer is `0`.

- **Common Mistakes:**
  - Confusing this with the "first occurrence" pattern used for longest-subarray problems — here we need **frequency counts**, not first indices, because every earlier occurrence of the needed prefix XOR contributes a separate valid subarray.
  - Forgetting to seed `freq` with `{0 -> 1}`, which undercounts subarrays that start at index 0.
  - Incrementing `freq[prefixXor]` *before* querying `freq[prefixXor ^ k]` at the same step — this can incorrectly let the current index pair with itself (the same bug pattern as Two Sum: always check before inserting).
  - Using subtraction logic (as in the sum version) instead of the correct XOR inverse relationship (`a ^ b = c  <=>  a = b ^ c`).

- **Visualization:**
  ```
  nums = [4, 2, 2, 6, 4], k = 6

  index:        -1   0   1   2   3   4
  prefixXor:      0   4   6   4   2   6

  freq starts: {0:1}

  j=0: prefixXor=4, need=4^6=2, freq[2]=0 -> count+=0; freq={0:1,4:1}
  j=1: prefixXor=6, need=6^6=0, freq[0]=1 -> count+=1 (total=1); freq={0:1,4:1,6:1}
  j=2: prefixXor=4, need=4^6=2, freq[2]=0 -> count+=0; freq={0:1,4:2,6:1}
  j=3: prefixXor=2, need=2^6=4, freq[4]=2 -> count+=2 (total=3); freq={0:1,4:2,6:1,2:1}
  j=4: prefixXor=6, need=6^6=0, freq[0]=1 -> count+=1 (total=4); freq={...,6:2}

  Final count = 4, matching Example 1.
  ```

- **Alternative Approaches:**
  - **Brute force with running XOR** — O(n²), useful only for validating correctness on tiny inputs.
  - **Trie of binary representations** — can be used for related "maximum XOR subarray" style problems, but is unnecessary overhead here since HashMap frequency counting is already optimal.

- **Similar Problems:**
  - Subarray Sum Equals K (the addition/subtraction analogue of this exact pattern)
  - Contiguous Array (a special "first-occurrence" case of prefix technique with a +1/-1 transform)
  - Maximum XOR of Two Numbers in an Array
  - Count Triplets that Can Form Two Arrays of Equal XOR

- **Follow-up:**
  - What if you needed the *longest* subarray with XOR `k` instead of the count? Switch from a frequency map to a first-occurrence map (same shift as problems 13/14 vs. this one).
  - What if `nums` could be very large and you needed to support online queries (insert elements, query counts) efficiently? Would need to think about incremental updates to the frequency map, which remains O(1) amortized per insertion.
