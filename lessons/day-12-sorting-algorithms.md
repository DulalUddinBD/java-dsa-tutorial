# Day 12 — Sorting Algorithms

Sorting is one of the most important topics in Data Structures and Algorithms. Imagine a hospital system containing patient test results in random order — to review them properly, you want them arranged from lowest to highest. That process is **sorting**. In this lesson you will implement the three fundamental sorting algorithms — Bubble Sort, Selection Sort, and Insertion Sort — compare them, and learn the built-in sorting Java provides for real projects.

## Learning Objectives

By the end of this lesson, you will be able to:

- Explain what sorting is, in ascending and descending order
- Implement Bubble Sort, Selection Sort, and Insertion Sort in Java
- Trace each algorithm pass by pass on a small array
- Compare the three algorithms by best, average, and worst-case time complexity
- Optimise Bubble Sort with an early-exit flag
- Sort arrays and lists using `Arrays.sort()` and `Collections.sort()`

## 1. What Is Sorting?

Sorting means arranging data in a particular order:

- **Ascending:** smallest to largest — `10, 20, 30, 40, 50`
- **Descending:** largest to smallest — `50, 40, 30, 20, 10`

```text
Before sorting:   50  20  40  10  30
Ascending order:  10  20  30  40  50
Descending order: 50  40  30  20  10
```

In a laboratory system, sorting is used constantly: test results by value, samples by collection time, patient reports by ID or date.

## 2. Bubble Sort

Bubble Sort is the most beginner-friendly sorting algorithm. It compares two neighbouring elements; if the left element is greater than the right element, it swaps them. It repeats this until the array is sorted — large values "bubble up" to the end.

### Worked Example

Array: `{5, 3, 8, 2, 1}`

```text
Pass 1:
  Compare 5 and 3 -> swap    : 3 5 8 2 1
  Compare 5 and 8 -> no swap : 3 5 8 2 1
  Compare 8 and 2 -> swap    : 3 5 2 8 1
  Compare 8 and 1 -> swap    : 3 5 2 1 8   <- largest value (8) is now last

Initial: 5 3 8 2 1
Pass 1:  3 5 2 1 8
Pass 2:  3 2 1 5 8
Pass 3:  2 1 3 5 8
Pass 4:  1 2 3 5 8

Sorted:  1 2 3 5 8
```

### Java Implementation

```java
public class BubbleSort {
    public static void main(String[] args) {
        int[] numbers = {5, 3, 8, 2, 1};

        for (int i = 0; i < numbers.length - 1; i++) {
            for (int j = 0; j < numbers.length - 1 - i; j++) {
                if (numbers[j] > numbers[j + 1]) {
                    int temp = numbers[j];
                    numbers[j] = numbers[j + 1];
                    numbers[j + 1] = temp;
                }
            }
        }

        for (int number : numbers) {
            System.out.print(number + " ");
        }
    }
}
```

Output: `1 2 3 5 8`

### Understanding the Nested Loops

- The **outer loop** controls the passes. After each pass, one more element at the end is in its final position.
- The **inner loop** compares neighbouring pairs. It stops at `numbers.length - 1 - i` because the last `i` elements are already sorted.
- The swap uses a temporary variable: save `numbers[j]`, overwrite it, then place the saved value.

**Time complexity:** Best O(n²) for this basic version (O(n) when optimised — see Section 6), Average O(n²), Worst O(n²).

## 3. Selection Sort

Selection Sort repeatedly finds the **smallest** element in the unsorted portion of the array and swaps it into the next sorted position.

### Worked Example

Array: `{5, 3, 8, 2, 1}`

```text
Pass 1: Smallest in [5, 3, 8, 2, 1] is 1 -> swap with 5 : 1 3 8 2 5
Pass 2: Smallest in [3, 8, 2, 5]    is 2 -> swap with 3 : 1 2 8 3 5
Pass 3: Smallest in [8, 3, 5]       is 3 -> swap with 8 : 1 2 3 8 5
Pass 4: Smallest in [8, 5]          is 5 -> swap with 8 : 1 2 3 5 8

Sorted: 1 2 3 5 8
```

After Pass 1, the first position is sorted and never changes again.

### Java Implementation

```java
public class SelectionSort {
    public static void main(String[] args) {
        int[] numbers = {5, 3, 8, 2, 1};

        for (int i = 0; i < numbers.length - 1; i++) {
            int minIndex = i;

            // Find the smallest element in the unsorted portion
            for (int j = i + 1; j < numbers.length; j++) {
                if (numbers[j] < numbers[minIndex]) {
                    minIndex = j;
                }
            }

            // Swap it into position i
            int temp = numbers[minIndex];
            numbers[minIndex] = numbers[i];
            numbers[i] = temp;
        }

        for (int number : numbers) {
            System.out.print(number + " ");
        }
    }
}
```

Output: `1 2 3 5 8`

**Time complexity:** Best O(n²), Average O(n²), Worst O(n²). Selection Sort always scans the whole unsorted portion, even if the array is already sorted — but it performs at most one swap per pass, which can be useful when swapping is expensive.

## 4. Insertion Sort

Insertion Sort works the way most people arrange playing cards in their hand: take the next card and insert it into its correct position among the cards already sorted.

### Worked Example

Array: `{5, 3, 8, 2, 1}`

```text
Start:        [5] | 3 8 2 1     (5 is the sorted portion)
Insert 3:     [3, 5] | 8 2 1
Insert 8:     [3, 5, 8] | 2 1   (8 is already in place)
Insert 2:     [2, 3, 5, 8] | 1  (shift 8, 5, 3 right, insert 2)
Insert 1:     [1, 2, 3, 5, 8]   (shift everything right, insert 1)

Sorted: 1 2 3 5 8
```

### Java Implementation

```java
public class InsertionSort {
    public static void main(String[] args) {
        int[] numbers = {5, 3, 8, 2, 1};

        for (int i = 1; i < numbers.length; i++) {
            int key = numbers[i];
            int j = i - 1;

            // Shift larger elements one position to the right
            while (j >= 0 && numbers[j] > key) {
                numbers[j + 1] = numbers[j];
                j--;
            }

            numbers[j + 1] = key;
        }

        for (int number : numbers) {
            System.out.print(number + " ");
        }
    }
}
```

Output: `1 2 3 5 8`

### Understanding the Important Code

- `int key = numbers[i];` — stores the value we want to insert.
- `while (j >= 0 && numbers[j] > key)` — checks whether the previous value is larger than the key.
- `numbers[j + 1] = numbers[j];` — moves the larger value one position to the right.
- `numbers[j + 1] = key;` — inserts the key into its correct position.

**Time complexity:** Best O(n) when the array is already sorted, Average O(n²), Worst O(n²). Insertion Sort is very efficient for small or nearly sorted data.

## 5. Comparing the Three Algorithms

This comparison is important for Java interviews:

| Feature | Bubble Sort | Selection Sort | Insertion Sort |
| --- | --- | --- | --- |
| Main idea | Swap neighbours | Select minimum | Insert in correct position |
| Best time | O(n)* | O(n²) | O(n) |
| Average time | O(n²) | O(n²) | O(n²) |
| Worst time | O(n²) | O(n²) | O(n²) |
| Stable? | Yes | No (standard version) | Yes |
| In-place? | Yes | Yes | Yes |

\* Bubble Sort's best case is O(n) only when optimised with a swap flag (Section 6); the basic implementation in Section 2 is O(n²).

> **Recommendation:** Learn all three, but focus particularly on understanding Insertion Sort and how its inner loop works — it is the one most often asked about, and its idea is reused inside Java's own sorting implementations for small arrays.

## 6. Optimised Bubble Sort

We can improve Bubble Sort by checking whether any swap happened during a pass. If no swap happened, the array is already sorted and we can stop early.

```java
public class OptimizedBubbleSort {
    public static void main(String[] args) {
        int[] numbers = {10, 20, 30, 40, 50};

        for (int i = 0; i < numbers.length - 1; i++) {
            boolean swapped = false;

            for (int j = 0; j < numbers.length - 1 - i; j++) {
                if (numbers[j] > numbers[j + 1]) {
                    int temp = numbers[j];
                    numbers[j] = numbers[j + 1];
                    numbers[j + 1] = temp;
                    swapped = true;
                }
            }

            if (!swapped) {
                break; // Already sorted — stop early
            }
        }

        for (int number : numbers) {
            System.out.print(number + " ");
        }
    }
}
```

Because the input is already sorted, the algorithm performs one pass and stops. Best-case complexity: **O(n)**.

## 7. Java Built-In Sorting

In real Java development, you rarely implement these algorithms by hand — Java provides efficient built-in sorting.

### Sort an Array

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {
        int[] numbers = {50, 20, 40, 10, 30};

        Arrays.sort(numbers);

        System.out.println(Arrays.toString(numbers)); // [10, 20, 30, 40, 50]
    }
}
```

### Sort an `ArrayList`

```java
import java.util.ArrayList;
import java.util.Collections;

public class Main {
    public static void main(String[] args) {
        ArrayList<Integer> numbers = new ArrayList<>();

        numbers.add(50);
        numbers.add(20);
        numbers.add(40);
        numbers.add(10);
        numbers.add(30);

        Collections.sort(numbers);

        System.out.println(numbers); // [10, 20, 30, 40, 50]
    }
}
```

### Descending Order

For a list:

```java
Collections.sort(numbers, Collections.reverseOrder());
```

For a primitive `int[]`, sort ascending with `Arrays.sort()` and then reverse the array manually (or use an `Integer[]` with `Arrays.sort(array, Collections.reverseOrder())`).

## Homework

### Problem 1 — Bubble Sort
Sort `{40, 10, 50, 20, 30}` in ascending order using Bubble Sort.
Expected: `10 20 30 40 50`

### Problem 2 — Descending Order
Using Bubble Sort, sort `{10, 50, 20, 40, 30}` in descending order.
Expected: `50 40 30 20 10`
*Hint: Change the comparison condition.*

### Problem 3 — Selection Sort
Sort `{64, 25, 12, 22, 11}` using Selection Sort.
Expected: `11 12 22 25 64`

### Problem 4 — Insertion Sort
Sort `{9, 5, 1, 4, 3}` using Insertion Sort.
Expected: `1 3 4 5 9`

### Problem 5 — Count Swaps
Using Bubble Sort, sort `{3, 2, 1}` and count the total number of swaps.
Expected answer: `3`

### Problem 6 — Find the Largest Value
Sort `{45, 10, 90, 25, 60}` in ascending order, then print the largest value.
Expected answer: `90`

## Mini Quiz

1. Which sorting algorithm compares neighbouring elements?
   - A. Selection Sort
   - B. Bubble Sort
   - C. Insertion Sort

2. Which sorting algorithm repeatedly selects the smallest element?
   - A. Bubble Sort
   - B. Insertion Sort
   - C. Selection Sort

3. Which sorting algorithm works like arranging playing cards?
   - A. Insertion Sort
   - B. Bubble Sort
   - C. Selection Sort

4. What is the best-case time complexity of Insertion Sort?
   - A. O(n²)
   - B. O(n)
   - C. O(log n)

5. Which Java method sorts a primitive `int` array?
   - A. `Collections.sort()`
   - B. `Arrays.sort()`
   - C. `ArrayList.sort()`

<details>
<summary>Answer Key</summary>

1. **B** — Bubble Sort compares adjacent elements and swaps them when they are out of order.
2. **C** — Selection Sort finds the minimum in the unsorted portion and puts it in the next position.
3. **A** — Insertion Sort inserts each new value into its correct position in the sorted portion.
4. **B** — When the array is already sorted, each element needs only one comparison.
5. **B** — `Arrays.sort()` is the standard method for sorting primitive arrays.

</details>

## Summary / Key Takeaways

- **Bubble Sort** — compare neighbours and swap.
- **Selection Sort** — find the smallest element and place it correctly.
- **Insertion Sort** — insert each element into its correct position; excellent for small or nearly sorted data.
- **Built-in sorting** — use `Arrays.sort()` and `Collections.sort()` in real projects.
- Don't just memorise the code. Take an array like `{5, 3, 8, 2, 1}` and manually trace every pass — understanding how the values move matters more than memorising the algorithm.

**Next:** [Day 13 — Big O and Time Complexity →](day-13-big-o-and-time-complexity.md)
