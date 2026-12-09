# Day 6 — Arrays in Java

> **Level:** DSA Foundation — Beginner

Today we start one of the most important topics in Data Structures and Algorithms: **arrays**. Arrays are used everywhere in Java development — in hospital systems, Laboratory Information Systems (LIS), database processing, and interview problems.

## Learning Objectives

By the end of this lesson, you will be able to:

- Explain what an array is and why it is useful
- Declare and initialize arrays of different data types
- Use array indexing correctly (and avoid `ArrayIndexOutOfBoundsException`)
- Access and update array elements
- Traverse an array with a `for` loop and an enhanced `for` loop
- Calculate the sum and average of array elements
- Find the maximum and minimum values in an array
- Count elements that match a condition
- Search for an element using linear search

---

## 1. What Is an Array?

An **array** is a collection of multiple values of the same type stored under a single variable name.

### Real-life example: patient registration

Imagine a hospital has five patients waiting for registration. Without an array, you need a separate variable for each patient:

```java
int patient1 = 101;
int patient2 = 102;
int patient3 = 103;
int patient4 = 104;
int patient5 = 105;
```

This becomes unmanageable when you have 1,000 patients. With an array, all five patient IDs live in one variable:

```java
int[] patients = {101, 102, 103, 104, 105};
```

Each element has a position called an **index**. Java array indexing starts at `0`.

> **Important:** The first element is at index `0`, not index `1`.

| Index | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| Value | 101 | 102 | 103 | 104 | 105 |

---

## 2. Declare and Initialize an Array

There are two common ways.

**Method 1 — declare and initialize together:**

```java
int[] numbers = {10, 20, 30, 40, 50};
```

**Method 2 — declare first, assign later:**

```java
int[] numbers = new int[5];

numbers[0] = 10;
numbers[1] = 20;
numbers[2] = 30;
numbers[3] = 40;
numbers[4] = 50;
```

Here:

- `int[]` means an integer array.
- `numbers` is the array variable.
- `new int[5]` creates space for five integers (all initialized to `0`).

### Other data types

```java
String[] names = {"Rahim", "Karim", "Hasan"};

double[] prices = {100.50, 200.75, 300.00};

boolean[] statuses = {true, false, true};
```

---

## 3. Array Indexing

Consider:

```java
int[] numbers = {10, 20, 30, 40, 50};
```

| Index | Value |
|---|---|
| 0 | 10 |
| 1 | 20 |
| 2 | 30 |
| 3 | 40 |
| 4 | 50 |

Access elements by index:

```java
System.out.println(numbers[0]); // 10
System.out.println(numbers[2]); // 30
System.out.println(numbers[4]); // 50
```

### Array length

```java
System.out.println(numbers.length); // 5
```

Remember:

- `length` gives the number of elements.
- The last valid index is always `length - 1`.

For five elements, the last index is `4`. Trying to access `numbers[5]` throws an `ArrayIndexOutOfBoundsException`.

---

## 4. Update an Array Element

You can change an existing value using its index:

```java
int[] marks = {70, 80, 90, 60, 85};

// Update the second element
marks[1] = 95;

System.out.println(marks[1]); // 95
```

The original value `80` is replaced with `95`.

---

## 5. Traverse an Array with a `for` Loop

Visiting every element of an array — **traversal** — is one of the most important DSA techniques. Almost every array problem starts with it.

```java
int[] numbers = {10, 20, 30, 40, 50};

for (int i = 0; i < numbers.length; i++) {
    System.out.println(numbers[i]);
}
```

Output:

```text
10
20
30
40
50
```

Notice the loop condition: `i < numbers.length`. Because the last valid index is `length - 1`, the loop stops at exactly the right moment.

### Enhanced `for` loop (for-each)

When you do not need the index, the enhanced `for` loop is shorter:

```java
for (int number : numbers) {
    System.out.println(number);
}
```

Use the traditional loop when you need the index (for searching, updating, or working with positions), and the enhanced loop when you only need the values.

---

## 6. Calculate the Sum of Array Elements

Keep a running total as you traverse:

```java
int[] numbers = {10, 20, 30, 40, 50};

int sum = 0;

for (int i = 0; i < numbers.length; i++) {
    sum = sum + numbers[i];
}

System.out.println("Total = " + sum); // Total = 150
```

---

## 7. Calculate the Average

The average is the sum divided by the number of elements. Cast to `double` so you do not lose the fractional part to integer division:

```java
int[] results = {45, 80, 35, 95, 60};

int sum = 0;

for (int i = 0; i < results.length; i++) {
    sum += results[i];
}

double average = (double) sum / results.length;

System.out.println("Average: " + average); // Average: 63.0
```

In a laboratory system, this is exactly how you would calculate, for example, the average test result value for a batch of samples.

---

## 8. Count Elements That Match a Condition

Combine traversal with a counter and an `if` statement. Here we count the even numbers:

```java
int[] numbers = {11, 20, 33, 40, 55, 60, 70};

int count = 0;

for (int i = 0; i < numbers.length; i++) {
    if (numbers[i] % 2 == 0) {
        count++;
    }
}

System.out.println("Even count = " + count); // Even count = 4
```

The same pattern counts odd numbers, positive numbers, values above a threshold (such as abnormal lab results that need flagging), and so on — only the condition changes.

---

## 9. Find the Maximum Value

Start by assuming the first element is the maximum, then compare every remaining element against it:

```java
int[] results = {45, 80, 35, 95, 60};

int max = results[0];

for (int i = 1; i < results.length; i++) {
    if (results[i] > max) {
        max = results[i];
    }
}

System.out.println("Maximum: " + max); // Maximum: 95
```

### Understand the logic

| Current element | Previous max | New max |
|---|---|---|
| 80 | 45 | 80 |
| 35 | 80 | 80 |
| 95 | 80 | 95 |
| 60 | 95 | 95 |

> **Why initialize with `results[0]`?** The first element is our initial best candidate. This also works correctly when all array values are negative — initializing `max` to `0` would give the wrong answer in that case.

---

## 10. Find the Minimum Value

The same logic works for the minimum — only the comparison changes:

```java
int[] results = {45, 80, 35, 95, 60};

int min = results[0];

for (int i = 1; i < results.length; i++) {
    if (results[i] < min) {
        min = results[i];
    }
}

System.out.println("Minimum: " + min); // Minimum: 35
```

- Maximum uses `>` — replace `max` when you find something **larger**.
- Minimum uses `<` — replace `min` when you find something **smaller**.

---

## 11. Search for an Element (Linear Search)

To find a value, check the elements one by one until you find the target:

```java
int[] numbers = {10, 20, 30, 40, 50};
int target = 30;

int foundIndex = -1;

for (int i = 0; i < numbers.length; i++) {
    if (numbers[i] == target) {
        foundIndex = i;
        break;
    }
}

if (foundIndex != -1) {
    System.out.println("Found at index: " + foundIndex);
} else {
    System.out.println("Not Found");
}
```

Output:

```text
Found at index: 2
```

The algorithm checks elements one by one until it finds the target. This is called **linear search**, and its worst-case time complexity is **O(n)** — in the worst case, it may need to check every element. Day 7 explores searching in much more detail.

---

## 12. Important Array Concepts for Interviews

| Concept | Meaning |
|---|---|
| Array | A collection of elements of the same type |
| Index | The position of an element |
| Length | The total number of elements |
| Traversal | Visiting every element |
| Searching | Finding a particular element |
| Updating | Changing an element |
| Maximum | Finding the largest value |
| Minimum | Finding the smallest value |

> **Important:** Java arrays have a **fixed size** after creation. You cannot increase their length directly. In Day 8 you will learn about `ArrayList`, which can grow dynamically.

> **Advice for Java developers:** Don't just memorize these solutions. Understand how the index changes, how the loop moves, and how variables store intermediate results — that understanding is what interviews actually test.

---

## Homework

Write the Java code for each problem yourself.

### Problem 1 — Print All Elements

Given:

```java
int[] numbers = {5, 10, 15, 20, 25};
```

Print all elements using a traditional `for` loop.

Expected output:

```text
5 10 15 20 25
```

### Problem 2 — Calculate Sum

Given:

```java
int[] numbers = {10, 20, 30, 40, 50};
```

Calculate the total sum.

Expected output:

```text
Total = 150
```

### Problem 3 — Find Maximum

Given:

```java
int[] numbers = {25, 70, 15, 90, 45};
```

Find the maximum number.

Expected output:

```text
Maximum = 90
```

### Problem 4 — Count Even Numbers

Given:

```java
int[] numbers = {11, 20, 33, 40, 55, 60, 70};
```

Count the even numbers.

Expected output:

```text
Even count = 4
```

### Problem 5 — Search an Element

Given:

```java
int[] numbers = {10, 20, 30, 40, 50};
int search = 40;
```

Find the index of `40`.

Expected output:

```text
Found at index: 3
```

If the element doesn't exist, print:

```text
Not Found
```

### Problem 6 — Reverse an Array (Logic Challenge)

Given:

```java
int[] numbers = {10, 20, 30, 40, 50};
```

Print the elements in reverse order.

Expected output:

```text
50 40 30 20 10
```

*Hint:*

```java
for (int i = numbers.length - 1; i >= 0; i--) {
    // Your code here
}
```

---

## Mini Quiz

Try answering without executing the code.

1. What is the first index of a Java array?
   - A. 0
   - B. 1
   - C. -1
   - D. 2

2. What is the output of this code?
   ```java
   int[] a = {10, 20, 30};
   System.out.println(a[1]);
   ```
   - A. 10
   - B. 20
   - C. 30
   - D. 1

3. What is the length of this array?
   ```java
   int[] a = {5, 10, 15, 20};
   ```
   - A. 3
   - B. 4
   - C. 5
   - D. 20

4. What is the last valid index of an array?
   - A. `length`
   - B. `length + 1`
   - C. `length - 1`
   - D. `0`

5. What is the time complexity of linear search in the worst case?
   - A. O(1)
   - B. O(n)
   - C. O(n²)
   - D. O(log n)

<details>
<summary>Answer Key</summary>

1. **A** — Java array indexing starts at zero.
2. **B** — Index 1 contains 20.
3. **B** — There are four elements.
4. **C** — The last index is always `length - 1`.
5. **B** — Linear search may inspect all `n` elements.

</details>

---

## Summary / Key Takeaways

- An array stores many values of the same type under one name; indexes start at `0` and the last valid index is `length - 1`.
- Traversal with a loop is the foundation of nearly every array algorithm.
- Sum, average, counting, maximum, and minimum are all variations of one pattern: traverse, test, and update a variable.
- Initialize `max`/`min` with the first element, not with `0`, so your code works for negative values too.
- Linear search checks elements one by one and is O(n) in the worst case.
- Arrays have a fixed size — `ArrayList` (Day 8) removes that limitation.

### Completion Checklist

- [ ] Understand arrays and indexing
- [ ] Declare and initialize arrays
- [ ] Access and update elements
- [ ] Traverse arrays using loops
- [ ] Calculate sum and average
- [ ] Find maximum and minimum
- [ ] Count even and odd numbers
- [ ] Understand linear search

**Next:** [Day 7 →](day-07-array-problem-solving-and-searching.md)
