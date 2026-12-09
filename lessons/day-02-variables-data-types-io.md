# Day 2 — Variables, Data Types & Input/Output

On [Day 1](day-01-think-like-a-programmer.md) you learned algorithmic thinking: step-by-step problem solving and simple decision making. Today you learn the most important building block of programming — **variables** — along with Java's basic data types, printing output, and reading input from the user.

## Learning Objectives

By the end of this lesson, you will be able to:

- Explain what a variable is and why programs need them
- Choose the right data type: `int`, `double`, `String`, or `boolean`
- Print output with `System.out.println()` and `System.out.print()`
- Store data in variables and perform simple calculations
- Read user input with `Scanner`
- Apply the Day 1 thinking pattern — given, need, rule — before writing code

## 1. What Is a Variable?

A variable is a container that stores data — like a labelled box.

### Real-life example: a hospital patient form

| Field | Value |
|---|---|
| Name | Rahim |
| Age | 25 |
| Weight | 65.5 |

Each field is a variable:

- **Name** → a variable holding text
- **Age** → a variable holding a whole number
- **Weight** → a variable holding a decimal number

## 2. Data Types

Different data needs a different kind of container.

### Whole numbers — `int`

```java
int age = 25;
int mangoes = 10;
```

### Decimal numbers — `double`

```java
double weight = 65.5;
double salary = 25000.75;
```

### Text — `String`

```java
String name = "Rahim";
String city = "Dhaka";
```

### True / false — `boolean`

```java
boolean adult = true;
boolean married = false;
```

| Data type | Stores | Example |
|---|---|---|
| `int` | Whole numbers | `25`, `10`, `-3` |
| `double` | Decimal numbers | `65.5`, `25000.75` |
| `String` | Text | `"Rahim"`, `"Dhaka"` |
| `boolean` | True or false | `true`, `false` |

## 3. Output: Printing Something

```java
System.out.println("Hello World");
```

**Output:**

```text
Hello World
```

`println` prints the text and then moves to a new line. Its companion, `print`, stays on the same line — useful for prompts, as you will see in Section 6.

## 4. Storing Data in Variables

```java
public class Main {
    public static void main(String[] args) {

        String name = "Rahim";
        int age = 25;

        System.out.println(name);
        System.out.println(age);
    }
}
```

**Output:**

```text
Rahim
25
```

## 5. Performing Calculations

You buy an apple for 50 taka and an orange for 30 taka. What is the total?

```java
int apple = 50;
int orange = 30;

int total = apple + orange;

System.out.println(total);
```

**Output:**

```text
80
```

## 6. Reading User Input with `Scanner`

So far, every value was written directly in the code. Real programs ask the user. Java does this with the `Scanner` class:

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {

        Scanner input = new Scanner(System.in);

        System.out.print("Enter age: ");
        int age = input.nextInt();

        System.out.println("Age = " + age);
    }
}
```

Note the import: `import java.util.Scanner;` — it must be written on one line, before the class.

Common `Scanner` methods:

| Method | Reads |
|---|---|
| `nextInt()` | A whole number (`int`) |
| `nextDouble()` | A decimal number (`double`) |
| `nextLine()` | A full line of text (`String`) |

## 7. DSA Logic-Building Exercises

### Problem 1 — Remaining Mangoes

**Algorithm:**

1. Read total mangoes
2. Read eaten mangoes
3. Remaining = total − eaten
4. Print remaining

**Java:**

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {

        Scanner input = new Scanner(System.in);

        int total = input.nextInt();
        int eaten = input.nextInt();

        int remaining = total - eaten;

        System.out.println(remaining);
    }
}
```

### Problem 2 — Total Marks

A student scored Math = 80, English = 70, Science = 90.

```java
int math = 80;
int english = 70;
int science = 90;

int total = math + english + science;

System.out.println(total);
```

**Output:**

```text
240
```

### Problem 3 — Average Marks

Using the `total` from Problem 2:

```java
double average = total / 3.0;

System.out.println(average);
```

Notice the `3.0`, not `3`. Dividing by a decimal forces decimal division, so the average keeps its fractional part. This detail matters — you will meet it again on Day 3.

## 8. DSA Thinking Practice

Before writing code, always think first.

**Example:** You have 100 taka. You spend 30 taka. What should happen?

```text
Money before = 100
Spend        = 30
Money after  = 100 - 30 = 70
```

Programming is simply teaching the computer these steps.

### Worked examples

These short logic questions show the pattern in action:

1. **Mangoes:** You have 15 mangoes and buy 10 more → `15 + 10 = 25`
2. **Patient temperature:** A patient's temperature is 101°F. After treatment it decreases by 3°F → `101 - 3 = 98°F`
3. **Laboratory samples:** A laboratory receives 120 samples in the morning and 80 in the evening → `120 + 80 = 200` samples in total

## Practice / Homework

### Problem 1 — Total cost

Book price = 250 taka, pen price = 20 taka. Find the total cost.

**Worked solution:**

```java
int book = 250;
int pen = 20;

int total = book + pen;

System.out.println(total);   // 270
```

### Problem 2 — Area of a rectangle

Length = 10, width = 5. Formula: Area = Length × Width.

**Worked solution:**

```java
int length = 10;
int width = 5;

int area = length * width;

System.out.println(area);    // 50
```

### Problem 3 — Age after 10 years

Current age = 25. Find the age after 10 years.

**Worked solution:**

```java
int currentAge = 25;

int ageAfter = currentAge + 10;

System.out.println(ageAfter);   // 35
```

### Now try these yourself

4. A patient weighs 68.5 kg and loses 2.5 kg. Write a program using `double` to print the new weight.
5. A laboratory test costs 450 taka and a report delivery charge is 50 taka. Write a program that reads both values with `Scanner` and prints the total.
6. Store your name, age, and city in variables and print them, one per line.

## Mini Quiz

1. What is a variable?
2. Which data type stores whole numbers?
3. Which data type stores text?
4. What is the output of this code?

   ```java
   int a = 10;
   int b = 5;

   System.out.println(a + b);
   ```

5. What is the output of this code?

   ```java
   int x = 20;
   int y = 8;

   System.out.println(x - y);
   ```

6. Which `Scanner` method would you use to read a patient's weight of 65.5 kg, and why?

## Summary / Key Takeaways

- A **variable** is a labelled container that stores data.
- Use `int` for whole numbers, `double` for decimals, `String` for text, and `boolean` for true/false.
- `System.out.println()` prints output; `Scanner` reads input.
- The import is `import java.util.Scanner;` — one line, at the top of the file.
- Divide by `3.0`, not `3`, when you need a decimal result.
- Keep the Day 1 habit: think through the steps **before** you write code.

**Next:** [Day 3 → Operators & Decision Making](day-03-operators-and-decision-making.md)
