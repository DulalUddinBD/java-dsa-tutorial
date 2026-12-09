# Day 1 — Think Like a Programmer

Before learning Arrays, Linked Lists, Trees, or any other data structure, you need one skill first: **how to break a problem into smaller steps**.

Most developers struggle with DSA because they jump straight into coding. A strong programmer follows a different order:

**Problem → Logic → Algorithm → Code**

Not:

**Problem → Random Coding**

This lesson builds that thinking habit, using everyday examples. No advanced syntax is required — the goal is logic first, code second.

## Learning Objectives

By the end of this lesson, you will be able to:

- Explain what an algorithm is, in plain words
- Break a problem into **Input → Process → Output** (the IPO model)
- Ask the three core questions: *What is given? What do I need? What rule connects them?*
- Write a simple step-by-step algorithm before writing any Java code
- Recognise why searching methodically is faster than searching one by one — the idea behind Binary Search
- See why an array is useful for storing many related values

## 1. Real-Life Example: Making Tea

Suppose someone asks: *"How do you make tea?"*

You do not answer with a single word. You think in steps:

1. Take a pot
2. Add water
3. Boil the water
4. Add tea leaves
5. Add sugar
6. Add milk
7. Boil again
8. Serve

This step-by-step process is called an **algorithm**.

## 2. What Is an Algorithm?

> An algorithm is a finite sequence of steps to solve a problem.

**Example:** Find the larger number between 10 and 20.

1. Compare 10 and 20
2. If 10 > 20, the answer is 10
3. Otherwise, the answer is 20

Algorithm finished. Every program you will ever write is, at its heart, an algorithm written in a language the computer understands.

## 3. Real-Life Example: Finding a Book

Imagine 100 books arranged on a shelf. You need book number 85.

### Method 1 — Check one by one

Start from the first book:

```text
1, 2, 3, 4, 5, 6, ...
```

…until you reach 85. This works, but it is slow.

### Method 2 — Jump to the middle

Go near the middle, then narrow down:

```text
50 → 75 → 88 → 85
```

Much faster. This is the foundation of **Binary Search**, one of the most important concepts in DSA. You will meet it again later in this tutorial — for now, remember the intuition: *a smarter search beats a longer search.*

## 4. Programming Logic Exercises

### Exercise 1 — Mangoes

You have 3 mangoes. A friend gives you 5 more. How many do you have now?

**Thinking:**

```text
3 + 5 = 8
```

**Java:**

```java
int mango = 3;
mango = mango + 5;

System.out.println(mango);
```

**Output:**

```text
8
```

### Exercise 2 — Money Left

You have 1000 taka. You buy a shirt for 350 taka. How much is left?

**Thinking:**

```text
1000 - 350 = 650
```

**Java:**

```java
int money = 1000;
money = money - 350;

System.out.println(money);
```

**Output:**

```text
650
```

### Exercise 3 — Pass or Fail

A student's marks are 80. The pass mark is 40. How do we decide pass or fail?

**Thinking:**

```text
If marks >= 40
    Pass
Else
    Fail
```

**Java:**

```java
int marks = 80;

if (marks >= 40) {
    System.out.println("Pass");
} else {
    System.out.println("Fail");
}
```

## 5. The Core Thinking Pattern

Whenever you see a problem, ask these questions in order:

### 1. What is given?

```text
marks = 80
passMark = 40
```

### 2. What do I need?

```text
Pass or Fail
```

### 3. What rule connects them?

```text
marks >= 40
```

### 4. Write the algorithm

```text
Start
Read marks
If marks >= 40
    Print Pass
Else
    Print Fail
End
```

### 5. Convert to Java

Only now do you write code. This pattern is called the **IPO Model**:

```text
Input → Process → Output
```

It is used in every DSA problem, from Arrays to Graphs.

## 6. Worked Examples

The mini challenges below are shown with clean, complete solutions. Study the *steps*, not just the answers.

### Worked Example 1 — Apples Remaining

**Problem:** You have 20 apples. You eat 7. How many remain?

```text
Start
Read total apples
Read eaten apples
Remaining apples = total apples - eaten apples
Print remaining apples
End
```

With the given values: `20 - 7 = 13`.

### Worked Example 2 — Adult or Not?

**Problem:** A person's age is 25. Rule: age >= 18 means adult.

```text
Start
Read age
If age >= 18
    Print Adult
Else
    Print Not Adult
End
```

### Worked Example 3 — Money After Shopping

**Problem:** You have 4500 taka. You buy a laptop bag for 1200 taka and a mouse for 800 taka. How much remains?

```text
Start
Read available money
Read bag price
Read mouse price
Total expense = bag price + mouse price
Remaining money = available money - total expense
Print remaining money
End
```

With the given values: total expense = `1200 + 800 = 2000`, so remaining money = `4500 - 2000 = 2500` taka.

### Worked Example 4 — Total and Average Marks

**Problem:** A student scored Math = 70, English = 80, Science = 90. Calculate the total and the average.

```text
Start
Read Math marks
Read English marks
Read Science marks
Total marks = Math marks + English marks + Science marks
Average marks = Total marks / 3
Print Total marks
Print Average marks
End
```

With the given values: total = `70 + 80 + 90 = 240`, average = `240 / 3 = 80`.

In IPO form:

```text
Input:   Math = 70, English = 80, Science = 90
Process: Total = Math + English + Science
         Average = Total / 3
Output:  Total = 240, Average = 80
```

## 7. Preview: Why Arrays Exist

Imagine you are a teacher and need to store the marks of 5 students. Without an array:

```java
int mark1 = 80;
int mark2 = 75;
int mark3 = 90;
int mark4 = 65;
int mark5 = 85;
```

What if there are 10,000 students? That approach becomes impossible to manage. An array stores all the values in one variable:

```java
int[] marks = {80, 75, 90, 65, 85};
```

You access each value by its **index**:

```text
Index : 0   1   2   3   4
Value : 80  75  90  65  85
```

Remember: **the first element is at index 0.** This is one of the most important ideas in programming, and it is where the DSA topics begin.

## Practice / Homework

Solve these on paper first. For each one, write: **Given — Need — Rule — Algorithm**. Do not write Java code yet.

1. Find the larger number: 15 and 27.
2. Find the larger number: 100 and 55.
3. Check pass/fail: marks = 33, pass mark = 40.
4. A laboratory receives 120 samples in the morning and 80 in the evening. Write an algorithm to calculate the total number of samples.
5. A patient pays 500 taka for a consultation and 750 taka for a test from 2000 taka. Write an algorithm to calculate how much money remains.

## Mini Quiz

1. What is an algorithm?
2. What are the three parts of the IPO model?
3. In the problem *"marks = 80, pass mark = 40"*, what is the rule that decides pass or fail?
4. Given the array values below, what value is at index 0? At index 2? At index 4? What is the index of the value 40?

   ```text
   Index : 0  1  2  3  4
   Value : 10 20 30 40 50
   ```

5. Why is Method 2 for finding a book (Section 3) faster than Method 1?

## Summary / Key Takeaways

- Follow the order **Problem → Logic → Algorithm → Code**. Never start with random coding.
- An **algorithm** is a finite sequence of steps that solves a problem.
- Use the **IPO model** — Input, Process, Output — for every problem.
- Always ask: *What is given? What do I need? What rule connects them?*
- Searching cleverly (the Binary Search idea) is much faster than checking one by one.
- An **array** stores many related values in one variable, accessed by index, starting at **0**.
- Never memorise code. Understand the logic first, then write the code.

**Next:** [Day 2 → Variables, Data Types & Input/Output](day-02-variables-data-types-io.md)
