# Day 13 — Big O and Time Complexity

How fast is your algorithm — and how much slower will it get when the data grows from 10 records to 10,000? **Big O notation** is how developers answer that question. It is one of the most important topics in DSA and in Java interviews. In this lesson you will learn the four essential Big O types and how to calculate the complexity of Java code by reading its loops.

## Learning Objectives

By the end of this lesson, you will be able to:

- Explain what time complexity measures — and what it does not
- Identify O(1), O(log n), O(n), and O(n²) code on sight
- Compare how each complexity grows as input size increases
- Apply the basic rules for calculating Big O: drop constants and keep the dominant term
- Analyse loops, nested loops, and sequential code blocks

## 1. What Is Time Complexity?

Imagine you have 10 patient records and need to find patient ID `105`. You check each record one by one:

- If the patient is first, you need 1 check.
- If the patient is last, you need 10 checks.
- If there are 1,000 patients, you may need up to 1,000 checks.

**Time complexity** describes how the number of operations grows when the input size increases. **Big O notation** is the standard way to describe that growth.

> Big O does **not** measure seconds. It measures how the work scales. An O(n) algorithm on a slow machine can beat an O(n²) algorithm on a fast machine once the data is large enough — that is why growth rate matters more than raw speed.

We use `n` for the input size — for example, the number of patient records, test results, or elements in an array.

## 2. The Four Important Big O Types

### O(1) — Constant Time

The number of operations stays the same regardless of input size.

```java
int[] numbers = {10, 20, 30, 40, 50};
System.out.println(numbers[2]); // 30
```

Array index access takes constant time. Whether the array has 5 or 5,000 elements, accessing index `2` takes approximately the same time.

*Other O(1) examples: `push`/`pop` on a stack, `offer`/`poll` on a queue, getting the size of a collection.*

### O(n) — Linear Time

The number of operations grows in direct proportion to the input size.

```java
int[] numbers = {10, 20, 30, 40, 50};

for (int i = 0; i < numbers.length; i++) {
    System.out.println(numbers[i]);
}
```

If the array doubles in size, the loop does twice as much work. Searching an unsorted list of patient records for one ID is also O(n) in the worst case — you may have to check every record.

### O(n²) — Quadratic Time

A loop inside another loop, where both loops depend on `n`. Slow for large data.

```java
int[] numbers = {10, 20, 30, 40};

for (int i = 0; i < numbers.length; i++) {
    for (int j = 0; j < numbers.length; j++) {
        System.out.println(numbers[i] + " " + numbers[j]);
    }
}
```

With 4 elements this prints 16 pairs. With 1,000 elements it would print 1,000,000 pairs. Bubble Sort, Selection Sort, and Insertion Sort (average/worst case, from Day 12) are all O(n²).

### O(log n) — Logarithmic Time

The problem size is reduced by half in each step. Very efficient.

The classic example is **binary search** on a sorted array:

```java
import java.util.Arrays;

int[] numbers = {10, 20, 30, 40, 50, 60, 70, 80};
int target = 70;
int index = Arrays.binarySearch(numbers, target);
System.out.println(index); // 6
```

Instead of checking every element, binary search checks the middle element and eliminates half of the remaining search area each time. Searching 1,000 sorted records takes at most about 10 steps — not 1,000.

## 3. Comparing the Growth

Suppose `n = 1,000` elements:

| Big O | Approximate operations |
| --- | --- |
| O(1) | 1 |
| O(log n) | 10 |
| O(n) | 1,000 |
| O(n²) | 1,000,000 |

*(For O(log n) this assumes logarithm base 2. These are illustrative operation counts, not actual execution times.)*

Remember this order, from generally more efficient to less efficient as input size grows:

```text
O(1)  ->  O(log n)  ->  O(n)  ->  O(n²)
```

A hospital example makes this concrete: looking up a sample by its position in a rack is O(1); searching a sorted list of sample IDs with binary search is O(log n); scanning every pending report once is O(n); comparing every report against every other report (for example, a naive duplicate check) is O(n²) — and becomes painfully slow as the laboratory grows.

## 4. How to Calculate Big O from Java Code

### Example A — One statement: O(1)

```java
int age = 25;
System.out.println(age);
```

Only a fixed number of operations, no matter what. **Answer: O(1)**

### Example B — One loop: O(n)

```java
for (int i = 0; i < n; i++) {
    System.out.println(i);
}
```

The loop body runs `n` times. **Answer: O(n)**

### Example C — Two separate loops: still O(n)

```java
for (int i = 0; i < n; i++) {
    System.out.println(i);
}
for (int j = 0; j < n; j++) {
    System.out.println(j);
}
```

The loops run one after the other, so the total work is `n + n = 2n`. Big O drops constants: **Answer: O(n)**

### Example D — Nested loops: O(n²)

```java
for (int i = 0; i < n; i++) {
    for (int j = 0; j < n; j++) {
        System.out.println(i + " " + j);
    }
}
```

For each of the `n` outer iterations, the inner loop runs `n` times: `n × n`. **Answer: O(n²)**

### Example E — Loop + statement: keep the dominant term

```java
System.out.println("Start");          // O(1)
for (int i = 0; i < n; i++) {         // O(n)
    System.out.println(i);
}
```

The total is `O(1) + O(n)`. Big O keeps only the fastest-growing (dominant) term: **Answer: O(n)**

### The Two Rules to Remember

1. **Drop constants** — `2n`, `n + 5`, and `100n` are all O(n).
2. **Keep the dominant term** — in `n² + n + 1`, only `n²` matters for large `n`, so the answer is O(n²).

## 5. Best, Average, and Worst Case

Big O usually describes the **worst case** unless stated otherwise:

- **Best case** — the luckiest input (e.g. the patient record you want is first: 1 check).
- **Average case** — the typical input (the record is somewhere in the middle).
- **Worst case** — the unluckiest input (the record is last, or not present at all: `n` checks).

When an interviewer asks "What is the time complexity?", they almost always mean the worst case.

## Homework

For each problem, state the time complexity and explain your reasoning in one sentence.

### Problem 1
```java
int[] results = {72, 85, 90, 64};
System.out.println(results[0]);
```

### Problem 2
```java
for (int i = 0; i < n; i++) {
    System.out.println("Processing sample " + i);
}
```

### Problem 3
```java
for (int i = 0; i < n; i++) {
    for (int j = 0; j < n; j++) {
        System.out.println(i + ", " + j);
    }
}
```

### Problem 4
```java
for (int i = 0; i < n; i++) {
    System.out.println(i);
}
for (int i = 0; i < n; i++) {
    System.out.println(i * 2);
}
System.out.println("Done");
```

### Problem 5
A laboratory system stores 10,000 test results. Algorithm A checks every result once to find values above a threshold. Algorithm B compares every result with every other result to find matching pairs. Which algorithm is O(n) and which is O(n²)? Approximately how many operations does each perform?

### Problem 6
Binary search needs about 10 steps for 1,000 sorted patient IDs. Approximately how many steps does it need for 1,000,000 sorted patient IDs? (Hint: each doubling of the data adds roughly one step.)

<details>
<summary>Homework Answers</summary>

1. **O(1)** — a single array access, independent of input size.
2. **O(n)** — one loop that runs `n` times.
3. **O(n²)** — a loop of `n` inside another loop of `n`.
4. **O(n)** — two sequential O(n) loops plus an O(1) statement: `n + n + 1`, constants dropped, dominant term kept.
5. Algorithm A is **O(n)** — about 10,000 operations. Algorithm B is **O(n²)** — about 100,000,000 operations.
6. About **20 steps** — logarithmic growth is extremely slow: a thousand times more data costs only about ten extra steps.

</details>

## Mini Quiz

1. What does Big O notation describe?
   - A. The exact running time in seconds
   - B. How the number of operations grows with input size
   - C. The amount of memory a program was compiled with

2. What is the time complexity of accessing an array element by index?
   - A. O(1)
   - B. O(n)
   - C. O(n²)

3. What is the time complexity of a single loop that runs `n` times?
   - A. O(1)
   - B. O(log n)
   - C. O(n)

4. What is the time complexity of a loop of `n` nested inside another loop of `n`?
   - A. O(n)
   - B. O(n²)
   - C. O(2n)

5. Binary search on a sorted array of 1,000 elements needs roughly how many steps?
   - A. About 10
   - B. About 500
   - C. Exactly 1,000

<details>
<summary>Answer Key</summary>

1. **B** — Big O describes growth of operations as input size increases, not exact seconds.
2. **A** — Array index access is constant time.
3. **C** — The work grows linearly with `n`.
4. **B** — `n × n = n²`. (O(2n) would simplify to O(n) — constants are dropped.)
5. **A** — log₂(1,000) ≈ 10, because binary search halves the search area each step.

</details>

## Summary / Key Takeaways

- **O(1)** — constant: same work regardless of input size (array access, stack push/pop).
- **O(log n)** — logarithmic: halve the problem each step (binary search).
- **O(n)** — linear: work grows in proportion to the input (one pass through the data).
- **O(n²)** — quadratic: nested loops; fine for small data, dangerous for large data.
- To calculate Big O: count how loop executions grow with `n`, **drop constants**, and **keep the dominant term**.
- Unless stated otherwise, Big O refers to the **worst case**.

**Today's goal restated:** understand the difference between O(1), O(log n), O(n), and O(n²). You do not need to memorise everything today — practise identifying the loops and counting how many times they execute.

## What to Learn Next

You now have the core DSA fundamentals: basic data structures, recursion, sorting, and complexity analysis. The natural next steps are:

- **HashMap & HashSet** — the next lesson covers `HashMap` and `HashSet` in Java, including how to find duplicate patient IDs efficiently in O(n) instead of O(n²).
- **Trees** — hierarchical data such as hospital department structures and file systems, plus traversals built on the recursion you learned on Day 11.
- **Graphs** — networks of connected nodes, such as referral paths between hospitals and clinics, with breadth-first search (which uses a Queue — Day 10) and depth-first search (which uses a Stack / recursion).

**Next:** [Day 14 → HashMap and HashSet](day-14-hashmap-and-hashset.md)

Return to the course index: [Course README](../README.md)
