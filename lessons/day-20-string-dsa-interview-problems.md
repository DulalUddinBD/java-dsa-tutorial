# Day 20 — String DSA Interview Problems in Java

Three patterns come up again and again in Java interviews: building strings efficiently with `StringBuilder`, finding a pair with a `HashMap` (**Two Sum**), and scanning with a **sliding window**. Today you will learn all three, step by step — logic first, then code. These are reusable patterns: once you understand them here, you will recognise them inside many other DSA problems.

## Learning Objectives

By the end of this lesson, you will be able to:

- Explain why repeated `String` concatenation in a loop is inefficient, and use `StringBuilder` instead
- Use the main `StringBuilder` methods: `append()`, `reverse()`, `insert()`, `delete()`, and `toString()`
- Solve Two Sum in O(n) average time using a `HashMap` and the "required number" idea
- Solve Longest Substring Without Repeating Characters with a sliding window and a `HashSet`
- State the time complexity of each of the three solutions

## 1. StringBuilder in Java

### Why do we need StringBuilder?

A Java `String` is **immutable** — it cannot be changed after creation. Every time you concatenate with `+`, a new `String` object may be created:

```java
String result = "";

result = result + "J";
result = result + "A";
result = result + "V";
result = result + "A";

System.out.println(result); // JAVA
```

This works, but repeated concatenation in a loop creates many throwaway objects and can be inefficient — for example, building a long laboratory report text line by line.

### The better approach: StringBuilder

`StringBuilder` is a mutable sequence of characters. You modify the same object instead of creating new strings:

```java
public class Main {
    public static void main(String[] args) {

        StringBuilder sb = new StringBuilder();

        sb.append("J");
        sb.append("A");
        sb.append("V");
        sb.append("A");

        System.out.println(sb.toString()); // JAVA
    }
}
```

### Important StringBuilder methods

| Method | Purpose |
| --- | --- |
| `append()` | Add text at the end |
| `reverse()` | Reverse the characters |
| `delete()` | Delete characters |
| `insert()` | Insert characters at a position |
| `toString()` | Convert to a `String` |

```java
StringBuilder sb = new StringBuilder("JAVA");

sb.append(" DSA");
System.out.println(sb); // JAVA DSA

sb.reverse();
System.out.println(sb); // ASD AVAJ
```

Reversing a string is a classic interview task, and `StringBuilder.reverse()` does it in O(n) time.

## 2. Two Sum

An interview favourite. Given an integer array and a target, find the **indices** of two numbers whose sum equals the target.

```java
int[] nums = {2, 7, 11, 15};
int target = 9;
```

Expected output:

```text
[0, 1]
```

Because `nums[0] = 2`, `nums[1] = 7`, and `2 + 7 = 9`.

### Step 1: Understand the logic

For each number, calculate the partner it needs:

```text
required number = target - current number
```

Then ask: *have I already seen the required number?* A `HashMap` remembers every value we have seen, together with its index, so each check is O(1) on average.

Trace for `nums = {2, 7, 11, 15}`, `target = 9`:

| Index | Current | Required (`9 - current`) | Seen before? | Action |
| ---: | ---: | ---: | --- | --- |
| 0 | 2 | 7 | No | Store `2 → 0` in the map |
| 1 | 7 | 2 | Yes, at index 0 | Answer: indices `[0, 1]` |

### Step 2: Java solution

```java
import java.util.Arrays;
import java.util.HashMap;
import java.util.Map;

public class Main {
    public static void main(String[] args) {

        int[] nums = {2, 7, 11, 15};
        int target = 9;

        Map<Integer, Integer> map = new HashMap<>(); // value -> index
        int[] result = new int[0];

        for (int i = 0; i < nums.length; i++) {
            int required = target - nums[i];

            if (map.containsKey(required)) {
                result = new int[]{map.get(required), i};
                break;
            }

            map.put(nums[i], i);
        }

        System.out.println(Arrays.toString(result)); // [0, 1]
    }
}
```

**Time complexity: O(n) average** — one pass through the array, with average O(1) `HashMap` lookups. Compare that with checking every pair in nested loops, which is O(n²).

## 3. Longest Substring Without Repeating Characters

Another very popular interview problem. Find the length of the longest substring that contains no repeated characters.

```text
Input:  abcabcbb
Output: 3
```

The longest substring without repeating characters is `"abc"`, with length 3.

| Input | Longest substring | Length |
| --- | --- | ---: |
| `abcabcbb` | `abc` | 3 |
| `bbbbb` | `b` | 1 |
| `pwwkew` | `wke` | 3 |
| `abcdef` | `abcdef` | 6 |

### Step-by-step logic: the sliding window

We keep a **window** — a range of the string with no repeated characters — and slide it across the string:

- `left` — starting position of the window
- `right` — ending position of the window (moves one step at a time)
- `HashSet<Character>` — the unique characters currently in the window
- `maxLength` — the largest window size found so far

For input `abcabcbb`:

1. Expand `right` over `a`, `b`, `c`. The window is `abc`, all unique. Maximum length = 3.
2. The next character is `a`, but `a` is already in the window. Shrink from the `left`, removing characters, until the duplicate `a` is removed.
3. Continue expanding and shrinking this way, updating `maxLength` after each step. The window never grows beyond 3 for this input, so the answer is 3.

The key insight: `left` and `right` only ever move forward, so each character enters and leaves the set at most once.

### Java solution

```java
import java.util.HashSet;
import java.util.Set;

public class Main {
    public static void main(String[] args) {

        String str = "abcabcbb";

        Set<Character> set = new HashSet<>();
        int left = 0;
        int maxLength = 0;

        for (int right = 0; right < str.length(); right++) {
            char ch = str.charAt(right);

            // Shrink the window until the duplicate is removed
            while (set.contains(ch)) {
                set.remove(str.charAt(left));
                left++;
            }

            set.add(ch);
            maxLength = Math.max(maxLength, right - left + 1);
        }

        System.out.println(maxLength); // 3
    }
}
```

**Time complexity: O(n) average** — each character is added to and removed from the `HashSet` at most once.

## 4. Quick Comparison

| Problem | Technique | Time Complexity |
| --- | --- | --- |
| Reverse String | `StringBuilder` | O(n) |
| Two Sum | `HashMap` | O(n) average |
| Longest substring without repeats | Sliding Window + `HashSet` | O(n) average |

These are common patterns that can be reused for many DSA problems: when you need to remember what you have seen, think `HashMap`/`HashSet`; when you scan a contiguous range, think sliding window.

## Homework

Write the code yourself. Start with the logic before writing Java syntax.

### Problem 1 — StringBuilder

Reverse this string using `StringBuilder`.

```text
Input:           HOSPITAL
Expected output: LATIPSOH
```

### Problem 2 — Two Sum

Find two indices whose values add up to the target.

```java
int[] nums = {3, 2, 4};
int target = 6;
```

Expected output: `[1, 2]`

### Problem 3 — Two Sum

```java
int[] nums = {1, 5, 8, 10};
int target = 9;
```

Expected output: `[0, 2]`

### Problem 4 — Longest Substring

Find the length of the longest substring without repeating characters.

```text
Input:           pwwkew
Expected output: 3
```

### Problem 5 — Longest Substring

```text
Input:           abcdef
Expected output: 6
```

## Mini Quiz

1. Which class is better for repeated String modification?
   - A. `StringBuilder`
   - B. `String`
   - C. `Integer`

2. For Two Sum, what is the required number?
   - A. `current + target`
   - B. `target - current`
   - C. `target * current`

3. Which data structure helps optimize Two Sum?
   - A. `HashMap`
   - B. `Stack`
   - C. `Queue`

4. What is the longest non-repeating substring length of `abcabcbb`?
   - A. 2
   - B. 3
   - C. 8

5. What is the average time complexity of the sliding window solution?
   - A. O(n²)
   - B. O(n)
   - C. O(log n)

<details>
<summary>Answer Key</summary>

1. **A** — `StringBuilder` is mutable, so repeated modification does not create a new object each time.
2. **B** — The partner you need is `target - current`.
3. **A** — A `HashMap` remembers seen values and their indices with average O(1) lookup.
4. **B** — The longest substring without repeats is `"abc"`, length 3.
5. **B** — Each character enters and leaves the window at most once.

</details>

## Summary / Key Takeaways

- `String` is immutable; use **`StringBuilder`** for repeated string modification and reversing.
- **Two Sum:** for each number, look up `target - current` in a `HashMap` of seen values — O(n) average instead of O(n²).
- **Longest substring without repeats:** slide a window with `left`/`right` pointers and a `HashSet`; shrink from the left whenever a duplicate appears — O(n) average.
- Pattern recognition is the real skill: *remember what you have seen* → hashing; *contiguous range* → sliding window.

**Next:** [Day 21 → DSA Revision & Problem-Solving Practice](day-21-dsa-revision-and-problem-solving-practice.md)
