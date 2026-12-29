# Accounts Merge

## Problem Description

Given a list of `accounts`, where `accounts[i]` is a list where the first element is a name, and the rest are emails belonging to that account. Two accounts belong to the same person if they share at least one common email. Merge all accounts belonging to the same person (even if the names differ across their original account entries — trust email overlap as the source of truth), and return the merged accounts, with each account's emails sorted, and the name listed first.

**Constraints:**
- 1 <= accounts.length <= 1000
- 2 <= accounts[i].length <= 10
- 1 <= accounts[i][j].length <= 30
- accounts[i][0] consists of English letters
- accounts[i][j] (for j > 0) is a valid email

---

## Examples

### Example 1:
```
Input: accounts = [
  ["John","johnsmith@mail.com","john_newyork@mail.com"],
  ["John","johnsmith@mail.com","john00@mail.com"],
  ["Mary","mary@mail.com"],
  ["John","johnnybravo@mail.com"]
]
Output: [
  ["John","john00@mail.com","john_newyork@mail.com","johnsmith@mail.com"],
  ["Mary","mary@mail.com"],
  ["John","johnnybravo@mail.com"]
]
Explanation: The first and second John accounts share "johnsmith@mail.com", so they merge. The third John account shares no email with the others, so it stays separate.
```

---

## Approach/Intuition

- Model each **email** as a node in a Union-Find structure. For each account, union all its emails together (since they all belong to the same account/person by definition within that entry).
- After processing all accounts, emails that end up with the same root belong to the same actual person (potentially merged across multiple original account entries via shared emails).
- Group emails by their root, then attach the corresponding name (any account entry sharing that root has the same name, by problem guarantee) and sort emails within each group.

**Key Insight:** Instead of unioning account *indices*, union the *emails themselves*. This directly captures the "shared email implies same person" rule as a single union operation per email pair within an account, and naturally chains together accounts that don't directly share an email but are connected transitively through a third account.

---

## Algorithm Steps

1. Initialize a Union-Find structure over all unique emails encountered (or use a `Map<String, String>` parent map keyed by email string directly, avoiding the need for integer indexing).
2. Also build a `Map<String, String>` from email to the owner's name (any occurrence works, since all occurrences of an email share the same owner name by problem guarantee).
3. For each account, union the first email with every other email in that account (connecting all emails within one account entry).
4. For each unique email, find its root; group emails by root into a `Map<String, List<String>>` (root email → list of emails in that group).
5. For each group: sort the emails, prepend the owner's name (looked up via the root email), and add this as one merged account to the result.
6. Return the result list.

---

## Java Solution

```java
class Solution {
    private Map<String, String> parent = new HashMap<>();

    public List<List<String>> accountsMerge(List<List<String>> accounts) {
        Map<String, String> emailToName = new HashMap<>();

        // Step 1: union all emails within each account, track owner name
        for (List<String> account : accounts) {
            String name = account.get(0);
            String firstEmail = account.get(1);
            parent.putIfAbsent(firstEmail, firstEmail);

            for (int i = 1; i < account.size(); i++) {
                String email = account.get(i);
                parent.putIfAbsent(email, email);
                emailToName.put(email, name);
                union(firstEmail, email);
            }
        }

        // Step 2: group emails by their root
        Map<String, List<String>> groups = new HashMap<>();
        for (String email : parent.keySet()) {
            String root = find(email);
            groups.computeIfAbsent(root, k -> new ArrayList<>()).add(email);
        }

        // Step 3: build the merged accounts
        List<List<String>> result = new ArrayList<>();
        for (Map.Entry<String, List<String>> entry : groups.entrySet()) {
            List<String> emails = entry.getValue();
            Collections.sort(emails);

            List<String> mergedAccount = new ArrayList<>();
            mergedAccount.add(emailToName.get(entry.getKey()));
            mergedAccount.addAll(emails);

            result.add(mergedAccount);
        }

        return result;
    }

    private String find(String x) {
        if (!parent.get(x).equals(x)) {
            parent.put(x, find(parent.get(x))); // path compression
        }
        return parent.get(x);
    }

    private void union(String a, String b) {
        String rootA = find(a);
        String rootB = find(b);

        if (!rootA.equals(rootB)) {
            parent.put(rootA, rootB);
        }
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(N * K * log(N * K))
- N is the number of accounts, K is the average number of emails per account. Union-Find operations are near O(1) amortized; the dominant cost is sorting emails within each group, giving an overall O(NK log(NK)) bound.

**Space Complexity:** O(N * K)
- Storing all emails, the parent map, and the name map.

---

## Additional Notes

- **Edge Cases:**
  - Accounts with no shared emails at all (each remains its own group).
  - A single account with only one email (still forms its own group).
  - Three or more accounts transitively linked through a chain of shared emails (correctly merged via Union-Find's transitive union behavior).
- **Common Mistakes:**
  - Unioning account *indices* instead of emails directly — this can work but is more error-prone; unioning emails directly is more natural given the problem's "shared email" rule.
  - Forgetting to sort emails within each merged account (the expected output requires sorted emails).
  - Using the wrong name when building the result — since multiple original entries can share a root, make sure to look up the name via `emailToName` using any email from that group (they're guaranteed consistent).
- **Alternative Approaches:**
  - **Graph + DFS/BFS:** Build an adjacency list where emails within the same account are connected, then run DFS/BFS to find connected components of emails — conceptually equivalent to Union-Find but with an explicit graph structure.
