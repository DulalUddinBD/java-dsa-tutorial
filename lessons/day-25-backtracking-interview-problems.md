# Day 25 — Backtracking Interview Problems

Yesterday you learned the basic idea of backtracking: make a choice, explore it, and undo the choice. Today you will practise three interview favourites built on that idea — permutations, Combination Sum, and reading a recursion tree.

## Learning Objectives

By the end of this lesson, you will be able to:

- Apply the backtracking template: base case, make a choice, explore, undo
- Generate all permutations of an array using a `used[]` marker array
- Solve Combination Sum where candidates may be reused
- Explain why passing `i` instead of `i + 1` allows reuse
- Draw a recursion tree for subsets and distinguish permutations, combinations, and subsets

## 1. Backtracking Revision

Backtracking follows these steps:

```text
Start
  → Make a choice
  → Explore using recursion
  → Solution found or choices finished?
       ├── No  → make another choice
       └── Yes → undo the choice, try another choice
```

A simple Java structure:

```java
public static void backtrack() {
    if (/* base case */) {
        return;
    }

    // Make a choice
    backtrack();
    // Undo the choice
}
```

Every problem today is this template with a different choice and a different base case.

## 2. Problem 1 — Generate All Permutations

A **permutation** is an arrangement of elements in a particular order — order matters.

```java
int[] nums = {1, 2, 3};
```

Expected output:

```text
[1, 2, 3]
[1, 3, 2]
[2, 1, 3]
[2, 3, 1]
[3, 1, 2]
[3, 2, 1]
```

For three distinct elements there are `3! = 3 × 2 × 1 = 6` permutations. Think of arranging three patients in a queue: who is first, second, and third all matter.

### Logic

- Choose one unused number.
- Add it to the current list and mark it used.
- Recursively choose another unused number.
- When all numbers are selected, print the permutation.
- Remove the last selected number, unmark it, and try another.

### Java Code

```java
import java.util.ArrayList;
import java.util.List;

public class Main {

    public static void generatePermutations(int[] nums, boolean[] used, List<Integer> current) {
        if (current.size() == nums.length) {
            System.out.println(new ArrayList<>(current));
            return;
        }

        for (int i = 0; i < nums.length; i++) {
            if (used[i]) {
                continue; // already in the current permutation
            }

            // Make a choice
            used[i] = true;
            current.add(nums[i]);

            // Explore
            generatePermutations(nums, used, current);

            // Undo the choice
            current.remove(current.size() - 1);
            used[i] = false;
        }
    }

    public static void main(String[] args) {
        int[] nums = {1, 2, 3};
        generatePermutations(nums, new boolean[nums.length], new ArrayList<>());
    }
}
```

Output:

```text
[1, 2, 3]
[1, 3, 2]
[2, 1, 3]
[2, 3, 1]
[3, 1, 2]
[3, 2, 1]
```

### Understand the important part

```java
used[i] = true;
current.add(nums[i]);

generatePermutations(nums, used, current);

current.remove(current.size() - 1);
used[i] = false;
```

- **Make a choice:** select `1`, so `current` becomes `[1]`.
- **Explore:** select `2`, then `3` — result `[1, 2, 3]`.
- **Undo:** remove `3`, then try another number — result `[1, 3, 2]`.

Both the list and the `used[]` marker must be undone; forgetting either one corrupts the next branch.

Time complexity: **O(n × n!)** — there are n! permutations and each output contains n elements.

## 3. Problem 2 — Combination Sum

**Problem:** Given an array of positive integers and a target, find all combinations whose sum equals the target. Each number may be used more than once.

```java
int[] candidates = {2, 3, 6, 7};
int target = 7;
```

Expected output:

```text
[2, 2, 3]
[7]
```

### Understand the logic

For target `7`:

- Choose `2` → remaining target = `5`
- Choose `2` → remaining target = `3`
- Choose `3` → remaining target = `0` — found `[2, 2, 3]`

Another path: choose `7` → remaining target = `0` — found `[7]`.

### Java Code

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

public class Main {

    public static void combinationSum(int[] candidates, int target, int start, List<Integer> current) {
        if (target == 0) {
            System.out.println(new ArrayList<>(current));
            return;
        }

        for (int i = start; i < candidates.length; i++) {
            if (candidates[i] > target) {
                break; // sorted array: later candidates are even larger
            }

            // Make choice
            current.add(candidates[i]);

            // Explore: reuse the same candidate (pass i, not i + 1)
            combinationSum(candidates, target - candidates[i], i, current);

            // Undo choice
            current.remove(current.size() - 1);
        }
    }

    public static void main(String[] args) {
        int[] candidates = {2, 3, 6, 7};
        int target = 7;

        Arrays.sort(candidates);
        combinationSum(candidates, target, 0, new ArrayList<>());
    }
}
```

Output:

```text
[2, 2, 3]
[7]
```

### Understand the parameters

| Parameter | Meaning |
|---|---|
| `candidates` | Available numbers |
| `target` | Remaining sum still needed |
| `start` | Starting index for choices (prevents duplicate combinations in different orders) |
| `current` | Current combination being built |

Sorting first enables the early `break`: once a candidate exceeds the remaining target, every later candidate will too.

### Important difference: `i` vs `i + 1`

```java
combinationSum(candidates, target - candidates[i], i, current);
```

Passing `i` allows the same candidate to be **reused** — that is how `[2, 2, 3]` is possible. Passing `i + 1` would move past the candidate, so each could be used only once. Interviewers love asking about this one character.

## 4. Problem 3 — Understand a Recursion Tree

Generate the subsets of `{1, 2}`. Each element has two choices: include it, or skip it.

```text
Start: []
├── Include 1: [1]
│   ├── Include 2: [1, 2]
│   └── Skip 2:    [1]
└── Skip 1: []
    ├── Include 2: [2]
    └── Skip 2:    []
```

The leaves of the tree are the final subsets: `[1, 2]`, `[1]`, `[2]`, `[]`.

For `n` elements, the number of subsets is **2ⁿ**:

| Number of elements | Number of subsets |
|---|---|
| 1 | 2 |
| 2 | 4 |
| 3 | 8 |
| 4 | 16 |
| 5 | 32 |

Drawing this tree on paper before coding is the fastest way to check your backtracking logic in an interview.

### Permutations vs combinations vs subsets

| Type | Meaning | Example for `{1, 2}` |
|---|---|---|
| Permutation | Order matters | `[1, 2]`, `[2, 1]` |
| Combination | Select elements; order does not matter | `[1, 2]` |
| Subset | Include or exclude each element | `[]`, `[1]`, `[2]`, `[1, 2]` |

This distinction is very important in DSA interviews — the three problem types look similar but need different choice logic.

## Homework

### Problem 1 — Permutations

```java
int[] nums = {1, 2};
```

Generate all permutations. Expected output:

```text
[1, 2]
[2, 1]
```

### Problem 2 — Subsets

```java
int[] nums = {1, 2, 3};
```

Generate all subsets. Expected number of subsets: `8`

### Problem 3 — Combination Sum

```java
int[] candidates = {2, 3, 5};
int target = 8;
```

Generate all combinations that sum to `8`. Candidates can be reused. Expected combinations:

```text
[2, 2, 2, 2]
[2, 3, 3]
[3, 5]
```

### Problem 4 — Combination Sum

```java
int[] candidates = {2, 3, 7};
int target = 7;
```

Expected output:

```text
[2, 2, 3]
[7]
```

### Problem 5 — Conceptual

Explain in your own words: why do we write this statement after a recursive call?

```java
current.remove(current.size() - 1);
```

## Mini Quiz

1. What is the main idea of backtracking?
   - A. Make a choice, explore, undo the choice
   - B. Only sort the array
   - C. Always use HashMap

2. How many permutations exist for 3 distinct elements?
   - A. 3
   - B. 6
   - C. 9

3. How many subsets exist for an array with 4 elements?
   - A. 8
   - B. 12
   - C. 16

4. In Combination Sum, passing index `i` allows:
   - A. Reuse of the current candidate
   - B. No reuse of the candidate
   - C. Sorting automatically

5. Why do we remove the last element during backtracking?
   - A. To undo the previous choice
   - B. To stop Java
   - C. To sort the list

<details>
<summary>Answer Key</summary>

1. **A** — Choose, explore, undo, then try the next choice.
2. **B** — `3! = 3 × 2 × 1 = 6`.
3. **C** — `2⁴ = 16`.
4. **A** — Staying at index `i` lets the same candidate be chosen again.
5. **A** — Removing the last element restores the state before that choice, so the next branch starts clean.

</details>

## Summary / Key Takeaways

- All backtracking problems share one template: **base case → make a choice → explore → undo the choice**.
- Permutations need a `used[]` marker so each element appears once per arrangement; there are **n!** of them, in O(n × n!) time.
- Combination Sum tracks the *remaining* target; passing `i` allows reuse, passing `i + 1` does not, and sorting enables an early break.
- A recursion tree makes the choices visible — subsets have **2ⁿ** leaves.
- Permutations (order matters), combinations (selection), and subsets (include/exclude) are different problems with different logic.

**Next:** [Day 26 → Binary Trees](day-26-binary-trees.md)
