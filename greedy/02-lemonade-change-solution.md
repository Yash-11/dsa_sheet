# Lemonade Change

## Problem Description

At a lemonade stand, each lemonade costs `$5`. Customers are standing in a queue to buy from you and order one at a time (in the order specified by `bills`). Each customer will only buy one lemonade and pay with either a `$5`, `$10`, or `$20` bill. You must provide the correct change to each customer so that the net transaction is that the customer pays `$5`.

Note that you do not have any change in hand at first.

Given an integer array `bills` where `bills[i]` is the bill the `i-th` customer pays, return `true` if you can provide every customer with the correct change, or `false` otherwise.

**Constraints:**
- 1 <= bills.length <= 10^5
- bills[i] is either 5, 10, or 20

---

## Examples

### Example 1:
```
Input: bills = [5,5,5,10,20]
Output: true
Explanation:
From the first 3 customers, we collect three $5 bills in order.
From the fourth customer, we collect a $10 bill and give back a $5.
From the fifth customer, we give a $10 bill and a $5 bill.
Since all customers got correct change, we output true.
```

### Example 2:
```
Input: bills = [5,5,10,10,20]
Output: false
Explanation:
From the first two customers in order, we collect two $5 bills.
For the next two customers in order, we collect a $10 bill and give back a $5 bill.
For the last customer, we can not give the change of $15 back because we only have two $10 bills.
Since not every customer received the correct change, the answer is false.
```

### Example 3:
```
Input: bills = [10,10]
Output: false
Explanation:
The first customer pays with a $10 bill, but we have no bills in hand to give back the
required $5 change. We immediately fail, illustrating that the register must start with
$5 bills collected before it can break a $10 or $20.
```

---

## Approach/Intuition

This is a **greedy simulation** problem. We simulate the cash register as customers arrive, and at each step we must decide how to give change using only the bills we currently hold.

**Key Insight:** We only ever receive `$5`, `$10`, or `$20` bills, and we only need to give change for `$10` (needs one `$5`) and `$20` (needs `$15` back). There are only two ways to make `$15`: three `$5` bills, or one `$10` + one `$5` bill. **Always prefer giving one `$10` + one `$5` over three `$5` bills when both are available**, because `$5` bills are more "flexible" — they are the only change we can give to `$10`-paying customers, so we should hoard them and spend `$10` bills instead whenever possible.

**Why greedy works (exchange argument):**
- A `$10` bill is *useless* for making change except as part of `$15` change (for `$20` payers). A `$5` bill is useful for making change for *both* `$10` and `$20` payers.
- Therefore, `$5` bills are strictly more valuable/flexible than `$10` bills for the purpose of giving change. Whenever we have a choice of which bills to break for `$15` change, we should always break a `$10` bill first (using it up, since it's less flexible) and save the `$5` bills for later, when we may need them for less flexible situations.
- This greedy choice never makes things worse: if a solution exists using 3 fives instead of ten+five when both options are available, swapping to ten+five leaves at least as many fives on hand for future transactions, which can only help.

**Strategy:**
1. Track counts of `$5` and `$10` bills currently held (we never need to give a `$20` back, so we don't need to track `$20` count).
2. For each customer:
   - If they pay `$5`: just add it to our till (no change needed).
   - If they pay `$10`: we must give back one `$5`. If we don't have one, return `false`.
   - If they pay `$20`: we must give back `$15`. Prefer one `$10` + one `$5` if available; otherwise try three `$5` bills; otherwise return `false`.
3. If we successfully process every customer, return `true`.

---

## Algorithm Steps

1. Initialize `fives = 0` and `tens = 0` (counts of bills we are holding).
2. For each `bill` in `bills`:
   - If `bill == 5`: increment `fives`.
   - If `bill == 10`:
     - If `fives > 0`: decrement `fives`, increment `tens`.
     - Else: return `false`.
   - If `bill == 20`:
     - If `tens > 0 && fives > 0`: decrement `tens`, decrement `fives` (give one $10 + one $5).
     - Else if `fives >= 3`: decrement `fives` by 3 (give three $5 bills).
     - Else: return `false`.
3. After processing all customers, return `true`.

---

## Java Solution

```java
class Solution {
    public boolean lemonadeChange(int[] bills) {
        int fives = 0; // count of $5 bills we currently hold
        int tens = 0;  // count of $10 bills we currently hold
        // We never need to give change with a $20 bill, so no need to track it

        for (int bill : bills) {
            if (bill == 5) {
                // No change needed, just collect it
                fives++;
            } else if (bill == 10) {
                // Need to give back one $5
                if (fives > 0) {
                    fives--;
                    tens++;
                } else {
                    return false; // can't make change
                }
            } else { // bill == 20
                // Need to give back $15: prefer $10 + $5 (greedy: save $5 bills)
                if (tens > 0 && fives > 0) {
                    tens--;
                    fives--;
                } else if (fives >= 3) {
                    fives -= 3;
                } else {
                    return false; // can't make change
                }
            }
        }

        return true; // successfully served every customer
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- We process each customer's bill exactly once with constant-time work per customer.

**Space Complexity:** O(1)
- Only two integer counters (`fives`, `tens`) are used regardless of input size.

---

## Additional Notes

- **Edge Cases:**
  - First customer pays with `$10` or `$20` → immediately `false` since we start with no bills.
  - All customers pay with `$5` → always `true`.
  - A long run of `$20` payers after only a few `$5` payers → will quickly run out of change.

- **Common Mistakes:**
  - Giving three `$5` bills for `$20` change even when a `$10` + `$5` combo is available — this greedily "wastes" flexible `$5` bills and can cause later failures that could have been avoided.
  - Forgetting that `$10` bills are only useful for giving `$20` change (never useful alone for `$10` payers, since a $10 payer needs a $5 back, not a $10).
  - Tracking a count for `$20` bills, which is unnecessary since we never give a `$20` back to anyone.

- **Alternative Approaches:**
  - Simulate with a small hash map or array indexed by denomination — functionally identical but adds unnecessary overhead compared to two simple counters.

- **Similar Problems:**
  - Assign Cookies
  - Coin Change (different — that's DP, not greedy, because coin denominations there don't have the "canonical greedy" property in general)
  - Boats to Save People

- **Follow-up:**
  - What if bills could also be `$1` or `$50`? The greedy rule of "always break the least flexible bill first" generalizes, but the change-making logic becomes more complex.
  - What if you wanted to maximize the number of `$5` bills left over at the end instead of just succeeding/failing?
