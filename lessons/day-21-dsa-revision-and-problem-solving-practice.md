# Day 21 — DSA Revision & Problem-Solving Practice

Today is a revision day. You will practise the important DSA techniques from Days 1–20 through interview-style problems. The goal is not to memorise code — it is to learn how to **identify a problem pattern**, build the solution logic, choose the correct data structure, and improve the time complexity.

## Learning Objectives

By the end of this lesson, you will be able to:

- Match common problem types to the right technique and data structure
- Find the second largest number in a single O(n) pass
- Detect duplicates efficiently with a `HashSet`
- Solve pair-sum on a sorted array with two pointers
- Find the maximum sum of K consecutive elements with a sliding window
- Check whether a string is a palindrome using two pointers
- Ask the right questions to identify a problem's pattern before coding

## 1. DSA Pattern Revision

| Problem type | Technique | Common data structure |
| --- | --- | --- |
| Find an element | Linear Search | Array |
| Search in a sorted array | Binary Search | Array |
| Find duplicates | Hashing | `HashSet` |
| Count frequencies | Hashing | `HashMap` |
| Pair sum in a sorted array | Two Pointers | Array |
| Maximum sum of K elements | Sliding Window | Array |
| Reverse String | `StringBuilder` | String |
| Check palindrome | Two Pointers | String |
| Two Sum | `HashMap` | Array |
| Longest substring without repeating characters | Sliding Window | `HashSet` |

Keep this table in mind while solving the five problems below — each one is an example of a row in it.

## 2. Problem 1 — Find the Second Largest Number

```java
int[] nums = {10, 5, 20, 8, 15};
```

Expected output:

```text
15
```

### Logic

Maintain two variables, `largest` and `secondLargest`. When a new largest number is found, the old largest becomes the second largest. Otherwise, if the number beats `secondLargest` (and is not equal to `largest`), it becomes the new second largest.

### Java solution

```java
public class Main {
    public static void main(String[] args) {

        int[] nums = {10, 5, 20, 8, 15};

        int largest = Integer.MIN_VALUE;
        int secondLargest = Integer.MIN_VALUE;

        for (int num : nums) {
            if (num > largest) {
                secondLargest = largest;
                largest = num;
            } else if (num > secondLargest && num < largest) {
                secondLargest = num;
            }
        }

        System.out.println(secondLargest); // 15
    }
}
```

**Time complexity: O(n)** — a single pass, no sorting needed.

> **Note:** This code treats "second largest" as the second *distinct* value. For robust handling of arrays that may contain `Integer.MIN_VALUE` itself, use a separate boolean or nullable state instead of relying on that sentinel value.

## 3. Problem 2 — Find Duplicate Numbers

```java
int[] nums = {1, 2, 3, 2, 4, 1, 5};
```

Expected duplicates:

```text
1 2
```

Think of a laboratory receiving sample IDs: if the same ID arrives twice, you want to spot it immediately. A `HashSet` of "seen" values does exactly that.

### Java solution

```java
import java.util.HashSet;
import java.util.Set;

public class Main {
    public static void main(String[] args) {

        int[] nums = {1, 2, 3, 2, 4, 1, 5};

        Set<Integer> seen = new HashSet<>();
        Set<Integer> duplicates = new HashSet<>();

        for (int num : nums) {
            if (!seen.add(num)) {
                duplicates.add(num);
            }
        }

        System.out.println(duplicates); // [1, 2] — order can vary
    }
}
```

### Understand this statement

```java
seen.add(num)
```

- Returns `true` if the number is new (it was added).
- Returns `false` if the number already exists (nothing was added).

That single return value is what makes duplicate detection so clean. **Time complexity: O(n) average.**

## 4. Problem 3 — Two Sum Using Two Pointers

Important condition: **the array must be sorted.**

```java
int[] nums = {1, 2, 4, 6, 8, 9};
int target = 10;
```

Expected output:

```text
2, 8
```

### Logic

- Start `left` at the beginning and `right` at the end.
- Calculate the sum `nums[left] + nums[right]`.
- If the sum is too small, move `left` forward (you need a bigger number).
- If the sum is too large, move `right` backward (you need a smaller number).
- If the sum equals the target, you found the pair.

### Java solution

```java
public class Main {
    public static void main(String[] args) {

        int[] nums = {1, 2, 4, 6, 8, 9};
        int target = 10;

        int left = 0;
        int right = nums.length - 1;

        while (left < right) {
            int sum = nums[left] + nums[right];

            if (sum == target) {
                System.out.println(nums[left] + ", " + nums[right]); // 2, 8
                break;
            } else if (sum < target) {
                left++;
            } else {
                right--;
            }
        }
    }
}
```

**Time complexity: O(n)** — each pointer moves at most `n` steps, and no extra memory is used. Compare with Day 20: there the array was unsorted, so a `HashMap` was the right tool; here the sorted order lets two pointers do it in O(1) extra space.

## 5. Problem 4 — Maximum Sum of a Subarray of Size K

A classic sliding window problem. Given:

```java
int[] nums = {2, 1, 5, 1, 3, 2};
int k = 3;
```

Find the maximum sum of any 3 consecutive elements.

### Step by step

| Window | Elements | Sum |
| --- | --- | ---: |
| 1 | `2, 1, 5` | 8 |
| 2 | `1, 5, 1` | 7 |
| 3 | `5, 1, 3` | 9 |
| 4 | `1, 3, 2` | 6 |

**Maximum sum = 9.**

Notice how consecutive windows overlap: instead of re-adding all K elements each time, subtract the element that leaves the window and add the element that enters it. That is the sliding window idea.

### Java solution

```java
public class Main {
    public static void main(String[] args) {

        int[] nums = {2, 1, 5, 1, 3, 2};
        int k = 3;

        int windowSum = 0;

        // Calculate the first window
        for (int i = 0; i < k; i++) {
            windowSum += nums[i];
        }

        int maxSum = windowSum;

        // Slide the window: remove the leaving element, add the entering one
        for (int i = k; i < nums.length; i++) {
            windowSum += nums[i] - nums[i - k];
            maxSum = Math.max(maxSum, windowSum);
        }

        System.out.println(maxSum); // 9
    }
}
```

**Time complexity: O(n)** — each element is added and removed once, instead of the O(n × k) of re-summing every window.

## 6. Problem 5 — Check Palindrome Using Two Pointers

A palindrome reads the same forwards and backwards.

```java
String str = "MADAM";
```

Expected output:

```text
Palindrome
```

### Logic

Compare the first and last characters, then move both pointers inward. If any pair differs, it is not a palindrome. You only need to check half the string.

### Java solution

```java
public class Main {
    public static void main(String[] args) {

        String str = "MADAM";

        int left = 0;
        int right = str.length() - 1;
        boolean isPalindrome = true;

        while (left < right) {
            if (str.charAt(left) != str.charAt(right)) {
                isPalindrome = false;
                break;
            }
            left++;
            right--;
        }

        System.out.println(isPalindrome ? "Palindrome" : "Not Palindrome");
    }
}
```

**Time complexity: O(n)** — at most half the characters are compared, which is still linear.

## 7. How to Identify the Pattern

Before writing code, ask yourself these questions:

- **Is the array sorted?** If yes, consider **Binary Search** or **Two Pointers**.
- **Do I need to count occurrences or find duplicates?** Consider **`HashMap`** or **`HashSet`**.
- **Am I working with consecutive elements?** Consider **Sliding Window**.
- **Do I need a pair that meets a target?** Consider **`HashMap`** — or **Two Pointers** if the array is sorted.

Answering these four questions first will point you to the right technique for most beginner and intermediate interview problems.

## Homework

Try these five exercises without looking at the solutions above.

### Problem 1 — Second Largest

```java
int[] nums = {12, 5, 18, 7, 15};
```

Expected output: `15`

### Problem 2 — Find Duplicates

```java
int[] nums = {4, 5, 6, 4, 7, 5, 8};
```

Expected output: `4, 5`

### Problem 3 — Two Pointers

```java
int[] nums = {1, 3, 5, 7, 9};
int target = 12;
```

Find the pair. Expected output: `3, 9`

### Problem 4 — Sliding Window

```java
int[] nums = {1, 4, 2, 10, 3, 5};
int k = 3;
```

Find the maximum sum of 3 consecutive elements. Expected output: `18`

### Problem 5 — Palindrome

```java
String str = "LEVEL";
```

Expected output: `Palindrome`

## Mini Quiz

1. Which technique is suitable for a sorted array pair-sum problem?
   - A. Two Pointers
   - B. Recursion
   - C. Stack

2. Which data structure is useful for detecting duplicates?
   - A. `HashSet`
   - B. `Queue`
   - C. `StringBuilder`

3. Sliding Window is commonly used for:
   - A. Consecutive subarray problems
   - B. Tree traversal only
   - C. Sorting objects

4. What is the time complexity of the optimized maximum fixed-window sum solution?
   - A. O(n²)
   - B. O(n)
   - C. O(log n)

5. In a palindrome check, which characters are compared?
   - A. First and last, moving inward
   - B. Only the middle characters
   - C. All characters, with sorting

<details>
<summary>Answer Key</summary>

1. **A** — On a sorted array, two pointers adjust the sum up or down in one pass.
2. **A** — `HashSet.add()` returns `false` when a value is already present.
3. **A** — The window slides over consecutive elements, reusing the previous sum.
4. **B** — Each element enters and leaves the window once.
5. **A** — Compare the two ends and move both pointers towards the centre.

</details>

## Summary / Key Takeaways

- **Second largest:** track `largest` and `secondLargest` in one O(n) pass — no sorting.
- **Duplicates:** `HashSet.add()` returning `false` means "already seen".
- **Two Pointers:** on sorted data, move `left`/`right` based on whether the sum is too small or too large; also the natural tool for palindrome checks.
- **Sliding Window:** for consecutive elements, subtract what leaves and add what enters instead of re-summing.
- **Pattern first, code second:** sorted? counting/duplicates? consecutive? pair target? — those questions choose the technique for you.

**Next:** [Day 22 → Binary Search in Java](day-22-binary-search.md)
