# Day 22 — Binary Search in Java

**Binary Search** is one of the most important searching algorithms in DSA and Java interviews. You met the idea briefly on Day 7 and saw its O(log n) complexity on Day 13; today you will master the logic properly — the iterative version, the recursive version, and the common mistakes that catch beginners.

## Learning Objectives

By the end of this lesson, you will be able to:

- Explain how binary search repeatedly halves the search area in a sorted array
- Trace `low`, `high`, and `mid` through a search step by step
- Write iterative binary search from memory and return `-1` when the target is not found
- Explain why `mid = low + (high - low) / 2` is safer than `(low + high) / 2`
- Write the recursive version and compare it with the iterative one
- Compare Linear Search and Binary Search, and avoid the classic binary search bugs

## 1. What Is Binary Search?

Binary Search finds an element in a **sorted array** by repeatedly dividing the search area into two halves.

Imagine searching for a word in a dictionary. You don't start from the first page and check every word. You open the middle and decide whether to search the left or right side. The same idea works for a sorted list of patient IDs or sample numbers in a laboratory system.

### Example

```java
int[] nums = {10, 20, 30, 40, 50, 60, 70};
int target = 60;
```

```text
Index:  0   1   2   3   4   5   6
Value: 10  20  30  40  50  60  70
```

We want to find `60`.

### Step by step

**Step 1 — Check the middle.** The middle value of `{10, 20, 30, 40, 50, 60, 70}` is `40` (index 3). Since `60 > 40`, the target can only be in the right half — discard everything up to and including index 3.

**Step 2 — Search the right half.** The remaining range is `{50, 60, 70}` (indices 4–6). Its middle value is `60` (index 5).

**Target found at index 5** — in just 2 comparisons, instead of checking 10, 20, 30, 40, 50, 60 one by one.

## 2. Binary Search Logic

We use three variables:

- `low` — starting index of the current search area
- `high` — ending index of the current search area
- `mid` — middle index

```java
int mid = low + (high - low) / 2;
```

Why not simply `(low + high) / 2`? Because `low + high` can overflow the `int` range when both values are very large. The formula above computes the same middle index without that risk — a detail interviewers like to hear.

The decision at each step:

```text
If nums[mid] == target:
    Target found — return mid

If nums[mid] < target:
    Target is in the right half — set low = mid + 1

If nums[mid] > target:
    Target is in the left half — set high = mid - 1
```

Repeat while `low <= high`. If `low` passes `high`, the search area is empty and the target is not in the array.

## 3. Binary Search — Java Code (Iterative)

```java
public class Main {
    public static void main(String[] args) {

        int[] nums = {10, 20, 30, 40, 50, 60, 70};
        int target = 60;

        int low = 0;
        int high = nums.length - 1;
        int result = -1;

        while (low <= high) {
            int mid = low + (high - low) / 2;

            if (nums[mid] == target) {
                result = mid;
                break;
            } else if (nums[mid] < target) {
                low = mid + 1;   // search the right half
            } else {
                high = mid - 1;  // search the left half
            }
        }

        System.out.println(result); // 5
    }
}
```

Note the `+ 1` and `- 1`: we have already checked `nums[mid]`, so the next search area must exclude it. Forgetting this is the number one cause of infinite loops in binary search.

## 4. When the Target Is Not Found

If the target is not in the array, `low` eventually becomes greater than `high`, the loop ends, and `result` stays at its initial value of `-1` — the conventional "not found" answer, since `-1` is never a valid index.

For example, searching for `65` in `{10, 20, 30, 40, 50, 60, 70}` checks 40 (go right), 60 (go right), 70 (go left) — then the search area is empty, so the method returns `-1`.

## 5. Linear Search vs Binary Search

| Algorithm | Time Complexity | Requirement |
| --- | --- | --- |
| Linear Search | O(n) | Any array |
| Binary Search | O(log n) | Sorted array |

For 1,000 elements, Binary Search needs around 10 comparisons in the worst case, because 2¹⁰ = 1024. For 1,000,000 elements it needs only about 20. Each comparison halves what remains — that is the power of O(log n).

> **Important:** Binary Search is only valid when the data is sorted according to the order being searched. On unsorted data it can silently return `-1` for a value that is actually present.

## 6. Recursive Binary Search

You can also solve Binary Search using recursion (Day 11): each call checks the middle and recurses into one half. The base case is an empty search area, `low > high`.

```java
public class Main {

    static int binarySearch(int[] nums, int low, int high, int target) {

        if (low > high) {
            return -1; // base case: search area is empty
        }

        int mid = low + (high - low) / 2;

        if (nums[mid] == target) {
            return mid;
        } else if (nums[mid] < target) {
            return binarySearch(nums, mid + 1, high, target); // right half
        } else {
            return binarySearch(nums, low, mid - 1, target);  // left half
        }
    }

    public static void main(String[] args) {

        int[] nums = {10, 20, 30, 40, 50, 60, 70};

        System.out.println(binarySearch(nums, 0, nums.length - 1, 60)); // 5
        System.out.println(binarySearch(nums, 0, nums.length - 1, 65)); // -1
    }
}
```

> **Interview tip:** For beginners, master the iterative version first. It is easy to trace and avoids recursion stack overhead.

## 7. Common Binary Search Mistakes

Watch out for these bugs:

- Forgetting the `+ 1` in `low = mid + 1` — the search area may never shrink, causing an infinite loop.
- Forgetting the `- 1` in `high = mid - 1` — same problem on the other side.
- Using `while (low < high)` instead of `while (low <= high)` — when `low == high` there is still one element left to check.
- Using `(low + high) / 2` on very large indices — risk of integer overflow; prefer `low + (high - low) / 2`.
- Running binary search on an array that is not sorted.

## Homework

### Problem 1 — Find the Index

```java
int[] nums = {5, 10, 15, 20, 25, 30};
int target = 20;
```

Expected output: `3`

### Problem 2 — Target Not Found

```java
int[] nums = {2, 4, 6, 8, 10};
int target = 7;
```

Expected output: `-1`

### Problem 3 — Find the Index

```java
int[] nums = {11, 22, 33, 44, 55, 66, 77};
int target = 66;
```

Expected output: `5`

### Problem 4 — Write Binary Search

Write the iterative Binary Search method from memory, without looking at Section 3. Test it with a target that exists and one that does not.

### Problem 5 — Understand the Logic

```java
int[] nums = {10, 20, 30, 40, 50};
int target = 10;
```

What is the first `mid` index? Which direction does the algorithm search next?

<details>
<summary>Homework Answers</summary>

1. `3` — `20` is at index 3.
2. `-1` — `7` is not in the array, so the search area empties and the method returns `-1`.
3. `5` — `66` is at index 5.
4. Your method should loop `while (low <= high)`, compute `mid = low + (high - low) / 2`, and move `low = mid + 1` or `high = mid - 1` until the target is found or the area is empty.
5. The first `mid` index is `2` (value `30`). Since `10 < 30`, the algorithm searches the **left** half next, setting `high = 1`.

</details>

## Mini Quiz

1. Binary Search requires which condition?
   - A. The array must be sorted
   - B. The array must have duplicates
   - C. The array must contain only positive numbers

2. What is Binary Search time complexity?
   - A. O(n)
   - B. O(log n)
   - C. O(n²)

3. What does `low = mid + 1` mean?
   - A. Search the left half
   - B. Search the right half
   - C. Target found

4. If the target is not found, what does our method return?
   - A. `0`
   - B. `1`
   - C. `-1`

5. For `nums = {10, 20, 30, 40, 50}`, what is the first middle index?
   - A. 1
   - B. 2
   - C. 3

<details>
<summary>Answer Key</summary>

1. **A** — Halving only works when the order tells you which side the target must be on.
2. **B** — Each comparison discards half of the remaining elements.
3. **B** — Moving `low` past `mid` restricts the search to the right half.
4. **C** — `-1` is the conventional "not found" result, since it is never a valid index.
5. **B** — `mid = 0 + (4 - 0) / 2 = 2`.

</details>

## Summary / Key Takeaways

- Binary Search works on a **sorted** array by repeatedly checking the middle and discarding half of the search area — **O(log n)**.
- The three variables are `low`, `high`, and `mid`, with `mid = low + (high - low) / 2` to avoid integer overflow.
- Loop `while (low <= high)`; move with `low = mid + 1` (right half) or `high = mid - 1` (left half); return `-1` if the area empties.
- The recursive version expresses the same logic with the base case `low > high`, but the iterative version is the one to master first.
- Never run binary search on unsorted data.

## What to Learn Next

You can now find *an* occurrence of a value in a sorted array. Real interview problems often ask for more precision when duplicates exist:

- **Binary Search Interview Problems:** find the **first occurrence** and **last occurrence** of a target in a sorted array, and use them to **count the total number of occurrences** — all still in O(log n).

**Next:** [Day 23 → Binary Search Interview Problems](day-23-binary-search-interview-problems.md)

Return to the course index: [Course README](../README.md)
