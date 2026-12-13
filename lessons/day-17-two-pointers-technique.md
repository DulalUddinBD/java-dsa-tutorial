# Day 17 — Two Pointers Technique

The **Two Pointers technique** is one of the most useful patterns in Java coding interviews. Instead of comparing every pair of elements with nested loops, you track two positions in the data and move them intelligently — often turning an O(n²) solution into an O(n) one. In this lesson you will use it to reverse an array, solve Two Sum on a sorted array, check palindromes, and remove duplicates.

## Learning Objectives

By the end of this lesson, you will be able to:

- Explain what two pointers are and where they usually start
- Reverse an array in place by swapping from both ends
- Solve Two Sum on a **sorted** array by moving pointers based on the sum
- Check whether a string is a palindrome by comparing characters from both ends
- Remove duplicates from a sorted array in place
- Recognise when Two Pointers is a better choice than nested loops

## 1. What Is Two Pointers?

Two Pointers means using two variables to keep track of positions in a data structure, usually an array or a string.

Think about two people checking patient records:

- Person 1 starts from the beginning.
- Person 2 starts from the end.
- Both move toward each other.

Instead of using nested loops, we can sometimes solve the problem with a single loop.

```java
int[] numbers = {10, 20, 30, 40, 50};

int left = 0;
int right = numbers.length - 1;
```

Initial positions:

| Index | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| Value | 10 | 20 | 30 | 40 | 50 |
| Pointer | LEFT | | | | RIGHT |

- `left` starts at index `0`.
- `right` starts at the last index, `numbers.length - 1`.

> The most common pattern is **opposite ends**: `left` moves forward, `right` moves backward, and the loop stops when the pointers meet or cross (`left < right`).

## 2. Problem 1 — Reverse an Array

**Problem:** Reverse the array below **without creating another array**.

```java
int[] numbers = {10, 20, 30, 40, 50};
```

Expected output:

```text
50 40 30 20 10
```

### Step 1 — Understand the logic

Swap the first and last elements, then move both pointers inward:

| Step | Array | left | right | Action |
| --- | --- | --- | --- | --- |
| 1 | `10 20 30 40 50` | 0 | 4 | Swap 10 and 50 |
| 2 | `50 20 30 40 10` | 1 | 3 | Swap 20 and 40 |
| 3 | `50 40 30 20 10` | 2 | 2 | Pointers meet at 30 — stop |

### Step 2 — Java code

```java
public class Main {

    public static void main(String[] args) {

        int[] numbers = {10, 20, 30, 40, 50};

        int left = 0;
        int right = numbers.length - 1;

        while (left < right) {
            // Swap the elements at the two pointers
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

- **Time Complexity: O(n)** — each pair is swapped once.
- **Space Complexity: O(1)** — we use only a few extra variables; the array is reversed in place.

## 3. Problem 2 — Two Sum in a Sorted Array

On Day 16 you solved Two Sum using a `HashMap`. Today we solve it using Two Pointers — which works when the array is **sorted**.

### Problem

```java
int[] numbers = {1, 2, 3, 4, 6, 8, 9};
int target = 10;
```

Find all pairs of numbers whose sum equals `10`.

Expected output:

```text
1 + 9 = 10
2 + 8 = 10
4 + 6 = 10
```

### Step 1 — Logic

Start from both ends and calculate the sum:

```java
int left = 0;
int right = numbers.length - 1;
int sum = numbers[left] + numbers[right];
```

Rules:

- If `sum` equals the target → found a pair; move both pointers inward to look for more pairs.
- If `sum` is **less** than the target → move `left` forward (this increases the sum).
- If `sum` is **greater** than the target → move `right` backward (this decreases the sum).

Why does this work? Because the array is **sorted** — moving `left` forward always gives a larger value, and moving `right` backward always gives a smaller value. That is what lets us decide which pointer to move without checking every pair.

### Step 2 — Java code

```java
public class Main {

    public static void main(String[] args) {

        int[] numbers = {1, 2, 3, 4, 6, 8, 9};
        int target = 10;

        int left = 0;
        int right = numbers.length - 1;

        while (left < right) {
            int sum = numbers[left] + numbers[right];

            if (sum == target) {
                System.out.println(numbers[left] + " + " + numbers[right] + " = " + target);
                left++;
                right--;
            } else if (sum < target) {
                left++;   // Need a larger sum
            } else {
                right--;  // Need a smaller sum
            }
        }
    }
}
```

Output:

```text
1 + 9 = 10
2 + 8 = 10
4 + 6 = 10
```

- **Time Complexity: O(n)** — each pointer moves at most `n` times.
- **Space Complexity: O(1)** — no extra data structure is needed (unlike the HashMap version, which uses O(n) space but works on unsorted arrays).

## 4. Problem 3 — Check Palindrome Using Two Pointers

A **palindrome** is a word that reads the same forward and backward:

- `MADAM`
- `LEVEL`
- `RADAR`

### Problem

Check whether a string is a palindrome:

```java
String text = "MADAM";
```

### Logic

Compare the first and last characters, then move inward. If every pair matches, the string is a palindrome. The first mismatch means it is not.

### Java code

```java
public class Main {

    public static void main(String[] args) {

        String text = "MADAM";

        int left = 0;
        int right = text.length() - 1;

        boolean isPalindrome = true;

        while (left < right) {
            if (text.charAt(left) != text.charAt(right)) {
                isPalindrome = false;
                break;
            }
            left++;
            right--;
        }

        if (isPalindrome) {
            System.out.println("Palindrome");
        } else {
            System.out.println("Not Palindrome");
        }
    }
}
```

Output:

```text
Palindrome
```

- **Time Complexity: O(n)** — in the worst case we compare about half the characters, which is still linear.

## 5. Problem 4 — Remove Duplicates from a Sorted Array

This problem uses a different pointer arrangement: both pointers move in the **same direction**. One pointer scans the array, and the other marks where the next unique value should go.

### Problem

```java
int[] numbers = {10, 10, 20, 20, 30, 40, 40};
```

Keep the unique values at the beginning of the array.

Expected result:

```text
10 20 30 40
```

### Logic

Because the array is sorted, duplicates sit next to each other. Keep a `uniqueIndex` pointing at the last unique value found. Scan with `i` from index `1`; whenever `numbers[i]` is different from `numbers[uniqueIndex]`, it is a new unique value — move `uniqueIndex` forward and copy the value there.

### Java code

```java
public class Main {

    public static void main(String[] args) {

        int[] numbers = {10, 10, 20, 20, 30, 40, 40};

        int uniqueIndex = 0;

        for (int i = 1; i < numbers.length; i++) {
            if (numbers[i] != numbers[uniqueIndex]) {
                uniqueIndex++;
                numbers[uniqueIndex] = numbers[i];
            }
        }

        // Print only the unique values at the beginning
        for (int i = 0; i <= uniqueIndex; i++) {
            System.out.print(numbers[i] + " ");
        }
    }
}
```

Output:

```text
10 20 30 40
```

- **Time Complexity: O(n)** — one pass through the array.
- **Space Complexity: O(1)** — the work is done in place.

## 6. Two Pointers vs Nested Loops

| Technique | Time Complexity | Example |
| --- | --- | --- |
| Nested loops | O(n²) | Compare every pair |
| Two Pointers | O(n) | Reverse an array |
| HashMap Two Sum | O(n) average | Unsorted Two Sum |
| Two Pointers Two Sum | O(n) | Sorted Two Sum |

> **Important:** Two Pointers is not always suitable. It is especially useful when the data is **sorted**, or when you can process positions from opposite ends (reversing, palindrome checks). For unsorted Two Sum, the HashMap approach from Day 16 is still the right tool.

## Homework

Try to solve these without copying the lesson code.

### Problem 1 — Reverse Array

```java
int[] numbers = {5, 10, 15, 20, 25, 30};
```

Reverse it using Two Pointers.

Expected:

```text
30 25 20 15 10 5
```

### Problem 2 — Palindrome

Check whether the following is a palindrome:

```java
String text = "LEVEL";
```

Expected:

```text
Palindrome
```

### Problem 3 — Two Sum

```java
int[] numbers = {1, 3, 4, 6, 8, 9};
int target = 12;
```

Find all pairs that sum to `12`.

Expected:

```text
3 + 9 = 12
4 + 8 = 12
```

### Problem 4 — Remove Duplicates

```java
int[] numbers = {1, 1, 2, 2, 3, 3, 4, 5, 5};
```

Use Two Pointers to print the unique values.

Expected:

```text
1 2 3 4 5
```

### Problem 5 — Interview Question

Why is Two Pointers generally more efficient than nested loops for reversing an array? Explain in simple English.

## Mini Quiz

1. Where does the left pointer usually start when reversing an array?
   - A. Last index
   - B. Index 0
   - C. Middle index

2. What is the time complexity of reversing an array using Two Pointers?
   - A. O(n²)
   - B. O(log n)
   - C. O(n)

3. In Two Sum on a sorted array, if the sum is smaller than the target, what should we do?
   - A. Move the left pointer forward
   - B. Move the right pointer backward
   - C. Stop

4. Which data condition is important for the Two Pointers Two Sum technique in this lesson?
   - A. The array must contain duplicates
   - B. The array must be sorted
   - C. The array must have an even length

5. Which technique can check whether `MADAM` is a palindrome efficiently?
   - A. Two Pointers
   - B. Nested loops only
   - C. HashMap only

<details>
<summary>Answer Key</summary>

1. **B** — The left pointer starts at index 0.
2. **C** — Each pair is swapped once, so the number of operations grows linearly.
3. **A** — Moving left forward increases the sum in a sorted array.
4. **B** — The sorted order allows us to decide which pointer to move.
5. **A** — Compare characters from opposite ends using two pointers.

</details>

## Summary / Key Takeaways

- Two Pointers uses two position variables to process data in a single pass.
- **Reverse Array** uses `left` and `right` pointers swapping toward the middle.
- **Sorted Two Sum** moves pointers based on whether the sum is too small or too large.
- **Palindrome** checks characters from both ends.
- **Remove Duplicates** uses two same-direction pointers on a sorted array.
- Two Pointers often improves O(n²) nested-loop solutions to O(n), with O(1) extra space.

**Next:** [Day 18 → Sliding Window Technique](day-18-sliding-window-technique.md)
