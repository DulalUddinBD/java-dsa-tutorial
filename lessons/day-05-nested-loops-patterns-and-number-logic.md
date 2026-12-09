# Day 5 — Nested Loops, Patterns & Number Logic

> **Level:** DSA Foundation — Beginner

In Day 4, you learned how to repeat instructions using loops. Today you will learn how to use loops inside other loops, print patterns, and solve simple number problems — the building blocks for arrays, searching, and sorting later in this tutorial.

## Learning Objectives

By the end of this lesson, you will be able to:

- Explain what a nested loop is and how it executes
- Print star patterns and number patterns using nested loops
- Print multiplication tables with nested loops
- Find all factors of a number
- Check whether a number is prime
- Count elements that match a condition (for example, even numbers)
- Explain, at an introductory level, the difference between O(n) and O(n²)

---

## 1. What Is a Nested Loop?

A **nested loop** is a loop placed inside another loop.

### Real-life example: a hospital

Imagine a hospital has:

- 3 floors
- 4 rooms on each floor

You want to visit every room on every floor. The **outer loop** moves from floor to floor, and the **inner loop** moves from room to room on the current floor.

```java
for (int floor = 1; floor <= 3; floor++) {
    for (int room = 1; room <= 4; room++) {
        System.out.println("Floor " + floor + ", Room " + room);
    }
}
```

### How nested loops execute

The inner loop runs **completely** for every single iteration of the outer loop:

1. `floor = 1` → rooms 1, 2, 3, 4 are visited
2. `floor = 2` → rooms 1, 2, 3, 4 are visited again
3. `floor = 3` → rooms 1, 2, 3, 4 are visited again

Total inner-loop executions: `3 × 4 = 12`.

> **Key rule:** For each one step of the outer loop, the inner loop runs from start to finish.

---

## 2. Printing a Star Pattern

Patterns are the classic way to practise nested loops. The outer loop controls the **rows**, and the inner loop controls what is printed **in each row**.

```java
public class StarPattern {
    public static void main(String[] args) {
        for (int i = 1; i <= 3; i++) {          // rows
            for (int j = 1; j <= 3; j++) {      // columns
                System.out.print("* ");
            }
            System.out.println();               // move to the next row
        }
    }
}
```

Output:

```text
* * *
* * *
* * *
```

Notice the two jobs of the code after the inner loop: `System.out.println()` moves the cursor to a new line, so each row appears on its own line.

### A growing triangle

If the inner loop runs `i` times instead of a fixed number of times, the pattern grows row by row:

```java
for (int i = 1; i <= 5; i++) {
    for (int j = 1; j <= i; j++) {
        System.out.print("* ");
    }
    System.out.println();
}
```

Output:

```text
*
* *
* * *
* * * *
* * * * *
```

---

## 3. Printing a Number Pattern

The same idea works with numbers. Print the column number `j` instead of a star:

```java
for (int i = 1; i <= 5; i++) {
    for (int j = 1; j <= i; j++) {
        System.out.print(j);
    }
    System.out.println();
}
```

Output:

```text
1
12
123
1234
12345
```

To print the pattern in reverse, let the outer loop count **down**:

```java
for (int i = 5; i >= 1; i--) {
    for (int j = 1; j <= i; j++) {
        System.out.print(j);
    }
    System.out.println();
}
```

Output:

```text
12345
1234
123
12
1
```

---

## 4. Multiplication Tables with Nested Loops

Nested loops are perfect for printing several multiplication tables at once. The outer loop chooses the table, and the inner loop multiplies it by 1 to 10.

```java
public class MultiplicationTables {
    public static void main(String[] args) {
        for (int table = 1; table <= 5; table++) {
            for (int i = 1; i <= 10; i++) {
                System.out.println(table + " x " + i + " = " + (table * i));
            }
            System.out.println();
        }
    }
}
```

Output (first table shown):

```text
1 x 1 = 1
1 x 2 = 2
...
1 x 10 = 10

2 x 1 = 2
...
5 x 10 = 50
```

---

## 5. Finding Factors of a Number

A **factor** of a number `n` is any number that divides `n` exactly (remainder `0`). You find factors by testing every number from `1` to `n` with the modulus operator `%`.

```java
public class Factors {
    public static void main(String[] args) {
        int number = 24;

        for (int i = 1; i <= number; i++) {
            if (number % i == 0) {
                System.out.print(i + " ");
            }
        }
    }
}
```

Output:

```text
1 2 3 4 6 8 12 24
```

In a laboratory system, the same "test every candidate" logic is used whenever you scan a list of sample IDs looking for the ones that match a condition.

---

## 6. Checking Whether a Number Is Prime

A **prime number** has exactly two factors: `1` and itself. So one way to check is to count its factors — or, more efficiently, to look for any factor between `2` and `number - 1`. If one exists, the number is not prime.

```java
public class PrimeCheck {
    public static void main(String[] args) {
        int number = 13;
        boolean isPrime = true;

        if (number <= 1) {
            isPrime = false;
        } else {
            for (int i = 2; i < number; i++) {
                if (number % i == 0) {
                    isPrime = false;
                    break;
                }
            }
        }

        if (isPrime) {
            System.out.println("Prime");
        } else {
            System.out.println("Not Prime");
        }
    }
}
```

Output:

```text
Prime
```

The `break` statement stops the loop as soon as a factor is found — there is no need to keep checking.

---

## 7. A First Look at Time Complexity

Nested loops also give you a first, intuitive idea of how the work an algorithm does grows with the input size:

| Pattern | Complexity | Example with 10 items |
|---|---|---|
| Single loop | O(n) | 10 iterations |
| Nested loops | O(n²) | 10 × 10 = 100 iterations |

This is only an introduction. Later in this tutorial you will learn to analyse algorithms more precisely with Big O notation.

> **Don't rush past this day.** Nested loops and number logic are important foundations for arrays, searching, sorting, and interview problems.

---

## Homework

Try solving these problems yourself, without copying the examples.

### Problem 1 — Print a Star Pattern

Write Java code using nested loops to print:

```text
* * *
* * *
* * *
```

### Problem 2 — Reverse Number Pattern

Write Java code using nested loops to print:

```text
12345
1234
123
12
1
```

*Hint: the outer loop decreases from 5 to 1.*

### Problem 3 — Multiplication Tables

Print the multiplication tables from 1 to 5 (each table from 1 to 10) using nested loops.

### Problem 4 — Find Factors

Write a Java program to find all factors of 24.

Expected output:

```text
1 2 3 4 6 8 12 24
```

### Problem 5 — Prime Number

Write a Java program to check whether 13 is prime.

Expected output:

```text
Prime
```

### Problem 6 — Count Even Numbers

Given:

```java
int[] numbers = {10, 15, 20, 25, 30, 35, 40};
```

Count how many numbers are even.

Expected output:

```text
Total even numbers = 4
```

*Hint: use a loop, the `%` operator, and a counter variable.*

---

## Mini Quiz

1. What is a nested loop?
   - A. A loop inside another loop
   - B. A loop without a condition
   - C. A loop that never ends
   - D. A loop inside an `if` statement only

2. In the hospital example (3 floors, 4 rooms per floor), how many times does the inner loop body execute in total?
   - A. 3
   - B. 4
   - C. 7
   - D. 12

3. In a pattern program, what does the outer loop usually control?
   - A. The rows
   - B. The columns
   - C. The remainder
   - D. The output device

4. Which condition checks whether `i` is a factor of `number`?
   - A. `number / i == 0`
   - B. `number % i == 0`
   - C. `i % number == 0`
   - D. `number % i == 1`

5. A program with two nested loops, each running `n` times, has an introductory time complexity of:
   - A. O(1)
   - B. O(n)
   - C. O(n²)
   - D. O(log n)

<details>
<summary>Answer Key</summary>

1. **A** — A nested loop is a loop placed inside another loop.
2. **D** — The inner loop runs completely (4 times) for each of the 3 outer iterations: 3 × 4 = 12.
3. **A** — The outer loop controls the rows; the inner loop controls what is printed in each row.
4. **B** — `i` is a factor of `number` when the remainder of `number % i` is 0.
5. **C** — Nested loops over `n` items perform roughly n × n = n² operations.

</details>

---

## Summary / Key Takeaways

- A nested loop is a loop inside a loop; the inner loop completes fully for every outer-loop iteration.
- In pattern printing, the outer loop controls rows and the inner loop controls columns.
- The `%` operator powers number logic: factors, prime checks, and even/odd counting all use it.
- `break` lets you stop a loop early once the answer is known.
- A single loop is O(n); a loop inside a loop is O(n²) — your first look at time complexity.

### Completion Checklist

- [ ] Understand nested loops
- [ ] Understand loop execution order
- [ ] Print star patterns
- [ ] Print number patterns
- [ ] Find factors of a number
- [ ] Understand prime numbers
- [ ] Understand O(n) and O(n²)

**Next:** [Day 6 →](day-06-arrays.md)
