# Allocate Minimum Number of Pages (Book Allocation Problem)

## Problem Description

Given an array `pages` where `pages[i]` represents the number of pages in the `i`-th book, and an integer `m` representing the number of students, allocate all books to `m` students such that:
- Each student gets at least one book.
- Books allocated to a student must be **contiguous**.
- The allocation should minimize the **maximum** number of pages assigned to any student.

Return this minimized maximum. If `m > pages.length`, allocation is not possible (return `-1`).

**Constraints:**
- 1 <= pages.length <= 10^5
- 1 <= pages[i] <= 10^9
- 1 <= m <= pages.length

---

## Examples

### Example 1:
```
Input: pages = [12,34,67,90], m = 2
Output: 113
Explanation: Split as [12,34,67] (113 pages) and [90] (90 pages); max is 113, the smallest possible max.
```

### Example 2:
```
Input: pages = [25,46,28,49,24], m = 4
Output: 71
```

---

## Approach/Intuition

- If `m > pages.length`, it's impossible (not enough books for each student to get at least one) — return `-1`.
- The minimum possible answer is `max(pages)` (a student must at least handle the biggest single book), and the maximum possible answer is `sum(pages)` (one student takes everything).
- As the "maximum pages per student" bound increases, the number of students needed to cover all books (while respecting that bound) decreases — this monotonicity allows binary search.
- **Feasibility check** for a candidate `maxPages`: greedily assign books to the current student until adding the next book would exceed `maxPages`, then move to a new student. Count students needed; feasible if `<= m`.
- Binary search the smallest `maxPages` for which the feasibility check passes.

**Key Insight:** This is the same binary-search-on-answer pattern as "Capacity to Ship Packages Within D Days" — both minimize a maximum load subject to a count constraint (days / students), using an identical greedy feasibility check structure.

---

## Algorithm Steps

1. If `m > pages.length`, return `-1`.
2. Set `low = max(pages)`, `high = sum(pages)`.
3. While `low < high`:
   - `mid = low + (high - low) / 2`.
   - If `studentsNeeded(pages, mid) <= m`, `high = mid` (try a smaller max).
   - Else, `low = mid + 1`.
4. Return `low`.

`studentsNeeded(pages, maxPages)`:
1. `students = 1`, `currentSum = 0`.
2. For each book: if `currentSum + pages[i] > maxPages`, increment `students` and reset `currentSum = 0`; add `pages[i]` to `currentSum`.
3. Return `students`.

---

## Java Solution

```java
class Solution {
    public int findPages(int[] pages, int m) {
        int n = pages.length;
        if (m > n) {
            return -1; // not enough books for every student
        }

        int low = 0, high = 0;
        for (int p : pages) {
            low = Math.max(low, p); // must accommodate the largest single book
            high += p;              // upper bound: one student takes all books
        }

        while (low < high) {
            int mid = low + (high - low) / 2;

            if (studentsNeeded(pages, mid) <= m) {
                high = mid; // this max works, try smaller
            } else {
                low = mid + 1;
            }
        }

        return low;
    }

    private int studentsNeeded(int[] pages, int maxPages) {
        int students = 1;
        int currentSum = 0;

        for (int p : pages) {
            if (currentSum + p > maxPages) {
                students++;
                currentSum = 0;
            }
            currentSum += p;
        }

        return students;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n log(sum(pages) - max(pages)))
- Binary search over the page-count range, with an O(n) feasibility check per candidate.

**Space Complexity:** O(1)
- Only a constant number of variables are used.

---

## Additional Notes

- **Edge Cases:**
  - `m == pages.length` → each student gets exactly one book, answer is `max(pages)`.
  - `m == 1` → one student gets all books, answer is `sum(pages)`.
  - `m > pages.length` → return `-1`.

- **Common Mistakes:**
  - Forgetting the `m > pages.length` impossibility check.
  - Confusing this problem with "Painter's Partition," which is structurally identical (pages ↔ boards/time, students ↔ painters).

- **Alternative Approaches:**
  - Dynamic Programming: `dp[i][j]` = minimum possible maximum when allocating the first `i` books to `j` students — O(n² * m) time, much slower than binary search for large inputs.
