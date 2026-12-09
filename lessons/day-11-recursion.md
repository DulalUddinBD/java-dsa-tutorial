# Day 11 — Recursion

Recursion is one of the most important concepts in Data Structures and Algorithms — and one of the most confusing at first. In this lesson you will learn it step by step: what it means for a method to call itself, why every recursive method needs a base condition, and how to solve classic problems such as factorial, sum of numbers, and Fibonacci.

## Learning Objectives

By the end of this lesson, you will be able to:

- Explain recursion and identify its two essential parts
- Trace recursive calls using the call stack
- Write recursive methods for factorial, sum of numbers, and Fibonacci
- Compare recursion with iteration
- Avoid the most common recursion mistakes, including `StackOverflowError`

## 1. What Is Recursion?

**Recursion means a method calls itself** to solve a problem.

Think about a hospital's organisational structure. A manager asks a department head to complete a task. The department head divides it into smaller tasks and delegates them. This continues until someone reaches a task that can be completed directly.

Recursion works the same way: a problem is divided into smaller versions of the same problem, until a version is small enough to solve directly.

```java
public class RecursionExample {

    static void printNumber(int n) {
        if (n == 0) {
            return;
        }
        System.out.println(n);
        printNumber(n - 1);
    }

    public static void main(String[] args) {
        printNumber(5);
    }
}
```

Output:

```text
5
4
3
2
1
```

How it works:

- `printNumber(5)` prints `5` and calls `printNumber(4)`
- `printNumber(4)` prints `4` and calls `printNumber(3)`
- … and so on down to `printNumber(0)`, which simply returns

```text
printNumber(5)
  -> printNumber(4)
       -> printNumber(3)
            -> printNumber(2)
                 -> printNumber(1)
                      -> printNumber(0)  // stop
```

## 2. The Two Essential Parts of Recursion

Every correctly designed recursive method needs two things:

1. **Base condition** — the condition that stops the recursion.
2. **Recursive call** — the method calling itself with a smaller or simpler problem.

```java
static void countDown(int n) {
    // Base condition
    if (n == 0) {
        return;
    }

    System.out.println(n);

    // Recursive call — moves towards the base condition
    countDown(n - 1);
}
```

> Without a base condition, recursion continues indefinitely. Without progress towards the base condition, the method will eventually cause a `StackOverflowError`.

## 3. Understanding the Call Stack

Java uses a **call stack** to remember method calls. Code *before* the recursive call runs while going deeper; code *after* the recursive call runs while returning.

```java
static void test(int n) {
    if (n == 0) {
        return;
    }
    System.out.println("Start: " + n);
    test(n - 1);
    System.out.println("End: " + n);
}
```

Calling `test(3)` produces:

```text
Start: 3
Start: 2
Start: 1
End: 1
End: 2
End: 3
```

First the calls go deeper (`Start: 3, 2, 1`) until `test(0)` hits the base condition. Then the calls return in reverse order (`End: 1, 2, 3`).

## 4. Factorial Using Recursion

Factorial is the classic recursion problem:

```text
5! = 5 × 4 × 3 × 2 × 1 = 120
n! = n × (n - 1)!        with base condition  0! = 1
```

```java
public class FactorialExample {

    static int factorial(int n) {
        if (n == 0 || n == 1) {
            return 1;
        }
        return n * factorial(n - 1);
    }

    public static void main(String[] args) {
        int result = factorial(5);
        System.out.println("Factorial: " + result); // Factorial: 120
    }
}
```

How the result is built up while the calls return:

```text
factorial(1) = 1
factorial(2) = 2 * 1  = 2
factorial(3) = 3 * 2  = 6
factorial(4) = 4 * 6  = 24
factorial(5) = 5 * 24 = 120
```

## 5. Sum of Numbers Using Recursion

Problem: calculate `1 + 2 + 3 + 4 + 5 = 15`, using the rule `sum(n) = n + sum(n - 1)` with base condition `sum(0) = 0`.

```java
public class SumExample {

    static int sum(int n) {
        if (n == 0) {
            return 0;
        }
        return n + sum(n - 1);
    }

    public static void main(String[] args) {
        System.out.println(sum(5)); // 15
    }
}
```

Step by step:

```text
sum(5) = 5 + sum(4)
       = 5 + 4 + sum(3)
       = 5 + 4 + 3 + sum(2)
       = 5 + 4 + 3 + 2 + sum(1)
       = 5 + 4 + 3 + 2 + 1 + sum(0)
       = 15
```

## 6. Fibonacci Series Using Recursion

Each Fibonacci number is the sum of the previous two:

```text
0, 1, 1, 2, 3, 5, 8, 13, 21, 34
F(n) = F(n - 1) + F(n - 2)     with base conditions  F(0) = 0, F(1) = 1
```

```java
public class FibonacciExample {

    static int fibonacci(int n) {
        if (n == 0) {
            return 0;
        }
        if (n == 1) {
            return 1;
        }
        return fibonacci(n - 1) + fibonacci(n - 2);
    }

    public static void main(String[] args) {
        for (int i = 0; i < 10; i++) {
            System.out.print(fibonacci(i) + " ");
        }
    }
}
```

Output:

```text
0 1 1 2 3 5 8 13 21 34
```

> **Note:** This naive recursive Fibonacci is easy to understand but slow for large `n`, because it recalculates the same values many times. You will see why when you learn Big O notation on Day 13 — this version runs in exponential time, O(2ⁿ).

## 7. Recursion vs Iteration

Anything written recursively can also be written with a loop (iteration), and vice versa. For example, printing numbers from 5 down to 1:

**Using iteration:**

```java
for (int i = 5; i >= 1; i--) {
    System.out.println(i);
}
```

**Using recursion:**

```java
static void print(int n) {
    if (n == 0) {
        return;
    }
    System.out.println(n);
    print(n - 1);
}
```

Both produce the same output. Prefer recursion when the problem is naturally self-similar (factorial, tree traversal, divide-and-conquer algorithms) and iteration when the logic is a simple linear repetition — iteration uses less memory because it does not grow the call stack.

## 8. Common Recursion Mistakes

### Mistake 1 — Missing base condition

```java
// Wrong: never stops — causes StackOverflowError
static void print(int n) {
    System.out.println(n);
    print(n - 1);
}
```

### Mistake 2 — Wrong recursive progress

```java
// Wrong: moves away from the base condition instead of towards it
static void print(int n) {
    if (n == 0) {
        return;
    }
    print(n + 1);
}
```

### Mistake 3 — Forgetting to return the recursive result

```java
// Wrong
static int factorial(int n) {
    if (n == 0) {
        return 1;
    }
    factorial(n - 1);  // result is discarded
    return n;
}

// Correct
static int factorial(int n) {
    if (n == 0) {
        return 1;
    }
    return n * factorial(n - 1);
}
```

> Also remember that Java's `int` overflows for large factorials (13! already exceeds the `int` range). The examples in this lesson are intended for small, non-negative inputs — use `long` or `BigInteger` for larger values.

## Homework

Try these problems without copying the solutions.

### Problem 1 — Print Numbers
Write a recursive method that prints numbers from 1 to 10.
Expected output: `1 2 3 4 5 6 7 8 9 10`

### Problem 2 — Reverse Counting
Write a recursive method that prints numbers from 10 to 1.
Expected output: `10 9 8 7 6 5 4 3 2 1`

### Problem 3 — Factorial
Calculate the factorial of 6 using recursion. Expected answer: `720`

### Problem 4 — Sum of Numbers
Calculate the sum from 1 to 10 using recursion. Expected answer: `55`

### Problem 5 — Find Power
Write a recursive method `static int power(int base, int exponent)` so that `power(2, 3)` returns `8`.
*Hint: `power(2, 3) = 2 × power(2, 2)`, and the base condition is `power(base, 0) = 1`.*

### Problem 6 — Sum of an Array
Given `int[] numbers = {10, 20, 30, 40, 50};`, write a recursive method to calculate the sum of all elements. Expected answer: `150`
*Hint: Pass an index to the recursive method. Stop when the index reaches the array length.*

## Mini Quiz

1. What is recursion?
   - A. A method calling itself
   - B. A method calling another class
   - C. A type of array

2. What is a base condition?
   - A. The first recursive call
   - B. The condition that stops recursion
   - C. A loop condition

3. Where are active method calls stored during recursion?
   - A. In the call stack
   - B. In an array automatically
   - C. They are deleted immediately

4. What is the factorial of 5?
   - A. 25
   - B. 60
   - C. 120

5. A method `print(3)` prints `n`, then calls `print(n - 1)`, stopping at 0. What is its output?
   - A. `1 2 3`
   - B. `3 2 1`
   - C. `3 3 3`

<details>
<summary>Answer Key</summary>

1. **A** — Recursion happens when a method calls itself.
2. **B** — The base condition prevents recursion from continuing indefinitely.
3. **A** — Java uses the call stack to keep track of active method calls.
4. **C** — 5 × 4 × 3 × 2 × 1 = 120.
5. **B** — The method prints 3, then 2, then 1, before reaching the base condition.

</details>

## Summary / Key Takeaways

- **Recursion = a method calls itself** to solve a smaller version of the same problem.
- **Base condition = stops the recursion.** Every recursive method needs one, and every recursive call must move towards it.
- **Call stack = tracks active method calls.** Code after the recursive call runs on the way back out.
- Practice factorial and sum of numbers until you can explain each recursive call and return without looking at the code.

**Next:** [Day 12 — Sorting Algorithms →](day-12-sorting-algorithms.md)
