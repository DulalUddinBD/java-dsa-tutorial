# Day 24 — Recursion and Backtracking

You first met recursion on Day 11. Today you will revise it properly — base case, recursive case, factorial, and summing an array — and then take the next step: **backtracking**, the technique behind subsets, permutations, and many interview problems.

## Learning Objectives

By the end of this lesson, you will be able to:

- Explain recursion as a method calling itself on a smaller problem
- Identify the base case and recursive case in any recursive method
- Write factorial and array-sum recursively and trace their calls
- Explain backtracking as make a choice → explore → undo the choice
- Generate all subsets of an array using backtracking
- State how many subsets an array of `n` elements has, and why

## 1. What Is Recursion?

Recursion means **a method calls itself** to solve a smaller version of the same problem.

Real-life example: imagine standing in a line of patients at a registration desk and asking the person in front of you, "How many people are ahead of me?" Each person asks the next person the same question, until the first person says, "Nobody is ahead of me." The answer then travels back through the line, growing by one at each step.

## 2. Two Important Parts of Recursion

1. **Base case** — the condition that stops the recursion. Without a base case, the calls continue until a `StackOverflowError`.
2. **Recursive case** — the method calls itself with a smaller or simpler input, moving towards the base case.

### Simple Java example

```java
public class Main {

    public static void printNumber(int n) {
        if (n == 0) { // Base case
            return;
        }
        System.out.println(n);
        printNumber(n - 1); // Recursive case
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

### Understand the execution

```text
printNumber(5)  → print 5
  printNumber(4)  → print 4
    printNumber(3)  → print 3
      printNumber(2)  → print 2
        printNumber(1)  → print 1
          printNumber(0)  → base case: return
```

The important point is that `n` decreases on every recursive call, so the base case is eventually reached.

## 3. Factorial Using Recursion

Factorial is the product of all positive integers from 1 to that number:

```text
5! = 5 × 4 × 3 × 2 × 1 = 120
```

The recursive formula is `n! = n × (n - 1)!`, with the base case `0! = 1`.

### Java Code

```java
public class Main {

    public static int factorial(int n) {
        if (n == 0 || n == 1) {
            return 1;
        }
        return n * factorial(n - 1);
    }

    public static void main(String[] args) {
        int result = factorial(5);
        System.out.println("Factorial: " + result);
    }
}
```

Output:

```text
Factorial: 120
```

### Step-by-step execution

```text
factorial(5)
= 5 × factorial(4)
= 5 × 4 × factorial(3)
= 5 × 4 × 3 × factorial(2)
= 5 × 4 × 3 × 2 × factorial(1)
= 5 × 4 × 3 × 2 × 1
= 120
```

Remember: the recursive calls go **downward**, and the multiplication results return **upward**.

Time complexity: **O(n)** — one call for each value from `n` down to 1.

## 4. Sum of Array Elements Using Recursion

**Problem:** Find the sum of all array elements.

```java
int[] nums = {10, 20, 30, 40};
```

Expected output: `100`

### Logic

The sum from a position is the current element plus the sum of the remaining elements:

```text
sum(index) = nums[index] + sum(index + 1)
```

Base case: when the index reaches the array length, return `0` (nothing left to add).

### Java Code

```java
public class Main {

    public static int arraySum(int[] nums, int index) {
        if (index == nums.length) {
            return 0;
        }
        return nums[index] + arraySum(nums, index + 1);
    }

    public static void main(String[] args) {
        int[] nums = {10, 20, 30, 40};
        int result = arraySum(nums, 0);
        System.out.println("Sum: " + result);
    }
}
```

Output:

```text
Sum: 100
```

### Understand the logic

```text
arraySum(nums, 0)
= 10 + arraySum(nums, 1)
= 10 + 20 + arraySum(nums, 2)
= 10 + 20 + 30 + arraySum(nums, 3)
= 10 + 20 + 30 + 40 + arraySum(nums, 4)
= 10 + 20 + 30 + 40 + 0
= 100
```

Time complexity: **O(n)** — each element is visited once. The same pattern works for summing daily sample counts in a laboratory report.

## 5. What Is Backtracking?

Backtracking is a problem-solving technique where we:

- Make a choice.
- Explore the result.
- Undo the choice.
- Try another choice.

Real-life example: finding a route through a maze. Choose a path; if it is blocked, go back and try another path.

### Recursion vs Backtracking

| Recursion | Backtracking |
|---|---|
| Method calls itself | Uses recursion to explore choices |
| Solves smaller problems | Tries possible solutions |
| May not undo choices | Often undoes choices |
| Example: factorial | Example: maze, subsets, permutations |

Backtracking often uses recursion, but not every recursive solution is backtracking.

## 6. Generate All Subsets of an Array

**Problem:** Generate every possible subset of the array.

```java
int[] nums = {1, 2};
```

All subsets: `[]`, `[1]`, `[2]`, `[1, 2]`

For each element there are two choices: **include** it, or **skip** it.

### Visual logic

```text
Start: []
├── Choose 1: [1]
│   ├── Choose 2: [1, 2]
│   └── Skip 2:   [1]
└── Skip 1: []
    ├── Choose 2: [2]
    └── Skip 2:   []
```

### Java Code

```java
import java.util.ArrayList;
import java.util.List;

public class Main {

    public static void generateSubsets(int[] nums, int index, List<Integer> current) {
        if (index == nums.length) {
            System.out.println(new ArrayList<>(current));
            return;
        }

        // Choice 1: Include current element
        current.add(nums[index]);
        generateSubsets(nums, index + 1, current);

        // Backtrack: Remove current element
        current.remove(current.size() - 1);

        // Choice 2: Skip current element
        generateSubsets(nums, index + 1, current);
    }

    public static void main(String[] args) {
        int[] nums = {1, 2};
        generateSubsets(nums, 0, new ArrayList<>());
    }
}
```

Output:

```text
[1, 2]
[1]
[2]
[]
```

The order differs from the list above because the code explores the *include* choice first. The set of subsets is the same either way.

### Understand the backtracking line

```java
current.remove(current.size() - 1);
```

This removes the last added element. After exploring the path that includes `1`, we must remove `1` before exploring the path that skips `1`. This is called **undoing a choice** — and forgetting it is the most common backtracking bug.

For an array of `n` elements, each element has 2 choices, so the total number of subsets is **2ⁿ**.

Time complexity: **O(n × 2ⁿ)** when copying or printing each subset.

## Homework

### Problem 1 — Print Numbers

Write a recursive method to print numbers from `1` to `5`.

Expected output:

```text
1
2
3
4
5
```

Hint: recurse first, then print — or pass a starting value upwards.

### Problem 2 — Factorial

Calculate `factorial(4)` using recursion. Expected output: `24`

### Problem 3 — Sum of Array

```java
int[] nums = {5, 10, 15};
```

Calculate the sum using recursion. Expected output: `30`

### Problem 4 — Count Array Elements

Write a recursive method that returns the number of elements in an array.

```java
int[] nums = {10, 20, 30, 40, 50};
```

Expected output: `5`

### Problem 5 — Generate Subsets

```java
int[] nums = {1, 2, 3};
```

Generate all possible subsets. Expected number of subsets: `8`

## Mini Quiz

1. What is the purpose of a base case?
   - A. To start recursion
   - B. To stop recursion
   - C. To repeat forever

2. What is `factorial(4)`?
   - A. 12
   - B. 24
   - C. 16

3. What happens if recursion has no proper stopping condition?
   - A. `StackOverflowError` may occur
   - B. It always returns 0
   - C. It becomes a loop automatically

4. Backtracking means:
   - A. Make a choice and undo it when needed
   - B. Only sort arrays
   - C. Always use HashMap

5. How many subsets does an array with 3 elements have?
   - A. 3
   - B. 6
   - C. 8

<details>
<summary>Answer Key</summary>

1. **B** — The base case is the stopping condition that prevents endless calls.
2. **B** — `4 × 3 × 2 × 1 = 24`.
3. **A** — Calls keep stacking until the call stack overflows.
4. **A** — Choose, explore, undo, then try the next choice.
5. **C** — Each of the 3 elements is in or out: `2³ = 8`.

</details>

## Summary / Key Takeaways

- Recursion = a method calling itself on a smaller input, with a **base case** that stops it and a **recursive case** that moves towards the base case.
- Factorial and array sum show the pattern: calls go down, results combine on the way back up. Both are O(n).
- Backtracking adds choice management on top of recursion: **make a choice, explore, undo the choice**, try the next one.
- Subsets are the classic first backtracking problem: include or skip each element, giving **2ⁿ** subsets in O(n × 2ⁿ) time.
- The undo line `current.remove(current.size() - 1)` is what makes exploring the next choice possible.

**Next:** [Day 25 → Backtracking Interview Problems](day-25-backtracking-interview-problems.md)
