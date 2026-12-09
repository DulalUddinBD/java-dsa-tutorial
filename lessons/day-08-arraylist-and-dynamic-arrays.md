# Day 8 — ArrayList & Dynamic Arrays

> **Level:** DSA Foundation — Beginner

In Day 6 and Day 7, you learned about arrays, searching, reversing, and finding duplicates. Today you will learn **ArrayList** — one of the most useful Java collections for DSA and real-world application development.

## Learning Objectives

By the end of this lesson, you will be able to:

- Explain why a fixed-size array is sometimes not enough
- Create an `ArrayList` and use its core methods: `add()`, `get()`, `set()`, `remove()`, `size()`, `contains()`, `indexOf()`, `isEmpty()`, and `clear()`
- Explain wrapper classes, autoboxing, and unboxing
- Traverse an `ArrayList` with a traditional `for` loop and an enhanced `for` loop
- Find the maximum and minimum values in an `ArrayList`
- Explain the difference between `remove(int index)` and `remove(Object value)`
- Remove duplicate values while preserving order
- Compare arrays and `ArrayList` and choose the right one

---

## 1. Why Do We Need ArrayList?

Think about a hospital system. You have an array containing patient IDs:

```java
int[] patientIds = new int[3];

patientIds[0] = 101;
patientIds[1] = 102;
patientIds[2] = 103;
```

Now another patient arrives. Can you add a fourth patient directly? **No** — the array has a fixed size of 3.

This is where `ArrayList` becomes useful:

| | Array | ArrayList |
|---|---|---|
| Elements | `101, 102, 103` | `101, 102, 103, 104` |
| Size behaviour | Fixed — cannot directly add another element | Dynamic — can add or remove elements |

> **Remember:** An `ArrayList` can grow and shrink dynamically.

---

## 2. Create an ArrayList

First, import the `ArrayList` class from `java.util`:

```java
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        ArrayList<Integer> numbers = new ArrayList<>();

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

### Why `Integer` instead of `int`?

Java collections store **objects**, not primitive types, so you write the wrapper class in the angle brackets: `ArrayList<Integer>`, not `ArrayList<int>`.

| Primitive | Wrapper class |
|---|---|
| `int` | `Integer` |
| `double` | `Double` |
| `float` | `Float` |
| `long` | `Long` |
| `boolean` | `Boolean` |
| `char` | `Character` |

These are called **wrapper classes**. Java automatically converts between primitive values and their wrapper objects in many situations — `numbers.add(10)` works even though `10` is an `int`. This automatic conversion is called **autoboxing** (primitive → object) and **unboxing** (object → primitive).

---

## 3. Important ArrayList Methods

These are the methods you should understand first:

| Method | Purpose | Example |
|---|---|---|
| `add()` | Add an element | `list.add(40)` |
| `get()` | Get an element | `list.get(0)` |
| `set()` | Update an element | `list.set(0, 50)` |
| `remove()` | Remove an element | `list.remove(0)` |
| `size()` | Get the total number of elements | `list.size()` |
| `contains()` | Check whether an element exists | `list.contains(20)` |
| `indexOf()` | Find the first index of an element | `list.indexOf(30)` |
| `isEmpty()` | Check whether the list is empty | `list.isEmpty()` |
| `clear()` | Remove all elements | `list.clear()` |

### Example

```java
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        ArrayList<Integer> numbers = new ArrayList<>();

        // Add
        numbers.add(10);
        numbers.add(20);
        numbers.add(30);

        // Get
        System.out.println(numbers.get(0)); // 10

        // Update
        numbers.set(1, 25);

        // Check
        System.out.println(numbers.contains(30)); // true

        // Remove
        numbers.remove(0);

        // Size
        System.out.println(numbers.size()); // 2

        System.out.println(numbers);
    }
}
```

Output:

```text
10
true
2
[25, 30]
```

---

## 4. Loop Through an ArrayList

You can use a traditional `for` loop or an enhanced `for` loop.

**Traditional `for` loop** — use this when you need the index:

```java
ArrayList<Integer> numbers = new ArrayList<>();

numbers.add(10);
numbers.add(20);
numbers.add(30);

for (int i = 0; i < numbers.size(); i++) {
    System.out.println(numbers.get(i));
}
```

Note the two differences from arrays: the loop limit is `numbers.size()` (a method call), and elements are read with `numbers.get(i)`, not `numbers[i]`.

**Enhanced `for` loop** — use this when you only need the values:

```java
for (Integer number : numbers) {
    System.out.println(number);
}
```

Both loops print:

```text
10
20
30
```

---

## 5. Find Maximum and Minimum in an ArrayList

The logic is the same as with arrays (Day 6) — only the way you read elements changes, from `numbers[i]` to `numbers.get(i)`.

```java
ArrayList<Integer> numbers = new ArrayList<>();

numbers.add(25);
numbers.add(70);
numbers.add(15);
numbers.add(90);
numbers.add(45);
```

Find the maximum:

```java
int max = numbers.get(0);

for (int i = 1; i < numbers.size(); i++) {
    if (numbers.get(i) > max) {
        max = numbers.get(i);
    }
}

System.out.println("Maximum: " + max); // Maximum: 90
```

Find the minimum:

```java
int min = numbers.get(0);

for (int i = 1; i < numbers.size(); i++) {
    if (numbers.get(i) < min) {
        min = numbers.get(i);
    }
}

System.out.println("Minimum: " + min); // Minimum: 15
```

---

## 6. Remove by Index vs Remove by Value

This is one of the most common `ArrayList` interview traps. Consider:

```java
ArrayList<Integer> numbers = new ArrayList<>();

numbers.add(10);
numbers.add(20);
numbers.add(30);

numbers.remove(1);
```

What will happen? The output is:

```text
[10, 30]
```

Here, `remove(1)` removes the element **at index 1** (the value `20`). But what if you want to remove the actual **value** `20`? Use:

```java
numbers.remove(Integer.valueOf(20));
```

### Why is this important?

`ArrayList` has two overloaded `remove` methods:

```java
remove(int index)      // remove by position
remove(Object value)   // remove by value
```

Therefore:

```java
numbers.remove(1);                   // Removes index 1
numbers.remove(Integer.valueOf(20)); // Removes value 20
```

Because `numbers` is an `ArrayList<Integer>`, a plain `int` argument always selects the index version. Wrapping the value with `Integer.valueOf(...)` selects the value version. This is a common Java interview question.

---

## 7. Remove Duplicate Values

Example input:

```java
ArrayList<Integer> numbers = new ArrayList<>();

numbers.add(10);
numbers.add(20);
numbers.add(10);
numbers.add(30);
numbers.add(20);
```

Expected result:

```text
[10, 20, 30]
```

One simple solution is to build a second `ArrayList` containing only values that are not already in it:

```java
ArrayList<Integer> uniqueNumbers = new ArrayList<>();

for (Integer number : numbers) {
    if (!uniqueNumbers.contains(number)) {
        uniqueNumbers.add(number);
    }
}

System.out.println(uniqueNumbers); // [10, 20, 30]
```

This preserves the original order of the first occurrences. The time complexity can be O(n²), because `contains()` may scan the list for every element. You will learn a faster solution using `HashSet` later in this tutorial.

In a laboratory system, the same idea prevents a sample ID from being processed twice when registrations arrive from more than one terminal.

---

## 8. Array vs ArrayList

| Feature | Array | ArrayList |
|---|---|---|
| Size | Fixed | Dynamic |
| Stores primitives directly | Yes | No (uses wrapper classes) |
| Add elements | By index, within capacity | `add()` |
| Remove elements | Manual shifting | `remove()` |
| Get size | `.length` | `.size()` |
| Access element | `arr[0]` | `list.get(0)` |
| Update element | `arr[0] = 20` | `list.set(0, 20)` |

Remember these differences:

```java
// Array
int[] arr = {10, 20, 30};
System.out.println(arr.length);
System.out.println(arr[0]);

// ArrayList
ArrayList<Integer> list = new ArrayList<>();
list.add(10);
list.add(20);
list.add(30);

System.out.println(list.size());
System.out.println(list.get(0));
```

---

## 9. Practical Example — Hospital Patient Management

Let's use what we learned in a real-world example: registering patients as they arrive and discharging them as they leave — a list whose size constantly changes.

```java
import java.util.ArrayList;

public class PatientManagement {
    public static void main(String[] args) {
        ArrayList<String> patients = new ArrayList<>();

        // Register patients
        patients.add("Rahim");
        patients.add("Karim");
        patients.add("Salma");

        // Display all patients
        System.out.println("Patient List:");
        for (String patient : patients) {
            System.out.println(patient);
        }

        // Register a new patient
        patients.add("Jamal");

        // Discharge a patient
        patients.remove("Karim");

        System.out.println("Total Patients: " + patients.size());
        System.out.println("Updated List: " + patients);
    }
}
```

Output:

```text
Patient List:
Rahim
Karim
Salma
Total Patients: 3
Updated List: [Rahim, Salma, Jamal]
```

This is the foundation of managing dynamic lists in Java applications — waiting lists, pending lab orders, and sample queues all work this way.

---

## Homework

Try to solve these problems yourself.

### Problem 1 — Create and Print an ArrayList

Create an `ArrayList<Integer>` containing `10, 20, 30, 40, 50`. Print all values using a `for` loop.

### Problem 2 — Calculate the Sum

Given an `ArrayList<Integer>` containing `10, 20, 30, 40`, calculate the sum.

Expected answer: `100`

### Problem 3 — Find the Maximum

Given the values `25, 70, 15, 90, 45` in an `ArrayList<Integer>`, find the maximum.

Expected answer: `90`

### Problem 4 — Remove a Specific Value

Given the list `[10, 20, 30, 40, 50]`, remove the **value** `30`.

Expected result:

```text
[10, 20, 40, 50]
```

### Problem 5 — Remove Duplicates

Given the list `[10, 20, 10, 30, 20, 40]`, remove the duplicates while preserving order.

Expected result:

```text
[10, 20, 30, 40]
```

### Problem 6 — Count Even Numbers

Given the list `[10, 15, 20, 25, 30, 35, 40]`, count the even numbers.

Expected answer: `4`

---

## Mini Quiz

1. Which method returns the number of elements in an `ArrayList`?
   - A. `length()`
   - B. `size()`
   - C. `count()`

2. What does `list.get(2)` return?
   - A. The element at index 2
   - B. The third element's index
   - C. The list size

3. What does `list.set(1, 50)` do?
   - A. Adds 50 at the end
   - B. Removes index 1
   - C. Replaces the value at index 1 with 50

4. How do you remove the `Integer` value 20 rather than index 20?
   - A. `remove(20)`
   - B. `remove(Integer.valueOf(20))`
   - C. `delete(20)`

5. Can an `ArrayList` grow dynamically?
   - A. Yes
   - B. No
   - C. Only once

<details>
<summary>Answer Key</summary>

1. **B** — `ArrayList` uses `size()`. Arrays use the `length` property.
2. **A** — `ArrayList` indexes start at 0, so index 2 is the third element.
3. **C** — `set()` updates an existing element.
4. **B** — Passing an `Integer` object selects `remove(Object)`, not `remove(int index)`.
5. **A** — `ArrayList` grows as elements are added.

</details>

---

## Summary / Key Takeaways

- Use `ArrayList` when the number of elements is not known in advance — it grows and shrinks dynamically, unlike a fixed-size array.
- Collections store objects, so use wrapper classes such as `Integer`; autoboxing and unboxing convert between primitives and wrappers automatically.
- The core methods are `add()`, `get()`, `set()`, `remove()`, and `size()` — you will use them in almost every upcoming DSA problem.
- `remove(1)` removes by **index**; `remove(Integer.valueOf(20))` removes by **value**. Confusing them is a classic bug and a classic interview question.
- Arrays use `.length` and `arr[i]`; `ArrayList` uses `.size()` and `list.get(i)`.

### Completion Checklist

- [ ] Explain why dynamic arrays are needed
- [ ] Create an `ArrayList` with the correct generic type
- [ ] Use `add()`, `get()`, `set()`, `remove()`, and `size()`
- [ ] Explain wrapper classes, autoboxing, and unboxing
- [ ] Traverse an `ArrayList` with both loop styles
- [ ] Find maximum and minimum values
- [ ] Distinguish remove-by-index from remove-by-value
- [ ] Remove duplicates while preserving order
- [ ] Compare arrays and `ArrayList`

**Next:** [Day 9 →](day-09-linkedlist.md)
