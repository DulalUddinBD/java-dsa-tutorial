# Day 29 — Heap Data Structure in Java

A **Heap** is the data structure behind Java's `PriorityQueue`: it always keeps the smallest (or largest) value ready at the top, no matter what order values arrive in. Heaps are an important DSA topic for Java developer interviews, and they are exactly what you need whenever "most urgent first" matters — such as processing hospital patients by priority.

## Learning Objectives

By the end of this lesson, you will be able to:

- Explain the Min Heap and Max Heap ordering rules
- Explain how a heap differs from a Binary Search Tree
- Use the array formulas for parent and child indices
- Trace insertion (bubble up) and deletion of the root (bubble down)
- Use Java's `PriorityQueue` as a Min Heap and as a Max Heap
- Solve the Kth Largest Element problem with a Min Heap of size `k`
- State the time complexity of the main heap operations

## 1. What Is a Heap?

A Heap is a special type of **complete binary tree** — every level is filled except possibly the last, which fills from left to right — that follows a specific ordering rule. There are two common types:

### Min Heap

The smallest value is always at the root (top).

```text
        10
       /  \
     20    15
    / \   /
  30  40 50
```

The rule is: **parent value ≤ child values**.

### Max Heap

The largest value is always at the root.

```text
       100
       /  \
     50    80
    / \   /
  20  30 40
```

The rule is: **parent value ≥ child values**.

| Min Heap | Max Heap |
| --- | --- |
| Smallest value at root | Largest value at root |
| Parent ≤ children | Parent ≥ children |
| Useful for minimum priority | Useful for maximum priority |

## 2. Heap vs Binary Search Tree

These two data structures are different. In a BST (Day 27) the rule is horizontal — left smaller, right greater. In a heap the rule is vertical — parent compared with children only.

| Feature | Heap | BST |
| --- | --- | --- |
| Structure | Complete binary tree | Binary tree |
| Ordering | Parent–child rule | Left smaller, right greater |
| Root | Min or Max | Depends on inserted values |
| Search any value | O(n) | O(log n) average |
| Get minimum | O(1) in Min Heap | O(log n) average |
| Insert | O(log n) | O(log n) average |

A heap does **not** keep all values globally sorted. For example, in this Min Heap:

```text
        10
       /  \
     20    15
    / \
  30  40
```

We know `10` is the smallest, but we cannot conclude whether `20` or `15` is the second smallest without comparing them — the heap rule says nothing about how the left and right subtrees relate to each other.

## 3. How a Heap Is Stored: An Array

A heap is commonly implemented using an **array**, because a complete binary tree packs neatly into one with no wasted space. The tree above becomes:

```java
int[] heap = {10, 20, 15, 30, 40};
```

For an element at index `i` (zero-based indexing):

| Relationship | Formula |
| --- | --- |
| Parent | `(i - 1) / 2` |
| Left child | `(2 * i) + 1` |
| Right child | `(2 * i) + 2` |

Example: for index `1`, value `20`:

- Parent index = `(1 - 1) / 2 = 0`
- Left child index = `2 * 1 + 1 = 3`
- Right child index = `2 * 1 + 2 = 4`

```text
        10          Index 0
       /  \
     20    15       Index 1, 2
    / \
  30  40            Index 3, 4
```

No references or node objects are needed — the formulas replace them.

## 4. Insert into a Min Heap (Bubble Up)

Suppose we insert `5` into this Min Heap:

```text
        10
       /  \
     20    15
    / \
  30  40
```

**Step 1:** Insert `5` at the next available position, to keep the tree complete:

```text
        10
       /  \
     20    15
    / \   /
  30  40 5
```

**Step 2:** Compare `5` with its parent `15`. Since `5 < 15`, the Min Heap rule is broken, so swap them:

```text
        10
       /  \
     20     5
    / \   /
  30  40 15
```

**Step 3:** Compare `5` with its new parent `10`. Since `5 < 10`, swap again:

```text
         5
       /  \
     20    10
    / \   /
  30  40 15
```

Now `5` is at the root and every parent is ≤ its children. This upward swapping is called **bubble up** (or heapify up). In the worst case the new value travels from a leaf to the root, which is the height of the tree — so insertion is **O(log n)**.

## 5. Delete the Root (Bubble Down)

The most common heap operation is removing the root — the minimum in a Min Heap. Simply removing it would leave a hole at the top, so we repair the tree:

1. Save the root value as the answer.
2. Move the **last** element to the root position.
3. **Bubble down:** compare it with its children; if a child is smaller, swap with the smaller child, and repeat until the rule holds again.

For example, removing `5` from the heap above moves `15` (the last element) to the root, then swaps it with its smaller child `10`:

```text
        15                10
       /  \      →       /  \
     20    10          20    15
    / \               / \
  30  40            30  40
```

Like insertion, this travels at most the height of the tree: **O(log n)**. Reading the root without removing it (`peek`) is just looking at index `0`: **O(1)**.

## 6. PriorityQueue in Java

Java provides a ready-made heap: **`PriorityQueue`**, in `java.util`. By default it is a **Min Heap**.

### A. Min Heap in Java

```java
import java.util.PriorityQueue;

public class Main {
    public static void main(String[] args) {

        PriorityQueue<Integer> minHeap = new PriorityQueue<>();

        minHeap.add(30);
        minHeap.add(10);
        minHeap.add(50);
        minHeap.add(20);
        minHeap.add(40);

        System.out.println("Smallest: " + minHeap.peek());

        while (!minHeap.isEmpty()) {
            System.out.println(minHeap.poll());
        }
    }
}
```

Output:

```text
Smallest: 10
10
20
30
40
50
```

Notice that repeatedly removing the root with `poll()` produces the values in sorted order — even though the heap itself was never fully sorted.

Important methods:

| Method | Meaning | Complexity |
| --- | --- | --- |
| `add(value)` | Insert value | O(log n) |
| `offer(value)` | Insert value | O(log n) |
| `peek()` | Get root without removing | O(1) |
| `poll()` | Remove and return root | O(log n) |
| `size()` | Number of elements | O(1) |
| `isEmpty()` | Check empty | O(1) |

### B. Max Heap in Java

To create a Max Heap, pass `Collections.reverseOrder()` as the comparator:

```java
import java.util.Collections;
import java.util.PriorityQueue;

public class Main {
    public static void main(String[] args) {

        PriorityQueue<Integer> maxHeap =
                new PriorityQueue<>(Collections.reverseOrder());

        maxHeap.add(30);
        maxHeap.add(10);
        maxHeap.add(50);
        maxHeap.add(20);
        maxHeap.add(40);

        while (!maxHeap.isEmpty()) {
            System.out.println(maxHeap.poll());
        }
    }
}
```

Output:

```text
50
40
30
20
10
```

Remember:

```java
// Min Heap
PriorityQueue<Integer> minHeap = new PriorityQueue<>();

// Max Heap
PriorityQueue<Integer> maxHeap =
        new PriorityQueue<>(Collections.reverseOrder());
```

## 7. Practical Example — Hospital Patient Priority

Imagine a hospital emergency department. Patients have different priority levels, and smaller numbers mean higher priority:

| Patient | Priority |
| --- | ---: |
| Patient A | 3 |
| Patient B | 1 |
| Patient C | 2 |

A `PriorityQueue` with a custom comparator processes the highest-priority patient first, regardless of arrival order:

```java
import java.util.PriorityQueue;

class Patient {
    String name;
    int priority;

    Patient(String name, int priority) {
        this.name = name;
        this.priority = priority;
    }
}

public class Main {
    public static void main(String[] args) {

        PriorityQueue<Patient> patients = new PriorityQueue<>(
                (p1, p2) -> Integer.compare(p1.priority, p2.priority)
        );

        patients.add(new Patient("Patient A", 3));
        patients.add(new Patient("Patient B", 1));
        patients.add(new Patient("Patient C", 2));

        while (!patients.isEmpty()) {
            Patient patient = patients.poll();
            System.out.println(
                    patient.name + " - Priority: " + patient.priority);
        }
    }
}
```

Output:

```text
Patient B - Priority: 1
Patient C - Priority: 2
Patient A - Priority: 3
```

This is a simplified priority example, not a complete clinical triage system.

## 8. Common Interview Problem — Kth Largest Element

**Problem:** given an array, find the 2nd largest element.

```java
int[] numbers = {3, 2, 1, 5, 6, 4};
```

Expected answer: `5`

### Solution using a Min Heap

The idea is to keep only the `k` largest values seen so far:

1. Maintain a Min Heap of size `k`.
2. Insert each number.
3. If the heap size becomes greater than `k`, remove the smallest.
4. At the end, the heap contains the `k` largest values, and its root — the smallest among them — is the Kth largest element.

```java
import java.util.PriorityQueue;

public class Main {

    static int findKthLargest(int[] numbers, int k) {

        PriorityQueue<Integer> minHeap = new PriorityQueue<>();

        for (int number : numbers) {
            minHeap.add(number);

            if (minHeap.size() > k) {
                minHeap.poll();
            }
        }

        return minHeap.peek();
    }

    public static void main(String[] args) {

        int[] numbers = {3, 2, 1, 5, 6, 4};

        System.out.println(findKthLargest(numbers, 2)); // 5
    }
}
```

Output:

```text
5
```

- Time complexity: **O(n log k)** — each of the `n` numbers does at most one insert and one removal on a heap of size `k`.
- Space complexity: **O(k)**.

This beats sorting the whole array, O(n log n), when `k` is much smaller than `n`.

## 9. Important Heap Complexity

| Operation | Time Complexity |
| --- | ---: |
| Get Min/Max (`peek`) | O(1) |
| Insert | O(log n) |
| Delete root (`poll`) | O(log n) |
| Search any element | O(n) |
| Build heap from array | O(n) |

## Homework

### Problem 1 — Min Heap

What will be the output?

```java
PriorityQueue<Integer> heap = new PriorityQueue<>();
heap.add(40);
heap.add(10);
heap.add(30);
heap.add(20);

System.out.println(heap.poll());
System.out.println(heap.peek());
```

### Problem 2 — Max Heap

Create a Max Heap from these numbers and print the values in descending order using `poll()`:

```java
int[] numbers = {10, 50, 20, 80, 30};
```

### Problem 3 — Kth Largest

Find the 3rd largest element:

```java
int[] numbers = {7, 10, 4, 3, 20, 15};
```

### Problem 4 — Concept

Why is searching for an arbitrary value in a heap O(n), instead of O(log n)?

### Problem 5 — Coding

Create a `PriorityQueue` of patient objects and process the patients according to priority, smallest priority number first.

<details>
<summary>Homework Answers</summary>

1. `10` then `20` — `poll()` removes and returns the smallest value, then `peek()` shows the new smallest.
2. `80 50 30 20 10`, each on its own line.
3. `10` — sorted descending the values are `20, 15, 10, 7, 4, 3`, so the 3rd largest is `10`.
4. The heap rule only compares parents with children; it gives no information about which subtree contains a value, so in the worst case every element must be checked.
5. Follow Section 7: define a `Patient` class with `name` and `priority`, create a `PriorityQueue<Patient>` with the comparator `(p1, p2) -> Integer.compare(p1.priority, p2.priority)`, add the patients, and `poll()` until empty.

</details>

## Mini Quiz

1. By default, Java's `PriorityQueue` is which type of heap?
   - A. Max Heap
   - B. Min Heap
   - C. Binary Search Tree

2. Which method removes and returns the root?
   - A. `peek()`
   - B. `size()`
   - C. `poll()`

3. What is the time complexity of inserting into a heap?
   - A. O(1)
   - B. O(log n)
   - C. O(n)

4. What is the time complexity of searching for an arbitrary value in a heap?
   - A. O(log n)
   - B. O(1)
   - C. O(n)

<details>
<summary>Answer Key</summary>

1. **B** — `PriorityQueue` is a Min Heap by default; use `Collections.reverseOrder()` for a Max Heap.
2. **C** — `poll()` removes and returns the root; `peek()` only looks at it.
3. **B** — The new value bubbles up at most the height of the tree.
4. **C** — The parent–child rule does not tell you which subtree to search.

</details>

## Summary / Key Takeaways

- A **Min Heap** keeps the smallest value at the root (parent ≤ children); a **Max Heap** keeps the largest (parent ≥ children). A heap is not fully sorted.
- Heaps are stored in arrays: parent `(i - 1) / 2`, left child `2i + 1`, right child `2i + 2`.
- Insert bubbles up and deleting the root bubbles down — both **O(log n)**; `peek()` is **O(1)**; arbitrary search is **O(n)**.
- Java's `PriorityQueue` is a Min Heap by default; `Collections.reverseOrder()` makes it a Max Heap, and a custom comparator orders objects such as patients by priority.
- For the Kth largest element, keep a Min Heap of size `k`: O(n log k) time, O(k) space.

**Next:** [Day 30 → Graph Data Structure](day-30-graph-data-structure.md)
