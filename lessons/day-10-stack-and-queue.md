# Day 10 — Stack and Queue

Two of the most useful data structures in Java are the **Stack** and the **Queue**. They appear everywhere — in undo features, browser history, patient registration systems, print queues, and technical interviews. In this lesson you will learn how each one works, how to use them in Java, and when to choose one over the other.

## Learning Objectives

By the end of this lesson, you will be able to:

- Explain LIFO (Stack) and FIFO (Queue) in your own words
- Use `push()`, `pop()`, and `peek()` on a stack
- Use `offer()`, `poll()`, and `peek()` on a queue
- Implement both a stack and a queue using `ArrayDeque`
- Compare Stack vs Queue and state the time complexity of their main operations

## 1. What Is a Stack?

Imagine a stack of hospital patient files placed on a desk. You put one file on top of another. When you need a file, you take the top one first.

This is called **LIFO — Last In, First Out**: the last item added is the first item removed.

```text
30  <- Top    (added last, removed first)
20
10  <- Bottom (added first, removed last)
```

### Core Stack Operations

| Method | Purpose |
| --- | --- |
| `push()` | Add an element to the top |
| `pop()` | Remove and return the top element |
| `peek()` | View the top element without removing it |
| `isEmpty()` | Check whether the stack is empty |
| `size()` | Get the number of elements |

## 2. Stack in Java

Java provides a `Stack` class in `java.util`:

```java
import java.util.Stack;

public class Main {
    public static void main(String[] args) {
        Stack<Integer> stack = new Stack<>();

        // Add elements
        stack.push(10);
        stack.push(20);
        stack.push(30);

        System.out.println(stack);                    // [10, 20, 30]
        System.out.println("Top: " + stack.peek());   // Top: 30
        System.out.println("Removed: " + stack.pop()); // Removed: 30
        System.out.println("Updated Stack: " + stack); // Updated Stack: [10, 20]
    }
}
```

Output:

```text
[10, 20, 30]
Top: 30
Removed: 30
Updated Stack: [10, 20]
```

> **Key difference:** `peek()` returns the top value but does **not** remove it. `pop()` returns the top value **and** removes it.

### Avoiding `EmptyStackException`

Before calling `pop()` or `peek()`, always check that the stack is not empty:

```java
if (!stack.isEmpty()) {
    System.out.println(stack.pop());
} else {
    System.out.println("Stack is empty");
}
```

## 3. Practical Example — Undo Operation

Think about a text editor. You type `Hello`, then `Java`, then `Developer`. If you press Undo, the **last** operation is reversed first — classic stack behaviour.

```java
import java.util.Stack;

public class UndoExample {
    public static void main(String[] args) {
        Stack<String> actions = new Stack<>();

        actions.push("Type Hello");
        actions.push("Type Java");
        actions.push("Type Developer");

        System.out.println("Undo: " + actions.pop()); // Undo: Type Developer
        System.out.println("Undo: " + actions.pop()); // Undo: Type Java
        System.out.println("Undo: " + actions.pop()); // Undo: Type Hello
    }
}
```

**Where stacks are used:**

- Undo / Redo operations
- Browser back-button history (simplified model)
- Function call management (the call stack)
- Expression evaluation
- Parentheses / bracket validation

## 4. What Is a Queue?

Imagine patients waiting for registration at a hospital reception. The first patient who arrives is served first.

This is called **FIFO — First In, First Out**: the first item added is the first item removed.

```text
Front -> [101] [102] [103] [104] <- Rear
          served first
```

Patient 101 arrived first, so patient 101 is served first.

### Core Queue Operations

| Method | Purpose |
| --- | --- |
| `offer()` | Add an element to the rear |
| `poll()` | Remove and return the front element |
| `peek()` | View the front element without removing it |
| `isEmpty()` | Check whether the queue is empty |
| `size()` | Get the number of elements |

## 5. Queue in Java

In Java, `Queue` is an interface. Common implementations are `LinkedList` and `ArrayDeque`. We start with `LinkedList` because it makes the concept easy to follow:

```java
import java.util.LinkedList;
import java.util.Queue;

public class Main {
    public static void main(String[] args) {
        Queue<Integer> queue = new LinkedList<>();

        // Add patients
        queue.offer(101);
        queue.offer(102);
        queue.offer(103);

        System.out.println(queue);                      // [101, 102, 103]
        System.out.println("Front: " + queue.peek());   // Front: 101
        System.out.println("Served: " + queue.poll());  // Served: 101
        System.out.println("Updated Queue: " + queue);  // Updated Queue: [102, 103]
    }
}
```

### `offer` / `poll` / `peek` vs `add` / `remove` / `element`

| Method | Behaviour on failure / empty queue |
| --- | --- |
| `offer()` | Returns `false` if insertion fails |
| `add()` | Throws an exception if insertion fails |
| `poll()` | Returns `null` |
| `remove()` | Throws an exception |
| `peek()` | Returns `null` |
| `element()` | Throws an exception |

For beginner-friendly queue programming, `offer()`, `poll()`, and `peek()` are the safer choices.

## 6. Practical Example — Hospital Patient Queue

```java
import java.util.LinkedList;
import java.util.Queue;

public class PatientQueue {
    public static void main(String[] args) {
        Queue<String> patients = new LinkedList<>();

        // Patients arrive
        patients.offer("Rahim");
        patients.offer("Karim");
        patients.offer("Salma");

        System.out.println("Waiting Patients: " + patients); // [Rahim, Karim, Salma]

        String patient = patients.poll();
        System.out.println("Now Serving: " + patient);       // Now Serving: Rahim
        System.out.println("Remaining: " + patients);        // Remaining: [Karim, Salma]
        System.out.println("Next Patient: " + patients.peek()); // Next Patient: Karim
    }
}
```

This is exactly how a real registration desk works: patients are served in arrival order, and no one jumps the line. The same pattern is used for laboratory sample queues, print queues, and appointment token systems.

## 7. Stack vs Queue

This comparison is very important for interviews:

| Feature | Stack | Queue |
| --- | --- | --- |
| Rule | LIFO — Last In, First Out | FIFO — First In, First Out |
| Insert | `push()` | `offer()` |
| Remove | `pop()` | `poll()` |
| View next | `peek()` | `peek()` |
| Real-life example | Undo operation, stack of patient files | Patient waiting line, sample processing line |

## 8. Stack and Queue Using `ArrayDeque` (Best Practice)

Although Java has a `Stack` class, **`ArrayDeque` is generally preferred** for new stack and queue implementations. It is faster, not synchronized, and provides a cleaner API.

### Stack using `ArrayDeque`

```java
import java.util.ArrayDeque;
import java.util.Deque;

public class StackExample {
    public static void main(String[] args) {
        Deque<Integer> stack = new ArrayDeque<>();

        stack.push(10);
        stack.push(20);
        stack.push(30);

        System.out.println(stack.pop());  // 30
        System.out.println(stack.peek()); // 20
    }
}
```

### Queue using `ArrayDeque`

```java
import java.util.ArrayDeque;
import java.util.Queue;

public class QueueExample {
    public static void main(String[] args) {
        Queue<Integer> queue = new ArrayDeque<>();

        queue.offer(10);
        queue.offer(20);
        queue.offer(30);

        System.out.println(queue.poll()); // 10
        System.out.println(queue.peek()); // 20
    }
}
```

> **Note:** `ArrayDeque` does not allow `null` elements.

## 9. Time Complexity

| Operation | Stack (`ArrayDeque`) | Queue (`ArrayDeque`) |
| --- | --- | --- |
| Insert | O(1) amortized | O(1) amortized |
| Remove | O(1) amortized | O(1) amortized |
| Peek | O(1) | O(1) |
| Search | O(n) | O(n) |

*Amortized O(1)* means the operation is constant time on average over a sequence of operations, even though occasional internal resizing may take longer.

## Homework

### Problem 1 — Stack Operations
Create a stack and insert `10, 20, 30, 40`. Then remove two elements.
Expected remaining stack: `[10, 20]`

### Problem 2 — Reverse a String Using a Stack
Input: `JAVA` → Expected output: `AVAJ`
*Hint: Push each character into the stack, then pop each character.*

### Problem 3 — Queue Operations
Insert patient IDs `101, 102, 103, 104`. Serve two patients.
Expected remaining queue: `[103, 104]`

### Problem 4 — Check Empty Stack
Create an empty stack. Check whether it is empty and print: `Stack is empty`

### Problem 5 — Patient Registration
Create a queue of patient names: `Rahim, Karim, Salma, Jamal`. Serve the first patient and print the remaining patients.
Expected:
```text
Now Serving: Rahim
Remaining: [Karim, Salma, Jamal]
```

### Problem 6 — Understand Stack vs Queue
Given the operations `Insert: 10, 20, 30` followed by removing one element — what will remain in a Stack, and what will remain in a Queue? Explain why.

## Mini Quiz

1. What does LIFO mean?
   - A. Last In, First Out
   - B. First In, First Out
   - C. Last In, Last Out

2. Which stack method removes the top element?
   - A. `peek()`
   - B. `push()`
   - C. `pop()`

3. What does FIFO mean?
   - A. Last In, First Out
   - B. First In, First Out
   - C. First In, Last Out

4. Which queue method removes and returns the front element?
   - A. `offer()`
   - B. `poll()`
   - C. `peek()`

5. Which Java class is generally preferred for new stack implementations?
   - A. `ArrayList`
   - B. `ArrayDeque`
   - C. `String`

<details>
<summary>Answer Key</summary>

1. **A** — A stack removes the most recently added element first.
2. **C** — `pop()` returns and removes the top element.
3. **B** — A queue removes the earliest added element first.
4. **B** — `poll()` removes and returns the front element, or `null` if the queue is empty.
5. **B** — `ArrayDeque` provides efficient stack operations and is generally preferred over the legacy `Stack` class.

</details>

## Summary / Key Takeaways

- **Stack = LIFO.** It uses `push()`, `pop()`, and `peek()`.
- **Queue = FIFO.** It uses `offer()`, `poll()`, and `peek()`.
- Always check `isEmpty()` before `pop()` / `peek()` on a stack, and handle a `null` return from `poll()` / `peek()` on a queue.
- `ArrayDeque` is a good general-purpose choice for both stacks and queues in modern Java.

**Next:** [Day 11 — Recursion →](day-11-recursion.md)
