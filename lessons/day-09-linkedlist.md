# Day 9 — LinkedList in Java

> **Level:** DSA Foundation — Beginner

In Day 8, you learned about `ArrayList`. Today you will learn another important Java collection: **LinkedList** — a data structure that appears frequently in Java and DSA interviews.

## Learning Objectives

By the end of this lesson, you will be able to:

- Explain how a LinkedList works, using nodes and references
- Describe the parts of a node: `data` and `next`
- Create a `LinkedList` in Java and use `addFirst()`, `addLast()`, `getFirst()`, `getLast()`, `removeFirst()`, and `removeLast()`
- Traverse a LinkedList with a `for` loop and an enhanced `for` loop
- Compare `ArrayList` and LinkedList and choose between them
- Implement a simple singly linked list yourself, with `add()`, `display()`, and `search()`
- State the time complexity of common LinkedList operations

---

## 1. What Is a LinkedList?

Imagine a hospital patient queue. Each patient record contains:

- The patient ID
- A reference to the **next** patient

Unlike an array, the elements of a LinkedList do **not** need to be stored next to each other in memory. Each element is called a **node**, and the nodes are connected through references:

```text
[101 | next] -> [102 | next] -> [103 | null]
  Node 1          Node 2          Node 3
```

Each node points to the next node. The last node points to `null`, which marks the end of the list. The reference to the first node is called the **head**.

---

## 2. Understand a Node

A basic node has two parts:

- `data` — stores the value.
- `next` — stores the reference to the next node.

```java
class Node {
    int data;
    Node next;

    Node(int data) {
        this.data = data;
        this.next = null;
    }
}
```

Connect two nodes like this:

```java
Node first = new Node(101);
Node second = new Node(102);

first.next = second;
```

Now the first node points to the second node:

```text
first                second
[101 | next] ------> [102 | null]
 data  next            data  next
```

> **Important:** `first.next = second` does not copy the second node. It stores a **reference** to that node.

---

## 3. Create a LinkedList in Java

Java already provides a built-in `LinkedList` class in `java.util`:

```java
import java.util.LinkedList;

public class Main {
    public static void main(String[] args) {
        LinkedList<Integer> numbers = new LinkedList<>();

        numbers.add(10);
        numbers.add(20);
        numbers.add(30);

        System.out.println(numbers);
    }
}
```

Output:

```text
[10, 20, 30]
```

Java's `LinkedList` is a **doubly linked list**: each node has references to **both** the previous and the next node.

```text
null <- [10] <-> [20] <-> [30] -> null
         Node 1    Node 2    Node 3
```

Each middle node has a `previous` and a `next` reference, which is why Java's `LinkedList` can add and remove efficiently at **both** ends.

---

## 4. Important LinkedList Methods

| Method | Purpose |
|---|---|
| `add()` | Add an element at the end |
| `addFirst()` | Add an element at the beginning |
| `addLast()` | Add an element at the end |
| `get()` | Get an element by index |
| `getFirst()` | Get the first element |
| `getLast()` | Get the last element |
| `remove()` | Remove an element |
| `removeFirst()` | Remove the first element |
| `removeLast()` | Remove the last element |
| `size()` | Get the number of elements |
| `contains()` | Check whether an element exists |

### Example

```java
import java.util.LinkedList;

public class Main {
    public static void main(String[] args) {
        LinkedList<Integer> numbers = new LinkedList<>();

        numbers.add(20);
        numbers.add(30);

        // Add at the beginning
        numbers.addFirst(10);

        // Add at the end
        numbers.addLast(40);

        System.out.println(numbers);

        // Get first and last
        System.out.println(numbers.getFirst());
        System.out.println(numbers.getLast());

        // Remove first
        numbers.removeFirst();

        // Remove last
        numbers.removeLast();

        System.out.println(numbers);
    }
}
```

Output:

```text
[10, 20, 30, 40]
10
40
[20, 30]
```

These end-focused operations are exactly what a patient queue needs: new patients join at the end (`addLast`), and the patient being served leaves from the front (`removeFirst`).

---

## 5. Traverse a LinkedList

You can use a traditional `for` loop:

```java
LinkedList<Integer> numbers = new LinkedList<>();

numbers.add(10);
numbers.add(20);
numbers.add(30);

for (int i = 0; i < numbers.size(); i++) {
    System.out.println(numbers.get(i));
}
```

Or an enhanced `for` loop, which is usually preferred for a LinkedList:

```java
for (Integer number : numbers) {
    System.out.println(number);
}
```

Both print:

```text
10
20
30
```

> **Performance note:** Calling `get(i)` in a loop is slow on a LinkedList — each call walks from the head to index `i`, making the whole loop O(n²). The enhanced `for` loop walks the nodes once, in O(n). Prefer it when you do not need indexes.

---

## 6. ArrayList vs LinkedList

Both classes implement the `List` interface, so they share methods like `add()`, `get()`, `remove()`, and `size()` — but they store data very differently.

| Feature | ArrayList | LinkedList |
|---|---|---|
| Internal structure | Resizable array | Doubly linked nodes |
| Access by index `get(i)` | Fast — O(1) | Slow — O(n), walks the nodes |
| Add/remove at the end | Fast — O(1) amortized | Fast — O(1) |
| Add/remove at the beginning | Slow — O(n), shifts elements | Fast — O(1) |
| Memory | One continuous block | Extra memory per node for references |
| Best for | Frequent random access | Frequent insertions/deletions at the ends |

**Rule of thumb:** if your code mostly reads elements by index, use `ArrayList`. If it mostly adds and removes at the beginning or end — like a queue of patients waiting for a lab test — `LinkedList` is a natural fit.

---

## 7. Implement Your Own LinkedList

Using Java's built-in class is not enough for interviews — you should also be able to build a simple singly linked list yourself.

```java
class Node {
    int data;
    Node next;

    Node(int data) {
        this.data = data;
        this.next = null;
    }
}

class MyLinkedList {
    Node head;

    // Add a value at the end
    public void add(int data) {
        Node newNode = new Node(data);

        if (head == null) {
            head = newNode;
            return;
        }

        Node current = head;
        while (current.next != null) {
            current = current.next;
        }
        current.next = newNode;
    }

    // Display all values
    public void display() {
        Node current = head;

        while (current != null) {
            System.out.print(current.data + " -> ");
            current = current.next;
        }

        System.out.println("null");
    }

    // Search for a value
    public boolean search(int target) {
        Node current = head;

        while (current != null) {
            if (current.data == target) {
                return true;
            }
            current = current.next;
        }

        return false;
    }

    public static void main(String[] args) {
        MyLinkedList list = new MyLinkedList();

        list.add(10);
        list.add(20);
        list.add(30);

        list.display();

        System.out.println(list.search(20));
        System.out.println(list.search(50));
    }
}
```

Output:

```text
10 -> 20 -> 30 -> null
true
false
```

### Understand how `add()` works

Initially, the list is empty:

```text
head = null
```

After `list.add(10)`, the new node becomes the head:

```text
head
 |
 v
[10 | null]
```

After `list.add(20)`, the walk reaches the last node (`10`) and links the new node after it:

```text
head
 |
 v
[10 | next] -> [20 | null]
```

After `list.add(30)`:

```text
[10] -> [20] -> [30] -> null
```

The `head` reference always points to the first node. Every operation — display, search, add at the end — starts at `head` and follows the `next` references. Lose the head, and you lose the whole list.

---

## 8. Time Complexity

| Operation | Singly LinkedList |
|---|---|
| Access by index | O(n) |
| Search | O(n) |
| Insert at the beginning | O(1) |
| Insert at the end (without a tail reference) | O(n) |
| Insert at the end (with a tail reference) | O(1) |
| Delete the first node | O(1) |

Remember: Big O tells us how the amount of work grows as the number of elements increases. A LinkedList trades fast index access for fast changes at the front of the list.

> **Advice:** Spend extra time understanding `head`, `next`, and how nodes connect. Once you understand these three concepts, implementing a LinkedList becomes much easier.

---

## Homework

Try these six problems. Use Java code, not just the expected output.

### Problem 1 — Create a LinkedList

Create a `LinkedList<Integer>` containing `10, 20, 30, 40, 50`. Print all values using an enhanced `for` loop.

### Problem 2 — Add Elements

Start with the list `[20, 30, 40]`. Add `10` at the beginning and `50` at the end.

Expected:

```text
[10, 20, 30, 40, 50]
```

### Problem 3 — Remove Elements

Start with the list `[10, 20, 30, 40, 50]`. Remove the first and last elements.

Expected:

```text
[20, 30, 40]
```

### Problem 4 — Search

Search for `30` in the list `[10, 20, 30, 40, 50]`.

Expected:

```text
Found
```

### Problem 5 — Implement Your Own LinkedList

Using the `Node` class, implement `add(int data)` and `display()`.

Expected:

```text
10 -> 20 -> 30 -> null
```

### Problem 6 — Count Nodes

Using your own LinkedList, write a method:

```java
public int countNodes()
```

Expected answer for `10 -> 20 -> 30 -> null`:

```text
3
```

---

## Mini Quiz

1. What does a node contain in a singly linked list?
   - A. Only data
   - B. Data and a `next` reference
   - C. Only an index

2. What does `head` represent?
   - A. The last node
   - B. The first node
   - C. The total number of nodes

3. What is the time complexity of accessing a LinkedList element by index?
   - A. O(1)
   - B. O(n)
   - C. O(log n)

4. Which Java collection is implemented as a doubly linked list?
   - A. `ArrayList`
   - B. `LinkedList`
   - C. `HashMap`

5. What is the time complexity of inserting at the beginning of a singly linked list when you have the `head`?
   - A. O(1)
   - B. O(n)
   - C. O(n²)

<details>
<summary>Answer Key</summary>

1. **B** — A singly linked node stores data and a reference to the next node.
2. **B** — `head` points to the first node.
3. **B** — The list must be traversed to reach the requested index.
4. **B** — Java's `LinkedList` uses previous and next references.
5. **A** — Create a node, point it to the old head, then update `head`.

</details>

---

## Summary / Key Takeaways

- A LinkedList stores data in **nodes** connected by references; nodes do not need to sit next to each other in memory.
- A singly linked node holds `data` and `next`; the last node's `next` is `null`, and `head` always points to the first node.
- Java's built-in `LinkedList` is **doubly** linked and offers efficient `addFirst()`, `addLast()`, `removeFirst()`, and `removeLast()` — ideal for queue-like workloads such as a patient queue.
- Access by index is O(n) on a LinkedList but O(1) on an `ArrayList`; choose the structure that matches how your code actually uses the data.
- Being able to implement `add()`, `display()`, and `search()` on your own `Node` class is a core interview skill.

### Completion Checklist

- [ ] Understand how a LinkedList works
- [ ] Understand nodes and references (`data` and `next`)
- [ ] Create a `LinkedList` in Java with the correct generic type
- [ ] Add, remove, and access elements, including at both ends
- [ ] Traverse a LinkedList efficiently
- [ ] Compare `ArrayList` and LinkedList
- [ ] Implement a simple LinkedList manually

**Next:** [Day 10 →](day-10-stack-and-queue.md)
