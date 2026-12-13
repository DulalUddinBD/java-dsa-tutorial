# Day 16 — DSA Problem Solving

Today we combine what you learned in Days 6–15 and solve practical Java interview problems:

- **Frequency Counting** using HashMap
- **Duplicate Detection** using HashSet
- **Two Sum** — an important interview question
- Choosing the right data structure
- Time complexity analysis

All examples use Java 8 compatible code.

## Learning Objectives

By the end of this lesson, you will be able to:

- Count occurrences of values using a `HashMap`
- Detect duplicates using a `HashSet`
- Solve the Two Sum problem in O(n) average time
- Explain why choosing the right data structure matters more than micro-optimising loops

## 1. Frequency Counting Using HashMap

Imagine your LIS receives these test codes:

```text
CBC, LFT, CBC, RBS, CBC, LFT
```

You want to know how many times each test code appears. This is called **frequency counting**.

**Expected result:**

| Test Code | Frequency |
| --- | --- |
| CBC | 3 |
| LFT | 2 |
| RBS | 1 |

### Step 1 — Understand the logic

We need a HashMap where the key is the test code and the value is the number of occurrences. For each element:

- If the key already exists, increase its count by 1.
- Otherwise, insert it with count 1.

### Step 2 — Java code

```java
import java.util.HashMap;
import java.util.Map;

public class Main {

    public static void main(String[] args) {

        String[] tests = {
            "CBC", "LFT", "CBC",
            "RBS", "CBC", "LFT"
        };

        HashMap<String, Integer> frequency = new HashMap<>();

        for (String test : tests) {
            if (frequency.containsKey(test)) {
                frequency.put(test, frequency.get(test) + 1);
            } else {
                frequency.put(test, 1);
            }
        }

        for (Map.Entry<String, Integer> entry : frequency.entrySet()) {
            System.out.println(
                entry.getKey() + " = " + entry.getValue()
            );
        }
    }
}
```

Possible output (order may vary):

```text
CBC = 3
LFT = 2
RBS = 1
```

### Step 3 — Understand one important line

```java
frequency.put(test, frequency.get(test) + 1);
```

Suppose `CBC` already has a count of 2. Then `frequency.get("CBC") + 1` becomes `2 + 1 = 3`, and the updated value becomes 3.

**Simpler Java approach using `getOrDefault()`:**

```java
for (String test : tests) {
    frequency.put(
        test,
        frequency.getOrDefault(test, 0) + 1
    );
}
```

`getOrDefault(test, 0)` means: if the test code exists, return its current count; otherwise, return 0. Either way, add 1 and store it back. This one line replaces the whole `if/else` above.

**Time complexity: O(n) average** — one pass through the data, with O(1) average HashMap operations.

## 2. Duplicate Detection Using HashSet

Suppose you receive patient IDs:

```text
101, 102, 103, 101, 104, 102
```

You want to find the duplicate patient IDs.

### Step 1 — Understand the logic

Use a HashSet because it stores unique values. For every patient ID:

- Check whether the ID already exists.
- If it exists, it is a duplicate.
- Otherwise, add it to the HashSet.

### Step 2 — Java code

```java
import java.util.HashSet;

public class Main {

    public static void main(String[] args) {

        int[] patientIds = {
            101, 102, 103, 101, 104, 102
        };

        HashSet<Integer> uniqueIds = new HashSet<>();

        for (int id : patientIds) {
            if (uniqueIds.contains(id)) {
                System.out.println("Duplicate patient ID: " + id);
            } else {
                uniqueIds.add(id);
            }
        }
    }
}
```

Output:

```text
Duplicate patient ID: 101
Duplicate patient ID: 102
```

**Time complexity: O(n) average** — compare that with nested loops comparing every pair, which would be O(n²).

## 3. Two Sum Problem — Important Interview Question

This popular DSA interview problem is very important because it teaches you how to use a HashMap to improve performance.

### Problem

You have an array and a target:

```java
int[] numbers = {2, 7, 11, 15};
int target = 9;
```

Find two numbers whose sum equals the target. Expected answer:

```text
2 + 7 = 9
Index: 0, 1
```

### Step 1 — Understand the logic manually

We need two numbers that add up to 9. For each current number, work out the **required** partner number:

| Current number | Required number |
| ---: | ---: |
| 2 | 7 |
| 7 | 2 |
| 11 | -2 |
| 15 | -6 |

The formula is:

```text
Required = Target - Current
```

For current number 2: `9 - 2 = 7`. So the question becomes: *have we already seen 7?* A HashMap lets us answer that in O(1) average time — we store each number we pass, together with its index.

### Step 2 — Java solution using HashMap

```java
import java.util.HashMap;

public class Main {

    public static void main(String[] args) {

        int[] numbers = {2, 7, 11, 15};
        int target = 9;

        // Key = number, Value = index where we saw it
        HashMap<Integer, Integer> map = new HashMap<>();

        for (int i = 0; i < numbers.length; i++) {
            int required = target - numbers[i];

            if (map.containsKey(required)) {
                System.out.println(
                    required + " + " + numbers[i] + " = " + target
                );
                System.out.println(
                    "Index: " + map.get(required) + ", " + i
                );
                return;
            }

            map.put(numbers[i], i);
        }

        System.out.println("No pair found");
    }
}
```

Output:

```text
2 + 7 = 9
Index: 0, 1
```

### Trace the algorithm

**First iteration — i = 0:** current number = 2, required = 9 − 2 = 7. The HashMap is empty, so 7 is not found. Store `2 → 0`. Map: `{2=0}`.

**Second iteration — i = 1:** current number = 7, required = 9 − 7 = 2. The HashMap already contains 2, at index 0. Answer: index 0 and 1.

Notice the order inside the loop: we **check first, then store**. If we stored first, a number could incorrectly pair with itself (for example, target 4 with a single 2 in the array).

### Why is HashMap useful here?

Without a HashMap, we could use two nested loops to compare every pair — that takes O(n²) time. With a HashMap, we check each number once — O(n) average time.

| Approach | Time complexity |
| --- | --- |
| Two nested loops | O(n²) |
| HashMap | O(n) average |

This is an important DSA lesson: **choosing the right data structure can make an algorithm much faster** — often far more than optimising the loops themselves.

## 4. Compare the Three Problems

| Problem | Data structure | Average time |
| --- | --- | --- |
| Frequency counting | HashMap | O(n) |
| Duplicate detection | HashSet | O(n) |
| Two Sum | HashMap | O(n) |

Remember:

- Need to count occurrences? Use **HashMap**.
- Need to find duplicates? Use **HashSet**.
- Need to find pairs quickly? Consider **HashMap**.

## Homework

Try solving these problems yourself before looking for a solution.

### Problem 1 — Frequency counting

Given:

```java
int[] numbers = {10, 20, 10, 30, 20, 10, 40};
```

Use a HashMap to count the frequency of each number. Expected result:

```text
10 = 3
20 = 2
30 = 1
40 = 1
```

### Problem 2 — Duplicate detection

Given:

```java
int[] numbers = {5, 10, 15, 5, 20, 10, 25};
```

Use a HashSet to print the duplicate numbers. Expected output:

```text
5
10
```

### Problem 3 — Two Sum

Given:

```java
int[] numbers = {3, 2, 4, 7, 8};
int target = 6;
```

Find two numbers whose sum equals 6. Expected result:

```text
2 + 4 = 6
Index: 1, 2
```

### Problem 4 — Count duplicate patient IDs

Given:

```java
int[] patientIds = {101, 102, 101, 103, 102, 101};
```

Count how many times each patient ID appears. Expected result:

```text
101 = 3
102 = 2
103 = 1
```

### Problem 5 — Interview logic

What is the difference between these two approaches for finding duplicates?

```java
// Approach A — nested loops
for (int i = 0; i < numbers.length; i++) {
    for (int j = i + 1; j < numbers.length; j++) {
        if (numbers[i] == numbers[j]) {
            System.out.println(numbers[i]);
        }
    }
}
```

```java
// Approach B — HashSet
HashSet<Integer> set = new HashSet<>();

for (int number : numbers) {
    if (set.contains(number)) {
        System.out.println(number);
    }
    set.add(number);
}
```

Explain which is faster on average, and why.

## Mini Quiz

1. Which data structure is best for counting occurrences of numbers?
   - A. ArrayList
   - B. HashMap
   - C. Stack

2. Which data structure is useful for detecting duplicates?
   - A. HashSet
   - B. Queue
   - C. LinkedList

3. In Two Sum, if target = 10 and current = 4, what is required?
   - A. 14
   - B. 6
   - C. 4

4. What is the average time complexity of HashMap lookup?
   - A. O(n²)
   - B. O(n)
   - C. O(1)

5. What is the time complexity of Two Sum using HashMap?
   - A. O(n²)
   - B. O(n) average
   - C. O(log n)

<details>
<summary>Answer Key</summary>

1. **B** — HashMap stores a number as the key and its frequency as the value.
2. **A** — HashSet stores unique values and supports efficient average-case lookup.
3. **B** — Required = target − current = 10 − 4 = 6.
4. **C** — HashMap `get()` and `containsKey()` are O(1) on average.
5. **B** — We process each element once and perform average O(1) HashMap operations.

</details>

## Summary / Key Takeaways

- **Frequency counting** → HashMap of value → count; `getOrDefault(key, 0) + 1` is the clean idiom.
- **Duplicate detection** → HashSet; if `contains()` is true before you add, it is a duplicate.
- **Two Sum** → for each number, look up `target - current` in a HashMap of numbers already seen; check first, then store.
- All three patterns run in **O(n) average** time, versus O(n²) for nested-loop versions.
- The right data structure is often the whole optimisation.

**Today's target:** understand how HashMap counts occurrences, how HashSet detects duplicates, how the Two Sum problem works, and why O(n) is generally better than O(n²) for large inputs. Spend extra practice time on Two Sum — understanding the `target - current` logic is more important than memorising the code.

**Next:** [Day 17 → Two Pointers Technique](day-17-two-pointers-technique.md) — another important DSA interview topic.
