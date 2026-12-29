# Assign Cookies

## Problem Description

Assume you are an awesome parent and want to give your children some cookies. But you should give each child at most one cookie.

Each child `i` has a greed factor `g[i]`, which is the minimum size of a cookie that the child will be content with; and each cookie `j` has a size `s[j]`. If `s[j] >= g[i]`, we can assign the cookie `j` to the child `i`, and the child `i` will be content. Your goal is to maximize the number of your content children and output the maximum number.

**Constraints:**
- 1 <= g.length <= 3 * 10^4
- 0 <= s.length <= 3 * 10^4
- 1 <= g[i], s[j] <= 2^31 - 1

---

## Examples

### Example 1:
```
Input: g = [1,2,3], s = [1,1]
Output: 1
Explanation: You have 3 children and 2 cookies. The greed factors of 3 children are 1, 2, 3.
And even though you have 2 cookies, since their size is both 1, you could only make the child whose greed factor is 1 content.
You need to output 1.
```

### Example 2:
```
Input: g = [1,2], s = [1,2,3]
Output: 2
Explanation: You have 2 children and 3 cookies. The greed factors of 2 children are 1, 2.
You have 3 cookies and their sizes are big enough to gratify all of the children.
You need to output 2.
```

### Example 3:
```
Input: g = [10,9,8,7], s = [5,6,7,8]
Output: 2
Explanation: Only the children with greed factor 7 and 8 can be satisfied by cookies of size 7 and 8.
The children with greed factor 9 and 10 cannot be satisfied by any remaining cookie.
```

---

## Approach/Intuition

This is a classic **greedy matching** problem. We want to satisfy as many children as possible, so we should never "waste" a large cookie on a child who would have been happy with a smaller one.

**Key Insight:** To maximize the number of content children, always try to satisfy the *least greedy* child first using the *smallest cookie* that can satisfy them. If the smallest available cookie is big enough for the least greedy remaining child, use it — using a bigger cookie on that child would only waste potential for a greedier child later.

**Why greedy works (exchange argument):**
- Sort both `g` and `s` in ascending order.
- Suppose an optimal solution assigns some cookie `s[j]` to child `g[i]` where `s[j] >= g[i]`, but there exists a smaller unused cookie `s[k] < s[j]` (with `k < j`) that also satisfies `g[i]` (`s[k] >= g[i]`). We can swap `s[k]` and `s[j]` in the assignment without decreasing the total number of satisfied children, since `s[j]` is at least as large as `s[k]` and can only help satisfy an equal or greedier child.
- Therefore, there always exists an optimal solution where the smallest capable cookie is given to the smallest (least greedy) unsatisfied child. This justifies a two-pointer greedy sweep after sorting.

**Strategy:**
1. Sort greed factors and cookie sizes ascending.
2. Use two pointers, one for children (`i`) and one for cookies (`j`).
3. For each cookie, check if it can satisfy the current least-greedy unsatisfied child. If yes, move both pointers (child satisfied). If no, the cookie is too small for anyone remaining, so move only the cookie pointer.

---

## Algorithm Steps

1. Sort array `g` (greed factors) in ascending order.
2. Sort array `s` (cookie sizes) in ascending order.
3. Initialize pointer `i = 0` for children and `j = 0` for cookies.
4. While `i < g.length` and `j < s.length`:
   - If `s[j] >= g[i]`, the cookie satisfies the child: increment both `i` and `j`.
   - Else, the cookie is too small for any remaining child (since `g` is sorted): increment `j` only.
5. Return `i`, the number of children successfully satisfied.

---

## Java Solution

```java
class Solution {
    public int findContentChildren(int[] g, int[] s) {
        // Sort greed factors and cookie sizes ascending
        Arrays.sort(g);
        Arrays.sort(s);

        int i = 0; // pointer for children (least greedy first)
        int j = 0; // pointer for cookies (smallest first)

        // Greedily try to satisfy the least greedy child with the smallest
        // cookie that is big enough for them
        while (i < g.length && j < s.length) {
            if (s[j] >= g[i]) {
                // This cookie satisfies the current child
                i++; // move to next child
            }
            // Move to next cookie regardless (either used, or too small)
            j++;
        }

        return i; // number of content children
    }
}
```

**Alternative (explicit branching) version**
```java
class Solution {
    public int findContentChildren(int[] g, int[] s) {
        Arrays.sort(g);
        Arrays.sort(s);

        int child = 0, cookie = 0, contentCount = 0;

        while (child < g.length && cookie < s.length) {
            if (s[cookie] >= g[child]) {
                contentCount++; // this cookie satisfies this child
                child++;
                cookie++;
            } else {
                cookie++; // cookie too small, try a bigger cookie for the same child
            }
        }

        return contentCount;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n log n + m log m)
- Sorting `g` (size n) and `s` (size m) dominates the runtime.
- The two-pointer scan afterward is O(n + m).

**Space Complexity:** O(log n + log m) or O(n + m)
- Depends on the sorting algorithm's internal implementation (`Arrays.sort` uses dual-pivot quicksort for primitives, which is O(log n) auxiliary space on average). No extra data structures are used beyond the input arrays.

---

## Additional Notes

- **Edge Cases:**
  - No cookies at all (`s.length == 0`) → answer is 0.
  - No children (`g.length == 0`) → answer is 0.
  - All cookies smaller than all greed factors → answer is 0.
  - All cookies bigger than all greed factors → every child is satisfied, answer is `g.length`.

- **Common Mistakes:**
  - Trying to greedily give the **largest** cookie to the **greediest** child first — this can be less optimal because a large cookie might be wasted on a child who could be satisfied by a smaller cookie, leaving no cookie for other children who needed a mid-sized one. Sorting ascending and matching smallest-to-smallest is the correct greedy.
  - Forgetting to sort both arrays before applying the two-pointer technique.
  - Incrementing both pointers even when the cookie does not satisfy the child.

- **Alternative Approaches:**
  - Sort both descending and match greediest child with the largest cookie — this also works correctly if implemented carefully but is conceptually equivalent (and error-prone) compared to the ascending two-pointer approach.
  - A brute-force approach using nested loops or backtracking to try all assignments is exponential and unnecessary here.

- **Similar Problems:**
  - Boats to Save People
  - Two City Scheduling
  - Candy
  - Non-overlapping Intervals

- **Follow-up:**
  - What if each cookie could satisfy multiple children (i.e., cookies are reusable)? The problem structure would change to a coverage-based greedy.
  - What if you wanted to maximize total "satisfaction surplus" instead of just the count of content children?
