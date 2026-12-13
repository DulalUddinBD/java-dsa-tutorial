# Day 15 — Collections Framework and Iterator

Today we learn how Java manages different types of data using the **Java Collections Framework (JCF)**.

You have already learned `ArrayList`, `LinkedList`, `Stack`, `Queue`, `HashMap`, and `HashSet`. Today we connect them: how these collections relate to each other, when to use each one, and how to traverse them using an `Iterator`.

## Learning Objectives

By the end of this lesson, you will be able to:

- Explain the main interfaces of the Java Collections Framework: `List`, `Set`, `Queue`, and `Map`
- Choose the correct collection for a given requirement
- Program to an interface (e.g. `List<String> names = new ArrayList<>();`)
- Traverse a collection using an `Iterator`
- Remove elements safely during traversal using `iterator.remove()`

## 1. What Is the Java Collections Framework?

Imagine a hospital system managing different types of information: patient lists, doctor lists, sample numbers, patient ID and name records, and patient waiting queues. Java provides ready-made data structures to manage these records. This set of interfaces and classes is called the **Java Collections Framework**.

```text
Iterable
└── Collection
    ├── List  (ordered, duplicates allowed)
    │   ├── ArrayList
    │   └── LinkedList
    ├── Set   (unique values)
    │   ├── HashSet
    │   ├── LinkedHashSet
    │   └── TreeSet
    └── Queue (processing order)
        ├── LinkedList
        └── PriorityQueue

Map (separate from Collection)
├── HashMap
├── LinkedHashMap
└── TreeMap
```

**Important interview point:** `Map` is part of the Java Collections Framework, but it does **not** extend the `Collection` interface — it stores key-value pairs, not single elements.

## 2. List — When You Need Ordered Data

A `List`:

- Maintains an element sequence (insertion order)
- Allows duplicate values
- Supports index-based access

Example: a patient registration list.

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {

        List<String> patients = new ArrayList<>();

        patients.add("Rahim");
        patients.add("Karim");
        patients.add("Rahim");

        System.out.println(patients);
        System.out.println(patients.get(0));
    }
}
```

Output:

```text
[Rahim, Karim, Rahim]
Rahim
```

Common implementations:

- `ArrayList` — fast index access; the usual default choice.
- `LinkedList` — useful for linked-list operations, and also implements `Queue`.

Notice the declaration style: `List<String> patients = new ArrayList<>();` — the variable type is the **interface**, not the class. This is called *programming to an interface*, and it lets you change the implementation later without changing the rest of your code.

## 3. Set — When You Need Unique Data

A `Set` does not allow duplicate elements. Example: unique laboratory sample numbers.

```java
import java.util.HashSet;
import java.util.Set;

public class Main {
    public static void main(String[] args) {

        Set<String> samples = new HashSet<>();

        samples.add("S001");
        samples.add("S002");
        samples.add("S001");
        samples.add("S003");

        System.out.println(samples);
    }
}
```

Possible output:

```text
[S001, S002, S003]
```

Common implementations:

| Class | Behaviour |
| --- | --- |
| `HashSet` | No guaranteed order |
| `LinkedHashSet` | Maintains insertion order |
| `TreeSet` | Maintains sorted order |

## 4. Queue — When You Need Processing Order

A `Queue` generally follows FIFO: First In, First Out. Example: a hospital patient waiting line.

```java
import java.util.LinkedList;
import java.util.Queue;

public class Main {
    public static void main(String[] args) {

        Queue<String> patients = new LinkedList<>();

        patients.offer("Rahim");
        patients.offer("Karim");
        patients.offer("Salma");

        System.out.println(patients.poll());
        System.out.println(patients);
    }
}
```

Output:

```text
Rahim
[Karim, Salma]
```

Remember:

- `offer()` — add an element.
- `poll()` — remove and return the first element (returns `null` if empty).
- `peek()` — view the first element without removing it.

## 5. Map — When You Need Key-Value Data

Example: Patient ID → Patient Name.

```java
import java.util.HashMap;
import java.util.Map;

public class Main {
    public static void main(String[] args) {

        Map<Integer, String> patients = new HashMap<>();

        patients.put(101, "Rahim");
        patients.put(102, "Karim");

        System.out.println(patients.get(101));
    }
}
```

Output:

```text
Rahim
```

Remember: a `Map` stores key-value pairs, and keys are unique.

## 6. What Is an Iterator?

An `Iterator` helps you visit collection elements one by one. Think about a patient list: you want to visit each patient record from beginning to end. Java provides the `Iterator` interface for this purpose.

### Basic Iterator example

```java
import java.util.ArrayList;
import java.util.Iterator;

public class Main {
    public static void main(String[] args) {

        ArrayList<String> patients = new ArrayList<>();

        patients.add("Rahim");
        patients.add("Karim");
        patients.add("Salma");

        Iterator<String> iterator = patients.iterator();

        while (iterator.hasNext()) {
            String patient = iterator.next();
            System.out.println(patient);
        }
    }
}
```

Output:

```text
Rahim
Karim
Salma
```

Understand these three methods:

| Method | Meaning |
| --- | --- |
| `iterator()` | Creates an Iterator |
| `hasNext()` | Checks whether another element exists |
| `next()` | Returns the next element |

**Easy explanation:**

- `hasNext()` asks: is another patient available?
- `next()` says: give me the next patient.

## 7. Remove Elements Using Iterator

This is particularly important for Java interviews. Suppose you want to remove patients whose names start with `"R"`:

```java
import java.util.ArrayList;
import java.util.Iterator;

public class Main {
    public static void main(String[] args) {

        ArrayList<String> patients = new ArrayList<>();

        patients.add("Rahim");
        patients.add("Karim");
        patients.add("Rashid");
        patients.add("Salma");

        Iterator<String> iterator = patients.iterator();

        while (iterator.hasNext()) {
            String name = iterator.next();

            if (name.startsWith("R")) {
                iterator.remove();
            }
        }

        System.out.println(patients);
    }
}
```

Output:

```text
[Karim, Salma]
```

**Why use `iterator.remove()`?** Removing elements directly from an `ArrayList` inside an enhanced for loop can cause a `ConcurrentModificationException`, because the list changes while it is being traversed.

Incorrect:

```java
for (String name : patients) {
    if (name.startsWith("R")) {
        patients.remove(name); // ConcurrentModificationException
    }
}
```

Correct:

```java
Iterator<String> iterator = patients.iterator();

while (iterator.hasNext()) {
    String name = iterator.next();

    if (name.startsWith("R")) {
        iterator.remove();
    }
}
```

## 8. Iterator vs Enhanced For Loop

| Feature | Iterator | Enhanced for |
| --- | --- | --- |
| Read elements | Yes | Yes |
| Remove safely while traversing | Yes, using `remove()` | No |
| Simple traversal | Good | Very easy |
| Explicit control | More | Less |

Use the enhanced for loop when you only need to read elements. Use an `Iterator` when you need to remove elements during traversal. (Behind the scenes, the enhanced for loop uses an Iterator for you — it just doesn't give you access to `remove()`.)

## 9. Quick Revision — Which Collection Should You Use?

| Requirement | Recommended collection |
| --- | --- |
| Store patient names in order | `ArrayList` |
| Store unique sample IDs | `HashSet` |
| Store patient ID and name | `HashMap` |
| Process patients in FIFO order | `Queue` |
| Maintain sorted unique values | `TreeSet` |
| Maintain insertion order of unique values | `LinkedHashSet` |

## Homework

### Problem 1 — ArrayList

Create an `ArrayList` containing `Rahim, Karim, Salma, Jamal` and print all names using an enhanced for loop.

### Problem 2 — HashSet

Create a HashSet with `10, 20, 30, 10, 40, 20, 50` and print the number of unique values. Expected answer: `5`.

### Problem 3 — HashMap

Create a HashMap with `101 → Rahim`, `102 → Karim`, `103 → Salma`. Print all patient IDs and names using `entrySet()`.

### Problem 4 — Queue

Add patients `Rahim, Karim, Salma, Jamal` to a Queue. Serve two patients (using `poll()`) and print the remaining queue. Expected output:

```text
[Salma, Jamal]
```

### Problem 5 — Iterator

Given:

```java
ArrayList<Integer> numbers = new ArrayList<>();

numbers.add(10);
numbers.add(15);
numbers.add(20);
numbers.add(25);
numbers.add(30);
```

Use an Iterator to remove all odd numbers. Expected output:

```text
[10, 20, 30]
```

### Problem 6 — Interview question

What is the difference between these two declarations?

```java
List<String> names = new ArrayList<>();
Map<Integer, String> patients = new HashMap<>();
```

Explain why we use `List` and `Map` on the left side instead of their implementation classes.

## Mini Quiz

1. Which interface allows duplicate elements and maintains a sequence?
   - A. Set
   - B. List
   - C. Map

2. Which interface stores key-value pairs?
   - A. Queue
   - B. Set
   - C. Map

3. Which method checks whether an Iterator has another element?
   - A. `next()`
   - B. `hasNext()`
   - C. `remove()`

4. Which method safely removes the current element using an Iterator?
   - A. `iterator.remove()`
   - B. `list.delete()`
   - C. `iterator.clear()`

5. Which collection maintains unique values in sorted order?
   - A. HashSet
   - B. ArrayList
   - C. TreeSet

<details>
<summary>Answer Key</summary>

1. **B** — List maintains an ordered sequence and allows duplicates.
2. **C** — Map stores values using unique keys.
3. **B** — `hasNext()` returns true if another element exists.
4. **A** — `Iterator.remove()` removes the last element returned by `next()`.
5. **C** — TreeSet stores unique elements in sorted order.

</details>

## Summary / Key Takeaways

- **List** — ordered, duplicates allowed (`ArrayList`, `LinkedList`).
- **Set** — unique values (`HashSet`, `LinkedHashSet`, `TreeSet`).
- **Queue** — FIFO processing order (`offer` / `poll` / `peek`).
- **Map** — key-value pairs; part of the framework but does not extend `Collection`.
- Declare variables with the interface type: `List<String> names = new ArrayList<>();`
- **Iterator** traverses any collection with `hasNext()` / `next()`, and `iterator.remove()` is the safe way to delete while traversing.

**Today's target:** explain List, Set, Queue and Map, choose the correct collection for a problem, traverse a collection using Iterator, and remove elements safely using `iterator.remove()`.

**Next:** [Day 16 → DSA Problem Solving](day-16-dsa-problem-solving.md) — frequency counting, duplicate detection and Two Sum, combining ArrayList, HashMap, HashSet and Big O into practical coding interview problems.
