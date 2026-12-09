# Day 4 — Loops in Java (`for`, `while`, `do-while`)

*DSA Foundation — Beginner Level*

So far in this tutorial:

- [Day 1](day-01-think-like-a-programmer.md): Basic programming logic
- [Day 2](day-02-variables-data-types-io.md): Variables and data types
- [Day 3](day-03-operators-and-decision-making.md): Operators and decision making

Today you learn one of the most important concepts in Java and DSA: **loops** — how to repeat instructions without writing the same code again and again.

> **A note on this lesson:** the middle sections of the original Day 4 notes were lost in a corrupted export. This lesson has been rebuilt around the surviving material — the introduction, the loop-execution steps, and the stated learning targets — so that it covers exactly the topics the original set out to teach: `for`, `while`, and `do-while` loops, increment and decrement, combining loops with `if`, and sum/accumulator logic.

## Learning Objectives

By the end of this lesson, you will be able to:

- Explain what a loop is and when to use one
- Write a `for` loop and trace how it executes, step by step
- Write `while` and `do-while` loops, and explain how they differ from `for`
- Use increment (`++`) and decrement (`--`)
- Combine a loop with an `if` condition, for example to print only even numbers
- Use the **accumulator pattern** to calculate a sum inside a loop

## 1. What Is a Loop?

A loop means executing the same block of code multiple times.

### Real-life example: printing 1 to 5

Without a loop, you repeat yourself:

```java
System.out.println(1);
System.out.println(2);
System.out.println(3);
System.out.println(4);
System.out.println(5);
```

With a loop, you write the instruction once:

```java
for (int i = 1; i <= 5; i++) {
    System.out.println(i);
}
```

Both programs print:

```text
1
2
3
4
5
```

Now imagine printing 1 to 10,000 — for example, patient IDs or laboratory sample numbers in a list. The loop version barely changes; the manual version becomes impossible. That is why loops are essential for DSA: almost every algorithm processes collections of data by repeating an operation.

## 2. The `for` Loop — How It Executes

A `for` loop header has three parts:

```java
for (int i = 1; i <= 5; i++) {
    // loop body
}
```

| Part | Example | Meaning |
|---|---|---|
| Initialisation | `int i = 1` | Runs once, before the loop starts |
| Condition | `i <= 5` | Checked before every repetition; the loop runs while it is `true` |
| Update | `i++` | Runs after every repetition |

### Tracing the loop, step by step

For `for (int i = 1; i <= 5; i++)`:

1. **Initialise** — `i = 1`
2. **Check condition** — `1 <= 5` → `true`
3. **Execute** — print `1`
4. **Increment** — `i = 2`
5. **Repeat** — check, execute, increment…

…until `i = 6`. Then the condition `6 <= 5` is `false`, and the loop ends.

> Always trace a new loop on paper like this before you run it. Most loop bugs — especially "off-by-one" errors — are visible in a trace.

### Counting down with decrement

The update can also go downwards:

```java
for (int i = 5; i >= 1; i--) {
    System.out.println(i);
}
```

**Output:**

```text
5
4
3
2
1
```

Here `i--` decreases `i` by 1 after each repetition, and the loop continues while `i >= 1`.

## 3. Print Even Numbers — Loop + `if`

Remember Day 3's `%` operator? Now combine it with a loop:

```java
for (int i = 1; i <= 10; i++) {
    if (i % 2 == 0) {
        System.out.println(i);
    }
}
```

**Output:**

```text
2
4
6
8
10
```

The loop visits every number from 1 to 10, but the `if` lets only the even ones through. **Loop + condition** is one of the most common patterns in all of DSA.

## 4. The `while` Loop

Use a `while` loop when you do not know in advance exactly how many repetitions you need — the loop continues *while* a condition holds:

```java
int i = 1;

while (i <= 5) {
    System.out.println(i);
    i++;
}
```

**Output:**

```text
1
2
3
4
5
```

Notice the three loop parts are now spread out: initialisation before the loop (`int i = 1`), the condition in the `while` header, and the update inside the body (`i++`).

> **Warning:** if you forget the update (`i++`), the condition never becomes `false` and the loop runs forever — an **infinite loop**. Always check that something inside a `while` loop moves it towards ending.

### Real-life example: processing samples

A laboratory machine processes samples while any remain:

```java
int samplesRemaining = 5;

while (samplesRemaining > 0) {
    System.out.println("Processing a sample. Remaining: " + samplesRemaining);
    samplesRemaining--;
}

System.out.println("All samples processed.");
```

## 5. The `do-while` Loop

A `do-while` loop is like a `while` loop, except the body runs **at least once**, because the condition is checked *after* the body:

```java
int i = 1;

do {
    System.out.println(i);
    i++;
} while (i <= 5);
```

**Output:**

```text
1
2
3
4
5
```

### `while` vs `do-while`

| | `while` | `do-while` |
|---|---|---|
| Condition checked | Before the body | After the body |
| Body guaranteed to run | No — possibly zero times | Yes — at least once |

A typical use for `do-while` is a menu or prompt that must be shown at least once before asking whether to continue.

## 6. Sum and the Accumulator Pattern

Another essential pattern: keep a running total inside a loop. The variable that collects the total is called an **accumulator**.

```java
int sum = 0;

for (int i = 1; i <= 5; i++) {
    sum = sum + i;
}

System.out.println(sum);   // 15
```

Trace it:

| `i` | Calculation | `sum` after |
|---|---|---|
| 1 | `0 + 1` | 1 |
| 2 | `1 + 2` | 3 |
| 3 | `3 + 3` | 6 |
| 4 | `6 + 4` | 10 |
| 5 | `10 + 5` | 15 |

Two rules make this pattern work:

1. Start the accumulator at `0`, **before** the loop.
2. Print it **after** the loop — printing inside would show every partial total.

### Laboratory example: total samples in a week

```java
int[] dailySamples = {120, 95, 110, 80, 130};  // Mon–Fri

int total = 0;

for (int i = 0; i < dailySamples.length; i++) {
    total = total + dailySamples[i];
}

System.out.println("Total samples: " + total);   // 535
```

This is exactly how real totals are built in a laboratory information system (LIS) — and it is your first glimpse of traversing an array, a core DSA operation.

## Practice / Homework

Spend at least 30–45 minutes writing these six programs yourself. Understanding loops is essential before moving to arrays, searching, and sorting.

1. **Print 1 to 10** — Use a `for` loop to print the numbers 1 to 10, one per line.
2. **Print 10 to 1** — Use a `for` loop with decrement to print the numbers 10 down to 1.
3. **Even numbers** — Print all even numbers from 1 to 20, using a loop and the `%` operator.
4. **Sum 1 to 100** — Use an accumulator to calculate `1 + 2 + ... + 100` and print the result. (Check your answer: it should be 5050.)
5. **While loop** — Rewrite Problem 1 using a `while` loop instead of a `for` loop.
6. **Patient count** — A hospital ward admits patients numbered 1 to 50. Use a loop with an `if` to print only the patient numbers that are multiples of 5.

## Mini Quiz

1. What are the three parts of a `for` loop header, and when does each one run?
2. What is the output of this code?

   ```java
   for (int i = 1; i <= 3; i++) {
       System.out.println(i);
   }
   ```

3. What happens if you forget `i++` inside a `while` loop?
4. What is the difference between a `while` loop and a `do-while` loop?
5. In the accumulator pattern, why must the sum variable be created **before** the loop, and printed **after** it?

## Summary / Key Takeaways

- A **loop** repeats a block of code — essential whenever you process many items, such as patients, samples, or array elements.
- A `for` loop packs initialisation, condition, and update into one header: `for (int i = 1; i <= 5; i++)`.
- Trace loops step by step: initialise → check → execute → update → repeat. The loop ends when the condition becomes `false`.
- A `while` loop repeats while a condition holds — never forget the update, or you get an infinite loop.
- A `do-while` loop checks its condition after the body, so it always runs at least once.
- **Loop + `if`** filters data (for example, only even numbers). **Loop + accumulator** totals data (for example, a week's samples).

**Next:** [Day 5 → Nested Loops, Patterns & Number Logic](day-05-nested-loops-patterns-and-number-logic.md)
