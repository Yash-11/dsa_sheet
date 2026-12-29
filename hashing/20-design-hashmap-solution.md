# Design HashMap

## Problem Description

Design a HashMap without using any built-in hash table libraries.

Implement the `MyHashMap` class:
- `MyHashMap()` initializes the object with an empty map.
- `void put(int key, int value)` inserts a `(key, value)` pair into the HashMap. If the `key` already exists in the map, update the corresponding `value`.
- `int get(int key)` returns the `value` to which the specified `key` is mapped, or `-1` if this map contains no mapping for the `key`.
- `void remove(key)` removes the `key` and its corresponding `value` if the map contains the mapping for the `key`.

**Constraints:**
- `0 <= key, value <= 10^6`
- At most `10^4` calls will be made to `put`, `get`, and `remove`.

---

## Examples

### Example 1:
```
Input:
["MyHashMap", "put", "put", "get", "get", "put", "get", "remove", "get"]
[[], [1, 1], [2, 2], [1], [3], [2, 1], [2], [2], [2]]

Output:
[null, null, null, 1, -1, null, 1, null, -1]

Explanation:
MyHashMap myHashMap = new MyHashMap();
myHashMap.put(1, 1);    // The map is now [[1,1]]
myHashMap.put(2, 2);    // The map is now [[1,1], [2,2]]
myHashMap.get(1);       // return 1, The map is now [[1,1], [2,2]]
myHashMap.get(3);       // return -1 (not found), The map is now [[1,1], [2,2]]
myHashMap.put(2, 1);    // The map is now [[1,1], [2,1]] (key 2 updated)
myHashMap.get(2);       // return 1, The map is now [[1,1], [2,1]]
myHashMap.remove(2);    // remove the mapping for 2, The map is now [[1,1]]
myHashMap.get(2);       // return -1 (not found), The map is now [[1,1]]
```

### Example 2:
```
Input: put(0, 0), get(0), remove(0), get(0)
Output: null, 0, null, -1
Explanation: Boundary key value 0 is handled the same as any other key.
```

---

## Approach/Intuition

The whole point of this problem is to implement the internal mechanics of a hash table **from scratch** — the exact machinery that `java.util.HashMap` hides from us. Conceptually a hash table is:

1. A **hash function** that maps a key to a bucket index within a fixed-size array.
2. A **collision resolution strategy** for when two different keys hash to the same bucket.

**Key Insight (bucket array + chaining):** Allocate an array of fixed size `BUCKETS` (e.g., 1000 or a prime number). For any key, compute `index = key % BUCKETS` to decide which bucket it belongs to. Since multiple keys can map to the same index (a **collision**), each bucket itself holds a small **linked list** (chain) of `(key, value)` pairs. To `put`/`get`/`remove` a key, we hash to the right bucket, then linearly scan that bucket's chain for a matching key.

**Why does this give near O(1) performance?** If keys are reasonably spread out and `BUCKETS` is large enough relative to the number of stored entries, each bucket's chain stays short (the "load factor" stays low), so scanning a chain is effectively constant time. In the worst case (all keys collide into one bucket), this degrades to O(n), just like a real hash table under an adversarial or poorly-chosen hash function.

**Design choice for chain node:** Each bucket is implemented as a singly linked list of custom `Node(key, value, next)` objects. An alternative is to use `ArrayList<int[]>` per bucket, which is simpler to write but slightly less idiomatic for a "designed from scratch" hash table.

---

## Algorithm Steps

1. Pick a fixed bucket count (`BUCKETS`, e.g., 1000) and allocate an array `buckets` of that size, where each slot is initially `null` (an empty chain).
2. Define a hash function `hash(key) = key % BUCKETS` to map any key into `[0, BUCKETS - 1]`.
3. **`put(key, value)`:**
   - Compute `index = hash(key)`.
   - Traverse the chain at `buckets[index]`. If a node with this `key` is found, update its `value` and return.
   - If not found, insert a new node at the head (or tail) of the chain at `buckets[index]`.
4. **`get(key)`:**
   - Compute `index = hash(key)`.
   - Traverse the chain at `buckets[index]`. If a node with this `key` is found, return its `value`.
   - If the chain is exhausted without a match, return `-1`.
5. **`remove(key)`:**
   - Compute `index = hash(key)`.
   - Traverse the chain at `buckets[index]`, tracking the previous node.
   - If a node with this `key` is found, unlink it from the chain (update `prev.next` or the bucket head).

---

## Java Solution

**Array of Buckets + Separate Chaining (Linked List)**
```java
class MyHashMap {

    // Node of the singly linked list used for chaining within a bucket
    private static class Node {
        int key;
        int value;
        Node next;

        Node(int key, int value) {
            this.key = key;
            this.value = value;
            this.next = null;
        }
    }

    // Number of buckets in the underlying array. A prime-ish size helps
    // spread keys more evenly and reduce clustering.
    private static final int BUCKETS = 1009;

    // Each slot holds the head of a chain (linked list) of Nodes, or null if empty
    private Node[] buckets;

    public MyHashMap() {
        buckets = new Node[BUCKETS];
    }

    // Simple modulo hash function mapping any non-negative key into [0, BUCKETS - 1]
    private int hash(int key) {
        return key % BUCKETS;
    }

    public void put(int key, int value) {
        int index = hash(key);
        Node head = buckets[index];

        // Search the chain for an existing key to update
        Node curr = head;
        while (curr != null) {
            if (curr.key == key) {
                curr.value = value; // key exists, update in place
                return;
            }
            curr = curr.next;
        }

        // Key not found in the chain, insert a new node at the head
        Node newNode = new Node(key, value);
        newNode.next = head;
        buckets[index] = newNode;
    }

    public int get(int key) {
        int index = hash(key);
        Node curr = buckets[index];

        while (curr != null) {
            if (curr.key == key) {
                return curr.value; // found, return the associated value
            }
            curr = curr.next;
        }

        return -1; // key not present in this map
    }

    public void remove(int key) {
        int index = hash(key);
        Node curr = buckets[index];
        Node prev = null;

        while (curr != null) {
            if (curr.key == key) {
                if (prev == null) {
                    buckets[index] = curr.next; // removing the head of the chain
                } else {
                    prev.next = curr.next;      // splice curr out of the chain
                }
                return;
            }
            prev = curr;
            curr = curr.next;
        }
        // Key not found -- nothing to remove, no-op per problem statement
    }
}

/**
 * Your MyHashMap object will be instantiated and called as such:
 * MyHashMap obj = new MyHashMap();
 * obj.put(key,value);
 * int param_2 = obj.get(key);
 * obj.remove(key);
 */
```

**Alternative: Array of Buckets Using `ArrayList<int[]>`**
```java
class MyHashMap {
    private static final int BUCKETS = 1009;
    private List<int[]>[] buckets;

    @SuppressWarnings("unchecked")
    public MyHashMap() {
        buckets = new List[BUCKETS];
        for (int i = 0; i < BUCKETS; i++) {
            buckets[i] = new ArrayList<>();
        }
    }

    private int hash(int key) {
        return key % BUCKETS;
    }

    public void put(int key, int value) {
        List<int[]> bucket = buckets[hash(key)];
        for (int[] pair : bucket) {
            if (pair[0] == key) {
                pair[1] = value; // update existing key's value
                return;
            }
        }
        bucket.add(new int[]{key, value}); // insert new (key, value) pair
    }

    public int get(int key) {
        List<int[]> bucket = buckets[hash(key)];
        for (int[] pair : bucket) {
            if (pair[0] == key) {
                return pair[1];
            }
        }
        return -1;
    }

    public void remove(int key) {
        List<int[]> bucket = buckets[hash(key)];
        Iterator<int[]> it = bucket.iterator();
        while (it.hasNext()) {
            int[] pair = it.next();
            if (pair[0] == key) {
                it.remove(); // safe removal during iteration
                return;
            }
        }
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(1) average, O(n / BUCKETS) worst case per operation
- With a fixed number of buckets and a reasonably distributed key space (as guaranteed by `key % BUCKETS`), each bucket's chain stays short, so `put`, `get`, and `remove` all run in expected O(1) time.
- Worst case (all `10^4` keys hash into the same bucket, e.g., all keys share the same residue mod `BUCKETS`) degrades to O(n) for a single operation, since the whole chain must be scanned.

**Space Complexity:** O(BUCKETS + n)
- O(BUCKETS) for the fixed-size bucket array itself, plus O(n) for the total number of `(key, value)` nodes stored across all chains, where `n` is the number of unique keys currently in the map.

---

## Additional Notes

- **Edge Cases:**
  - Getting or removing a key that was never inserted (`get` returns `-1`, `remove` is a no-op).
  - Updating the value of an already-existing key via `put` (must not create a duplicate node).
  - Removing a key and then re-inserting it.
  - `key = 0` or `value = 0` — must be handled the same as any other valid key/value, not treated as "empty"/sentinel.

- **Common Mistakes:**
  - Using `java.util.HashMap` internally, which defeats the purpose of the exercise (interviewers explicitly disallow this).
  - Forgetting to check for an existing key in `put()` before inserting, resulting in duplicate nodes for the same key.
  - Off-by-one/null-pointer errors when removing the head node of a chain (forgetting to update `buckets[index]` itself when `prev == null`).
  - Choosing too small a bucket count, causing long chains and O(n) behavior even under normal use (given up to `10^4` operations, a bucket count in the hundreds/low-thousands works well).
  - Not handling collisions at all (e.g., naively overwriting `buckets[index]` directly), which silently loses data for colliding keys.

- **Alternative Approaches:**
  - **Open addressing (linear/quadratic probing):** Instead of chaining, store `(key, value)` pairs directly in the array and resolve collisions by probing subsequent slots. More cache-friendly but trickier to implement correctly (especially deletion, which needs tombstones).
  - **Dynamic resizing:** A production-grade hash map would resize (rehash into a bigger bucket array) once the load factor (n / BUCKETS) crosses a threshold (e.g., 0.75), to keep chains short as the map grows. Not required here since `10^4` operations is small and a fixed large bucket count suffices.
  - **Simple 2D boolean/array trick for restricted key ranges:** Since constraints cap keys at `10^6`, a naive `int[1000001]` array initialized to `-1` would trivially solve this problem in true O(1) with no hashing at all — but this defeats the educational purpose of implementing a hash table, and doesn't generalize to non-integer or sparse/huge key spaces.

- **Similar Problems:**
  - Design HashSet
  - LRU Cache
  - Insert Delete GetRandom O(1)
  - Design a data structure that supports insert, delete, and getRandom

- **Follow-up:**
  - How would you make the map resize dynamically as it grows, to keep O(1) average time as `n` scales beyond `10^4`?
  - How would you support arbitrary object keys (not just `int`) via a proper `hashCode()`/`equals()` contract?
  - How would you make this implementation thread-safe (e.g., bucket-level locking, like `ConcurrentHashMap`)?
