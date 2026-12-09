# Day 3 — Operators & Decision Making

On [Day 2](day-02-variables-data-types-io.md) you learned variables, data types, and input/output. Today the goal is to make your program **think**: calculate with arithmetic operators, compare values, and make decisions with `if`, `if-else`, and `else if`.

## Learning Objectives

By the end of this lesson, you will be able to:

- Use the arithmetic operators `+`, `-`, `*`, `/`, and `%`
- Explain integer division and when to use decimal division instead
- Use the comparison operators `==`, `!=`, `>`, `<`, `>=`, and `<=`
- Explain the difference between `=` (assignment) and `==` (comparison)
- Make decisions with `if`, `if-else`, and `else if`
- Check whether a number is even or odd using `%` — a classic DSA pattern
- Apply the four-step DSA thinking pattern before writing decision-making code

## 1. Arithmetic Operators

| Operator | Meaning | Example | Result |
|---|---|---|---|
| `+` | Addition | `10 + 5` | `15` |
| `-` | Subtraction | `10 - 5` | `5` |
| `*` | Multiplication | `10 * 5` | `50` |
| `/` | Division | `10 / 5` | `2` |
| `%` | Remainder | `10 % 3` | `1` |

```java
int a = 20;
int b = 6;

System.out.println(a + b); // 26
System.out.println(a - b); // 14
System.out.println(a * b); // 120
System.out.println(a / b); // 3
System.out.println(a % b); // 2
```

### The remainder operator `%`

`%` gives the **remainder** after division:

```java
System.out.println(10 % 3);   // 1, because 10 ÷ 3 = 3 remainder 1
```

This operator becomes very important in DSA — especially for checking even and odd numbers (Section 9).

## 2. Integer Division — Be Careful

```java
int result = 10 / 3;
System.out.println(result);   // 3, not 3.3333
```

Because both values are `int`, Java discards the decimal part. If you need decimals, make at least one value a decimal:

```java
double result = 10.0 / 3;
System.out.println(result);   // 3.3333333333333335
```

The same applies to the earlier example: `20 / 6` is `3` with integers, while `20.0 / 6` gives `3.3333...`.

## 3. Comparison Operators

Comparison operators produce either `true` or `false`.

| Operator | Meaning |
|---|---|
| `==` | Equal to |
| `!=` | Not equal to |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal to |
| `<=` | Less than or equal to |

```java
int age = 25;
System.out.println(age >= 18);   // true

int age2 = 15;
System.out.println(age2 >= 18);  // false
```

## 4. `=` vs `==` — Extremely Important

### `=` is assignment

```java
int age = 25;   // Store 25 inside age
```

### `==` is comparison

```java
age == 25       // Is age equal to 25?
```

```java
int age = 25;
System.out.println(age == 25);   // true
```

Mixing these up is one of the most common beginner mistakes. Remember: **one `=` stores, two `==` compare.**

## 5. Making a Decision with `if`

```java
int age = 20;

if (age >= 18) {
    System.out.println("Adult");
}
```

The computer checks the condition step by step:

```text
Is age >= 18?
20 >= 18 → true → Print "Adult"
```

If the condition is false, the block is simply skipped.

## 6. Two Outcomes with `if-else`

```java
int age = 15;

if (age >= 18) {
    System.out.println("Adult");
} else {
    System.out.println("Minor");
}
```

**Output:**

```text
Minor
```

Think of it as a fork:

```text
        age >= 18?
         /      \
       YES       NO
        |         |
     Adult      Minor
```

This decision-making pattern is fundamental to DSA.

## 7. Real-Life Hospital Example

Rule: age 60 or above → Senior Citizen.

```java
int age = 65;

if (age >= 60) {
    System.out.println("Senior Citizen");
} else {
    System.out.println("General Patient");
}
```

**Output:**

```text
Senior Citizen
```

### Another hospital example — approval logic

A patient bill is 5000 taka. If the bill is greater than 3000, senior approval is needed; otherwise, normal approval is enough. Think first, before coding:

```text
5000 > 3000 ?  →  Yes  →  Senior Approval Needed
```

```java
int bill = 5000;

if (bill > 3000) {
    System.out.println("Senior Approval Needed");
} else {
    System.out.println("Normal Approval");
}
```

## 8. Laboratory Example — Glucose Result

A test result is considered high if glucose > 140.

```java
int glucose = 160;

if (glucose > 140) {
    System.out.println("High");
} else {
    System.out.println("Normal");
}
```

**Output:**

```text
High
```

In a laboratory information system (LIS), exactly this kind of rule flags abnormal results for review.

## 9. Even or Odd — An Important DSA Pattern

A number is **even** when its remainder after division by 2 is zero:

```java
int number = 10;

if (number % 2 == 0) {
    System.out.println("Even");
} else {
    System.out.println("Odd");
}
```

```text
10 % 2 = 0 → Even
 7 % 2 = 1 → Odd
```

You will reuse this pattern constantly in DSA problems.

## 10. Multiple Conditions with `else if`

Suppose marks determine a grade:

```text
80 or more → Excellent
60 or more → Good
40 or more → Pass
Below 40   → Fail
```

```java
int marks = 75;

if (marks >= 80) {
    System.out.println("Excellent");
} else if (marks >= 60) {
    System.out.println("Good");
} else if (marks >= 40) {
    System.out.println("Pass");
} else {
    System.out.println("Fail");
}
```

**Output:**

```text
Good
```

**Important:** Java checks from **top to bottom**. For `marks = 75`:

```text
75 >= 80 → false
75 >= 60 → true  → print "Good" and stop
```

The remaining conditions are not checked once one matches.

## 11. Your DSA Thinking Pattern

Before writing Java code, follow these four steps:

1. **Identify the data** — e.g. `marks`
2. **Identify the condition** — e.g. `marks >= 40`
3. **Identify the possible results** — e.g. `Pass` / `Fail`
4. **Convert to Java:**

   ```java
   if (marks >= 40) {
       System.out.println("Pass");
   } else {
       System.out.println("Fail");
   }
   ```

This habit will help you significantly when you start solving DSA problems.

## Practice / Homework

Try to solve these yourself before checking any solution.

1. **Division and remainder** — What is the output?

   ```java
   int a = 25;
   int b = 5;

   System.out.println(a / b);
   System.out.println(a % b);
   ```

2. **Comparison** — What is the output?

   ```java
   int age = 17;

   System.out.println(age >= 18);
   ```

3. **Pass or fail** — What is the output?

   ```java
   int marks = 75;

   if (marks >= 40) {
       System.out.println("Pass");
   } else {
       System.out.println("Fail");
   }
   ```

4. **Senior citizen** — Write a program that stores a patient's age (65). If the age is 60 or more, print `Senior Citizen`; otherwise print `General Patient`.
5. **Even or odd** — Write a program that checks whether the number 24 is even or odd. Expected output: `Even`.
6. **Hospital beds (DSA logic)** — A hospital has 100 beds in total and 75 are occupied. Calculate the available beds. If available beds are greater than 20, print `Beds Available`; otherwise print `Limited Beds`. Write the full Java program.
7. **Blood pressure (logic only)** — A patient's blood pressure is 150. Rule: if BP > 140 print `High BP`, otherwise print `Normal BP`. What will be printed? Explain your reasoning before writing any code.

## Mini Quiz

1. What does the `%` operator return? Give an example.
2. What is the output of `System.out.println(10 / 3);` — and why is it not `3.3333`?
3. What is the difference between `=` and `==`?
4. Which comparison operator means "less than or equal to"?
5. What is the output of this code?

   ```java
   int number = 7;

   if (number % 2 == 0) {
       System.out.println("Even");
   } else {
       System.out.println("Odd");
   }
   ```

6. In an `else if` chain, what happens after one condition is found to be true?

## Summary / Key Takeaways

- Arithmetic operators: `+` add, `-` subtract, `*` multiply, `/` divide, `%` remainder.
- **Integer division discards the decimal part** — use a decimal value (e.g. `10.0 / 3`) when you need a fractional result.
- Comparison operators return `true` or `false`: `==`, `!=`, `>`, `<`, `>=`, `<=`.
- `=` assigns a value; `==` compares two values. Do not confuse them.
- `if` runs a block when a condition is true; `if-else` chooses between two outcomes; `else if` handles several conditions, checked top to bottom.
- `number % 2 == 0` is the standard even/odd test — your first real DSA pattern.
- Always follow the four steps: **data → condition → results → code**.

**Next:** [Day 4 → Loops](day-04-loops.md)
