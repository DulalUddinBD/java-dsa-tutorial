# Day 18 — Sliding Window Technique

The **Sliding Window technique** is an important DSA pattern for coding interviews. It solves array and string problems about **continuous** groups of elements — subarrays and substrings — efficiently, without recalculating everything from scratch. It is closely related to Two Pointers (Day 17), but here the two pointers maintain a *window* of elements that moves through the data.

## Learning Objectives

By the end of this lesson, you will be able to:

- Explain what a sliding window is and why reusing the previous window's sum is faster
- Solve fixed-size window problems, such as the maximum sum of `k` consecutive elements
- Calculate the maximum average of `k` consecutive elements, handling decimal division correctly
- Distinguish fixed-size windows from variable-size windows
- Solve a variable-window problem: the longest subarray whose sum is at most a target
- Recognise when Sliding Window applies — and when negative numbers break the simple approach

## 1. What Is Sliding Window?

Imagine a hospital laboratory receives daily test sample counts:

```java
int[] samples = {10, 20, 30, 40, 50};
```

Suppose you want the total samples for every 3 consecutive days. Instead of calculating each group from scratch, maintain a window of size 3 and slide it forward:

- Window 1: `10, 20, 30`
- Window 2: `20, 30, 40`
- Window 3: `30, 40, 50`

The window moves one step at a time. Notice that consecutive windows overlap heavily — window 2 shares `20, 30` with window 1. Sliding Window exploits that overlap instead of redoing the shared work.

## 2. Problem 1 — Maximum Sum of 3 Consecutive Elements

### Problem

```java
int[] numbers = {10, 20, 30, 40, 50};
int k = 3;
```

Find the maximum sum of any 3 consecutive elements.

Expected answer:

```text
30 + 40 + 50 = 120
Maximum Sum = 120
```

### Step 1 — Understand manually

| Window | Elements | Sum |
| --- | --- | --- |
| 1 | `10, 20, 30` | 60 |
| 2 | `20, 30, 40` | 90 |
| 3 | `30, 40, 50` | 120 |

The maximum sum is `120`.

### Step 2 — Java solution

```java
public class Main {

    public static void main(String[] args) {

        int[] numbers = {10, 20, 30, 40, 50};
        int k = 3;

        int windowSum = 0;

        // Calculate the first window
        for (int i = 0; i < k; i++) {
            windowSum += numbers[i];
        }

        int maxSum = windowSum;

        // Slide the window one step at a time
        for (int i = k; i < numbers.length; i++) {
            windowSum = windowSum - numbers[i - k]; // Remove outgoing element
            windowSum = windowSum + numbers[i];     // Add incoming element

            if (windowSum > maxSum) {
                maxSum = windowSum;
            }
        }

        System.out.println("Maximum Sum = " + maxSum);
    }
}
```

Output:

```text
Maximum Sum = 120
```

### Step 3 — Understand the most important logic

```java
windowSum = windowSum - numbers[i - k];
windowSum = windowSum + numbers[i];
```

Why do we subtract and add?

- **Old window:** `10` (remove), `20` (keep), `30` (keep) — old sum = 60
- **New window:** `20` (keep), `30` (keep), `40` (add) — new sum = 60 − 10 + 40 = 90

Instead of adding `20 + 30 + 40` again, we reuse the previous sum. Each slide costs just one subtraction and one addition, no matter how large `k` is.

- **Time Complexity: O(n)** — each element enters and leaves the window at most once.
- **Space Complexity: O(1)** — only a few variables are needed.

## 3. Problem 2 — Maximum Average of K Consecutive Elements

### Problem

```java
int[] numbers = {1, 12, -5, -6, 50, 3};
int k = 4;
```

Find the maximum average of any 4 consecutive elements.

Expected result:

```text
Window: -5, -6, 50, 3
Sum = 42
Average = 10.5
```

### Logic

The average is largest exactly when the sum is largest (since `k` is fixed), so find the maximum window sum first, then divide once at the end.

### Java code

```java
public class Main {

    public static void main(String[] args) {

        int[] numbers = {1, 12, -5, -6, 50, 3};
        int k = 4;

        int windowSum = 0;

        // Calculate the first window
        for (int i = 0; i < k; i++) {
            windowSum += numbers[i];
        }

        int maxSum = windowSum;

        // Slide the window
        for (int i = k; i < numbers.length; i++) {
            windowSum = windowSum - numbers[i - k];
            windowSum = windowSum + numbers[i];

            if (windowSum > maxSum) {
                maxSum = windowSum;
            }
        }

        double maxAverage = (double) maxSum / k;

        System.out.println("Maximum Average = " + maxAverage);
    }
}
```

Output:

```text
Maximum Average = 10.5
```

> **Important Java point:** `(double) maxSum / k` — the cast makes this decimal division. Without it, integer division would discard the decimal part and `42 / 4` would give `10` instead of `10.5`.

## 4. Fixed Window vs Variable Window

There are two common Sliding Window types.

### Fixed-Size Window

The window size stays the same. Example: find the maximum sum of 3 consecutive elements.

```text
[10, 20, 30] 40  50
 10 [20, 30, 40] 50
 10  20 [30, 40, 50]
```

The window size is always 3.

### Variable-Size Window

The window size changes. Example: find the longest subarray whose sum is at most a target.

```text
[2, 1, 3] 4  1
[2, 1] 3  4  1
```

We expand or shrink the window based on a condition.

## 5. Problem 3 — Longest Subarray with Sum ≤ Target

This is a **variable** sliding window problem.

### Problem

```java
int[] numbers = {2, 1, 3, 2, 1};
int target = 6;
```

Find the length of the longest consecutive subarray whose sum is less than or equal to `6`.

Expected answer:

```text
Subarray: 2, 1, 3
Sum = 6
Length = 3
```

### Logic

- Increase `right` to add an element to the window (expand).
- If the sum exceeds the target, increase `left` to remove elements (shrink) until the sum is back within the target.
- After each step, track the maximum window length: `right - left + 1`.

### Java code

```java
public class Main {

    public static void main(String[] args) {

        int[] numbers = {2, 1, 3, 2, 1};
        int target = 6;

        int left = 0;
        int sum = 0;
        int maxLength = 0;

        for (int right = 0; right < numbers.length; right++) {
            sum += numbers[right]; // Expand the window

            while (sum > target) {
                sum -= numbers[left]; // Shrink the window
                left++;
            }

            int currentLength = right - left + 1;

            if (currentLength > maxLength) {
                maxLength = currentLength;
            }
        }

        System.out.println("Maximum Length = " + maxLength);
    }
}
```

Output:

```text
Maximum Length = 3
```

- **Time Complexity: O(n)** — although there is a `while` loop inside the `for` loop, each element is added once and removed at most once, so the total work is linear.

> **Important condition:** This variable-window approach relies on **non-negative** array values. With negative numbers, shrinking the window does not necessarily reduce the sum, so the expand/shrink logic breaks and a different algorithm may be needed.

## 6. Sliding Window vs Nested Loops

Consider finding the maximum sum of `k` consecutive elements.

### Brute Force — O(n × k)

Recalculate every window's sum from scratch:

```java
int maxSum = Integer.MIN_VALUE;

for (int i = 0; i <= numbers.length - k; i++) {
    int sum = 0;
    for (int j = i; j < i + k; j++) {
        sum += numbers[j];
    }
    if (sum > maxSum) {
        maxSum = sum;
    }
}
```

### Optimized Sliding Window — O(n)

Subtract the outgoing value and add the incoming value, as in Problem 1.

| Approach | Time Complexity |
| --- | --- |
| Brute Force | O(n × k) |
| Sliding Window | O(n) |

When `k` is large, Sliding Window saves a great many operations.

## 7. When Should You Use Sliding Window?

| Problem requirement | Technique |
| --- | --- |
| Maximum sum of K consecutive elements | Fixed Sliding Window |
| Maximum average of K elements | Fixed Sliding Window |
| Longest subarray satisfying a condition | Variable Sliding Window |
| Longest substring without repeating characters | Variable Sliding Window |
| Find pairs in a sorted array | Two Pointers |

**Remember:**

- **Two Pointers:** two position variables, often moving toward each other.
- **Sliding Window:** two pointers maintaining a continuous range of elements.

## Homework

Try solving these problems yourself.

### Problem 1 — Maximum Sum

```java
int[] numbers = {5, 2, 8, 1, 9, 3};
int k = 3;
```

Find the maximum sum of 3 consecutive elements.

Hint: Check all windows carefully — `5+2+8`, `2+8+1`, `8+1+9`, `1+9+3`.

Expected maximum sum: `18` (window `8, 1, 9`)

### Problem 2 — Maximum Average

```java
int[] numbers = {4, 2, 1, 7, 8, 1, 2};
int k = 3;
```

Find the maximum average of 3 consecutive elements.

Expected answer:

```text
Maximum window sum = 16 (for example, 7, 8, 1)
Average = 16 / 3 = 5.3333...
```

### Problem 3 — Fixed Window Sums

```java
int[] numbers = {10, 20, 30, 40, 50, 60};
int k = 2;
```

Print the sum of every consecutive window of size 2.

Expected output:

```text
30
50
70
90
110
```

### Problem 4 — Variable Window

```java
int[] numbers = {1, 2, 1, 1, 1, 3};
int target = 4;
```

Find the longest subarray whose sum is at most `4`.

Expected answer:

```text
Maximum Length = 3
```

(For example, `1, 2, 1` sums to 4. No 4-element window fits: `1+2+1+1 = 5`.)

### Problem 5 — Interview Question

Explain in simple English: why is Sliding Window faster than recalculating the sum of every window from scratch?

## Mini Quiz

1. What is Sliding Window mainly used for?
   - A. Sorting data only
   - B. Processing continuous subarrays or substrings
   - C. Creating objects

2. In a fixed window of size 3, how many elements are inside the window?
   - A. Always 3
   - B. It changes every step
   - C. Always 1

3. When moving a fixed window forward, what do we usually do?
   - A. Recalculate every element
   - B. Subtract the outgoing element and add the incoming element
   - C. Sort the array

4. What is the time complexity of optimized fixed Sliding Window?
   - A. O(n²)
   - B. O(log n)
   - C. O(n)

5. Does the variable-window sum technique in this lesson work directly with negative numbers?
   - A. Yes, always
   - B. No, not generally
   - C. Only with HashMap

<details>
<summary>Answer Key</summary>

1. **B** — Sliding Window is especially useful for continuous ranges in arrays and strings.
2. **A** — The window size remains fixed at 3.
3. **B** — This reuses the previous sum efficiently.
4. **C** — Each element is added and removed at most once.
5. **B** — Negative values can break the monotonic behaviour required by the simple expand/shrink strategy.

</details>

## Summary / Key Takeaways

- Sliding Window processes **continuous** ranges of an array or string.
- A **fixed window** maintains a constant size; slide it by subtracting the outgoing element and adding the incoming one.
- A **variable window** expands and shrinks based on a condition.
- Sliding Window can reduce brute-force O(n × k) or O(n²) solutions to O(n), with O(1) extra space.
- For variable windows with sum conditions, be careful with negative numbers.

**Next:** [Day 19 → String DSA Problems](day-19-string-dsa-problems.md)
