# Day 23 — Binary Search Interview Problems

On Day 22 you learned to find *an* occurrence of a value in a sorted array. Interview problems often ask for more precision when the array contains duplicates: where does the target **first** appear, where does it **last** appear, and **how many times** does it appear? Today you will answer all three — still in O(log n).

## Learning Objectives

By the end of this lesson, you will be able to:

- Revise the standard binary search loop and trace `left`, `right`, and `mid`
- Find the first occurrence of a target in a sorted array with duplicates
- Find the last occurrence of a target
- Count occurrences using `last - first + 1`
- Explain why all three problems stay O(log n) instead of O(n)

## 1. Binary Search Revision

Binary Search works on a **sorted array**. Instead of checking every element one by one, it repeatedly divides the search range into two halves — like searching a sorted list of patient IDs in a hospital system.

```java
int[] nums = {10, 20, 30, 40, 50, 60, 70};
int target = 50;
```

**Step 1:** `left = 0`, `right = 6`, `mid = 3`. `nums[3] = 40`. Since `40 < 50`, discard the left half: `left = mid + 1 = 4`.

**Step 2:** `left = 4`, `right = 6`, `mid = 5`. `nums[5] = 60`. Since `60 > 50`, discard the right half: `right = mid - 1 = 4`.

**Step 3:** `left = 4`, `right = 4`, `mid = 4`. `nums[4] = 50`. Target found at index `4`.

## 2. Binary Search Java Code

```java
public class Main {

    public static int binarySearch(int[] nums, int target) {
        int left = 0;
        int right = nums.length - 1;

        while (left <= right) {
            int mid = left + (right - left) / 2;

            if (nums[mid] == target) {
                return mid;
            } else if (nums[mid] < target) {
                left = mid + 1;   // search right half
            } else {
                right = mid - 1;  // search left half
            }
        }
        return -1;
    }

    public static void main(String[] args) {
        int[] nums = {10, 20, 30, 40, 50, 60, 70};
        System.out.println(binarySearch(nums, 50)); // 4
        System.out.println(binarySearch(nums, 35)); // -1
    }
}
```

Output:

```text
4
-1
```

| Condition | Meaning | Action |
|---|---|---|
| `nums[mid] == target` | Found | Return `mid` |
| `nums[mid] < target` | Target is larger | Search right half: `left = mid + 1` |
| `nums[mid] > target` | Target is smaller | Search left half: `right = mid - 1` |

Time complexity: **O(log n)** — each comparison discards half of the remaining elements.

## 3. Find the First Occurrence of a Number

**Problem:** Find the first occurrence of `20` in a sorted array containing duplicates.

```java
int[] nums = {10, 20, 20, 20, 30, 40};
int target = 20;
```

Expected output:

```text
First occurrence index: 1
```

### Logic

When we find the target, do **not** stop immediately — an earlier copy may exist:

- Store the current index in `result`.
- Continue searching in the **left** half (`right = mid - 1`).
- When the search area empties, `result` holds the first index.

### Java Code

```java
public class Main {

    public static int firstOccurrence(int[] nums, int target) {
        int left = 0;
        int right = nums.length - 1;
        int result = -1;

        while (left <= right) {
            int mid = left + (right - left) / 2;

            if (nums[mid] == target) {
                result = mid;       // remember this index
                right = mid - 1;    // but keep searching left
            } else if (nums[mid] < target) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
        return result;
    }

    public static void main(String[] args) {
        int[] nums = {10, 20, 20, 20, 30, 40};
        System.out.println("First occurrence index: " + firstOccurrence(nums, 20));
    }
}
```

Output:

```text
First occurrence index: 1
```

Think of a laboratory register where the same test code appears in several consecutive rows: finding one row is not enough — you want the first row of that block.

## 4. Find the Last Occurrence of a Number

The mirror image: when you find the target, store the index and keep searching **right**.

```java
public class Main {

    public static int lastOccurrence(int[] nums, int target) {
        int left = 0;
        int right = nums.length - 1;
        int result = -1;

        while (left <= right) {
            int mid = left + (right - left) / 2;

            if (nums[mid] == target) {
                result = mid;       // remember this index
                left = mid + 1;     // but keep searching right
            } else if (nums[mid] < target) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
        return result;
    }

    public static void main(String[] args) {
        int[] nums = {10, 20, 20, 20, 30, 40};
        System.out.println("Last occurrence index: " + lastOccurrence(nums, 20));
    }
}
```

Output:

```text
Last occurrence index: 3
```

### First vs last — the one-line difference

**First occurrence** — search left after a match:

```java
result = mid;
right = mid - 1;
```

**Last occurrence** — search right after a match:

```java
result = mid;
left = mid + 1;
```

Everything else in the two methods is identical. That single direction change is the heart of both interview problems.

## 5. Count Occurrences Using Binary Search

**Problem:** Count how many times a number appears in a sorted array.

```java
int[] nums = {10, 20, 20, 20, 30, 40};
int target = 20;
```

Expected output:

```text
Count: 3
```

Because duplicates sit in one consecutive block in a sorted array, we can calculate:

```text
Count = Last Index - First Index + 1
      = 3 - 1 + 1
      = 3
```

### Java Code

```java
public class Main {

    public static int firstOccurrence(int[] nums, int target) {
        int left = 0;
        int right = nums.length - 1;
        int result = -1;

        while (left <= right) {
            int mid = left + (right - left) / 2;

            if (nums[mid] == target) {
                result = mid;
                right = mid - 1;
            } else if (nums[mid] < target) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
        return result;
    }

    public static int lastOccurrence(int[] nums, int target) {
        int left = 0;
        int right = nums.length - 1;
        int result = -1;

        while (left <= right) {
            int mid = left + (right - left) / 2;

            if (nums[mid] == target) {
                result = mid;
                left = mid + 1;
            } else if (nums[mid] < target) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
        return result;
    }

    public static int countOccurrences(int[] nums, int target) {
        int first = firstOccurrence(nums, target);
        if (first == -1) {
            return 0; // target not present
        }
        int last = lastOccurrence(nums, target);
        return last - first + 1;
    }

    public static void main(String[] args) {
        int[] nums = {10, 20, 20, 20, 30, 40};
        System.out.println("Count: " + countOccurrences(nums, 20));
        System.out.println("Count: " + countOccurrences(nums, 25));
    }
}
```

Output:

```text
Count: 3
Count: 0
```

Note the guard: if the target is absent, `first` is `-1` and we return `0` instead of computing a meaningless subtraction.

### Why not just count with a loop?

A linear scan also counts correctly, but it is O(n). Two binary searches are O(log n) each, so counting stays **O(log n)** overall — a big difference when the sorted list holds a million sample numbers.

## Homework

### Problem 1 — Binary Search

```java
int[] nums = {5, 10, 15, 20, 25, 30};
int target = 25;
```

Find the index of the target. Expected output: `4`

### Problem 2 — Target Not Found

```java
int[] nums = {10, 20, 30, 40, 50};
int target = 35;
```

Expected output: `-1`

### Problem 3 — First Occurrence

```java
int[] nums = {2, 4, 4, 4, 6, 8};
int target = 4;
```

Expected output: `1`

### Problem 4 — Last Occurrence

```java
int[] nums = {2, 4, 4, 4, 6, 8};
int target = 4;
```

Expected output: `3`

### Problem 5 — Count Occurrences

```java
int[] nums = {1, 2, 2, 2, 2, 3, 4};
int target = 2;
```

Expected output: `4`

## Mini Quiz

1. Binary Search requires which condition?
   - A. Array must be sorted
   - B. Array must contain duplicates
   - C. Array must contain only positive numbers

2. What is the time complexity of Binary Search?
   - A. O(n)
   - B. O(log n)
   - C. O(n²)

3. To find the first occurrence, after finding the target we should:
   - A. Stop immediately
   - B. Continue searching left
   - C. Continue searching right

4. To find the last occurrence, after finding the target we should:
   - A. Continue searching right
   - B. Continue searching left
   - C. Stop immediately

5. If the target is not found, what should the result be?
   - A. `0`
   - B. `null`
   - C. `-1`

<details>
<summary>Answer Key</summary>

1. **A** — Halving only works when the order tells you which side the target must be on.
2. **B** — Each comparison discards half of the remaining elements.
3. **B** — Store the index, then search left for an earlier copy.
4. **A** — Store the index, then search right for a later copy.
5. **C** — `-1` is never a valid index, so it safely means "not found".

</details>

## Summary / Key Takeaways

- Standard binary search returns as soon as it finds the target; first/last occurrence searches **store the index and keep searching** in one direction.
- First occurrence: after a match, `right = mid - 1`. Last occurrence: after a match, `left = mid + 1`.
- Count = `last - first + 1`, with a guard returning `0` when the target is absent.
- All three problems run in **O(log n)**, far faster than a linear O(n) scan on large sorted data.

**Next:** [Day 24 → Recursion and Backtracking](day-24-recursion-and-backtracking.md)
