# Day 7 — Array Problem Solving & Searching

> **Level:** DSA Foundation — Beginner

Today we improve your ability to solve common DSA interview problems using arrays. You will reverse arrays two different ways, find the second-largest element, detect duplicates, and study the two fundamental search algorithms — linear search and binary search.

## Learning Objectives

By the end of this lesson, you will be able to:

- Reverse an array by printing it backwards and by reversing it in place
- Reverse an array in place using the **two-pointer** technique
- Find the second-largest element in a single pass
- Find duplicate values in an array
- Implement and explain linear search
- Implement and explain binary search, and state its precondition
- Compare the time complexity of linear and binary search

---

## 1. Reverse an Array

Original array:

| Index | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| Value | 10 | 20 | 30 | 40 | 50 |

Reversed array:

| Index | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| Value | 50 | 40 | 30 | 20 | 10 |

### Approach 1 — print in reverse order

The simplest approach loops from the last index down to `0`. Note that this only *prints* the elements in reverse — the array itself is unchanged.

```java
public class ReverseArray {
    public static void main(String[] args) {
        int[] numbers = {10, 20, 30, 40, 50};

        for (int i = numbers.length - 1; i >= 0; i--) {
            System.out.println(numbers[i]);
        }
    }
}
```

Output:

```text
50
40
30
20
10
```

### Approach 2 — reverse in place with two pointers

This is a very important DSA technique. Instead of using extra memory, we swap elements inside the same array:

- `left` starts at index `0`.
- `right` starts at the last index.
- Swap the two values.
- Move `left` forward and `right` backward.
- Stop when `left >= right`.

```java
public class ReverseArrayInPlace {
    public static void main(String[] args) {
        int[] numbers = {10, 20, 30, 40, 50};

        int left = 0;
        int right = numbers.length - 1;

        while (left < right) {
            int temp = numbers[left];
            numbers[left] = numbers[right];
            numbers[right] = temp;

            left++;
            right--;
        }

        for (int number : numbers) {
            System.out.print(number + " ");
        }
    }
}
```

Output:

```text
50 40 30 20 10
```

Step by step: swap `10`↔`50`, then swap `20`↔`40`; the middle element `30` is already in place, and the pointers meet. Time complexity is O(n) and extra space is O(1).

In a hospital system, you might use this to display the most recent patient registrations first when the underlying list is stored oldest-first.

---

## 2. Find the Second-Largest Element

Track the largest and second-largest values in a single pass. When a new largest value appears, the old largest becomes the second largest.

```java
public class SecondLargest {
    public static void main(String[] args) {
        int[] numbers = {10, 45, 20, 90, 60};

        int largest = Integer.MIN_VALUE;
        int secondLargest = Integer.MIN_VALUE;

        for (int number : numbers) {
            if (number > largest) {
                secondLargest = largest;
                largest = number;
            } else if (number > secondLargest && number != largest) {
                secondLargest = number;
            }
        }

        System.out.println("Largest: " + largest);
        System.out.println("Second largest: " + secondLargest);
    }
}
```

Output:

```text
Largest: 90
Second largest: 60
```

The condition `number != largest` matters: without it, a repeated maximum value (for example, two samples with the same highest test result) would incorrectly be reported as both largest and second largest.

---

## 3. Find Duplicate Values

Compare every element with every element after it. If two are equal, you have found a duplicate.

```java
public class FindDuplicates {
    public static void main(String[] args) {
        int[] numbers = {10, 20, 30, 20, 40, 10};

        for (int i = 0; i < numbers.length; i++) {
            for (int j = i + 1; j < numbers.length; j++) {
                if (numbers[i] == numbers[j]) {
                    System.out.println("Duplicate: " + numbers[j]);
                }
            }
        }
    }
}
```

Output:

```text
Duplicate: 20
Duplicate: 10
```

Because this uses nested loops, its time complexity is O(n²). Later, when you learn `HashSet`, you will see how to do this in O(n). Duplicate detection is a real laboratory problem too — for example, catching the same sample ID being registered twice.

---

## 4. Linear Search in Detail

Linear search checks elements one by one, from the beginning, until it finds the target or reaches the end of the array.

```java
public class LinearSearch {
    public static void main(String[] args) {
        int[] numbers = {10, 20, 30, 40, 50};
        int target = 40;

        int foundIndex = -1;

        for (int i = 0; i < numbers.length; i++) {
            if (numbers[i] == target) {
                foundIndex = i;
                break;
            }
        }

        if (foundIndex != -1) {
            System.out.println("Found at index: " + foundIndex);
        } else {
            System.out.println("Not Found");
        }
    }
}
```

Output:

```text
Found at index: 3
```

Searching for `40`: index 0 (`10`) — not matched; index 1 (`20`) — not matched; index 2 (`30`) — not matched; index 3 (`40`) — **found!**

**Key facts about linear search:**

- Works on **any** array — sorted or unsorted.
- Best case O(1) (target is first), worst case O(n) (target is last or absent).
- Uses the sentinel value `-1` for "not found", because `-1` is never a valid index.

---

## 5. Binary Search

Binary search is much faster, but it has one strict precondition:

> **The array must be sorted.**

Example:

```java
int[] numbers = {10, 20, 30, 40, 50, 60, 70};
```

Search for `60`. Instead of checking from the beginning, we check the middle:

- **Step 1 — Check the middle.** The middle element is `40`. Since `60` is greater than `40`, ignore the entire left half.
- **Step 2 — Search the right half.** The middle of the remaining range is `60`. Target found!

Each step throws away half of the remaining elements — that is what makes binary search so fast.

```java
public class BinarySearch {
    public static void main(String[] args) {
        int[] numbers = {10, 20, 30, 40, 50, 60, 70};
        int target = 60;

        int low = 0;
        int high = numbers.length - 1;
        int foundIndex = -1;

        while (low <= high) {
            int mid = (low + high) / 2;

            if (numbers[mid] == target) {
                foundIndex = mid;
                break;
            } else if (numbers[mid] < target) {
                low = mid + 1;      // search the right half
            } else {
                high = mid - 1;     // search the left half
            }
        }

        if (foundIndex != -1) {
            System.out.println("Found at index: " + foundIndex);
        } else {
            System.out.println("Not Found");
        }
    }
}
```

Output:

```text
Found at index: 5
```

Think of looking up a patient ID in a sorted register book: you open the middle page, decide whether the ID is before or after it, and repeat with only half the book. You never flip page by page from the start.

---

## 6. Linear Search vs Binary Search

| Feature | Linear Search | Binary Search |
|---|---|---|
| Array must be sorted? | No | **Yes** |
| Strategy | Check one by one | Halve the search range each step |
| Worst-case time complexity | O(n) | O(log n) |
| Best for | Small or unsorted data | Large, sorted data |

For 1,000,000 sorted elements, linear search may need up to 1,000,000 checks, while binary search needs at most about 20 — because 2²⁰ ≈ 1,000,000.

> **Focus especially on two things:** reversing an array with two pointers, and understanding binary search. These techniques appear frequently in Java DSA interviews.

---

## Homework

### Problem 1 — Reverse an Array In Place

Given `int[] numbers = {5, 15, 25, 35, 45};`, reverse the array using the two-pointer technique and print the result.

Expected output:

```text
45 35 25 15 5
```

### Problem 2 — Find the Second Largest

Given `int[] numbers = {30, 10, 80, 50, 80, 20};`, find and print the second-largest **distinct** value.

Expected output:

```text
Second largest: 50
```

### Problem 3 — Find Duplicates

Given `int[] sampleIds = {101, 102, 103, 101, 104, 102};`, print each duplicate sample ID once or more, using nested loops.

### Problem 4 — Linear Search

Given `int[] numbers = {15, 25, 35, 45, 55};` and target `35`, print the index where the target is found, or `Not Found` if it is absent. Then repeat with target `99`.

### Problem 5 — Binary Search

Given the sorted array `int[] numbers = {5, 15, 25, 35, 45, 55, 65};`, use binary search to find `45` and print its index.

Expected output:

```text
Found at index: 4
```

### Problem 6 — Count Occurrences

Given `int[] numbers = {10, 20, 10, 30, 10, 40};`, count how many times `10` occurs.

Expected output:

```text
Count = 3
```

---

## Mini Quiz

1. In the two-pointer reversal technique, when should the swapping stop?
   - A. When `left < right`
   - B. When `left >= right`
   - C. When `right == 0`
   - D. After one swap

2. What is the extra space complexity of reversing an array in place with two pointers?
   - A. O(n)
   - B. O(n²)
   - C. O(1)
   - D. O(log n)

3. What is the essential precondition for binary search?
   - A. The array must contain no duplicates
   - B. The array must be sorted
   - C. The array must have an even number of elements
   - D. The target must be in the array

4. What is the worst-case time complexity of binary search?
   - A. O(1)
   - B. O(n)
   - C. O(n²)
   - D. O(log n)

5. In linear search, why is `-1` commonly used as the initial value of `foundIndex`?
   - A. Because arrays start at index -1
   - B. Because `-1` is never a valid index, so it safely means "not found"
   - C. Because the target is always positive
   - D. Because the loop starts at -1

<details>
<summary>Answer Key</summary>

1. **B** — Once the pointers meet or cross (`left >= right`), all necessary swaps are complete.
2. **C** — Only a single temporary variable is used, regardless of the array size.
3. **B** — Binary search can only discard half the range safely when the array is sorted.
4. **D** — Each step halves the remaining range, giving O(log n).
5. **B** — `-1` cannot be a real index, so it works as a "not found" sentinel.

</details>

---

## Summary / Key Takeaways

- Print-reverse is easy, but the **two-pointer** technique reverses an array in place in O(n) time and O(1) extra space.
- Second-largest can be found in one pass by promoting the old largest when a new largest appears — and by ignoring values equal to the largest.
- Nested-loop duplicate detection works but costs O(n²); faster set-based methods come later.
- Linear search works on any array and is O(n); binary search needs a **sorted** array and is O(log n).
- Always state the precondition and complexity of an algorithm — interviewers ask for both.

### Completion Checklist

- [ ] Reverse an array by printing it backwards
- [ ] Reverse an array in place with two pointers
- [ ] Find the second-largest element
- [ ] Find duplicate values
- [ ] Implement linear search and explain its complexity
- [ ] Implement binary search and state its precondition
- [ ] Compare linear search and binary search

**Next:** [Day 8 →](day-08-arraylist-and-dynamic-arrays.md)
