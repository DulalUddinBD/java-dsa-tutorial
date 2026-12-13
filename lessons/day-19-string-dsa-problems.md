# Day 19 — String DSA Problems

Strings are very common in Java interviews — and in real applications too. In hospital and laboratory (HIS/LIS) systems you work with strings constantly: patient IDs, sample IDs, test codes, and names. This lesson covers five classic string problems: reversing, palindrome checking, character counting, anagrams, and finding the first non-repeated character.

## Learning Objectives

By the end of this lesson, you will be able to:

- Explain why Java strings are immutable, and why that matters for performance
- Reverse a string, both manually and with `StringBuilder`
- Check whether a string is a palindrome, comparing values with `.equals()`
- Count character frequencies using a `HashMap`
- Check whether two strings are anagrams by sorting their characters
- Find the first non-repeated character using a `LinkedHashMap`

## 1. What Is a String?

A string is a sequence of characters:

```java
String name = "Dulal";
String sampleId = "LAB-1025";
String testCode = "CBC";
```

> **Remember:** Java strings are **immutable** — once created, the original string cannot be changed. Operations that look like they modify a string actually create a new one. This is why repeated concatenation in a loop can be slow, and why `StringBuilder` exists.

## 2. Reverse a String

**Problem:** Reverse `"JAVA"` to `"AVAJ"`.

### Logic

- Start from the last character.
- Move backward.
- Add each character to the result.

```java
public class Main {

    public static void main(String[] args) {

        String str = "JAVA";
        String reversed = "";

        for (int i = str.length() - 1; i >= 0; i--) {
            reversed = reversed + str.charAt(i);
        }

        System.out.println(reversed);
    }
}
```

Output:

```text
AVAJ
```

- **Time Complexity: O(n²)** in this simple concatenation approach, because each `reversed + ...` creates a brand-new string and copies everything built so far. For a better approach, use `StringBuilder`.

### Optimized approach

```java
String str = "JAVA";

String reversed = new StringBuilder(str)
        .reverse()
        .toString();

System.out.println(reversed); // AVAJ
```

- **Time Complexity: O(n)** — `StringBuilder` is mutable, so reversing happens in a single pass without repeated copying.

## 3. Check Palindrome

A palindrome reads the same forward and backward:

- `MADAM` → Palindrome
- `LEVEL` → Palindrome
- `JAVA` → Not a palindrome

### Java code

```java
public class Main {

    public static void main(String[] args) {

        String str = "MADAM";

        String reversed = new StringBuilder(str)
                .reverse()
                .toString();

        if (str.equals(reversed)) {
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

> **Important:** Use `.equals()` to compare string **values**, not `==`. The `==` operator compares object references — whether two variables point to the same object — which is not what you want here.

*(On Day 17 you also checked palindromes with Two Pointers, which avoids building the reversed string altogether.)*

## 4. Count Characters in a String

**Problem:** Count how many times each character appears.

Input:

```text
BANANA
```

Output:

```text
B = 1
A = 3
N = 2
```

### Logic

Use a `HashMap` from character to count. For each character, either start its count at 1 or increase the existing count by 1. `getOrDefault` makes this a one-liner.

### Java code using HashMap

```java
import java.util.HashMap;
import java.util.Map;

public class Main {

    public static void main(String[] args) {

        String str = "BANANA";

        Map<Character, Integer> frequency = new HashMap<>();

        for (int i = 0; i < str.length(); i++) {
            char ch = str.charAt(i);
            frequency.put(ch, frequency.getOrDefault(ch, 0) + 1);
        }

        for (Map.Entry<Character, Integer> entry : frequency.entrySet()) {
            System.out.println(entry.getKey() + " = " + entry.getValue());
        }
    }
}
```

Output (the order of lines may vary, because `HashMap` does not guarantee order):

```text
B = 1
A = 3
N = 2
```

- **Time Complexity: O(n)** — one pass through the string, with O(1) average map operations.

## 5. Check Anagram

Two strings are **anagrams** if they contain exactly the same characters with the same frequencies, just in a different order:

```text
LISTEN  →  SILENT   Anagram
JAVA    →  PYTHON   Not Anagram
```

### Logic

Convert both strings to character arrays, sort each array, and compare. If the sorted arrays are equal, the strings contain the same characters — they are anagrams. (A quick first check: if the lengths differ, they cannot be anagrams.)

### Java code — simple approach

```java
import java.util.Arrays;

public class Main {

    public static void main(String[] args) {

        String str1 = "LISTEN";
        String str2 = "SILENT";

        char[] arr1 = str1.toCharArray();
        char[] arr2 = str2.toCharArray();

        Arrays.sort(arr1);
        Arrays.sort(arr2);

        if (Arrays.equals(arr1, arr2)) {
            System.out.println("Anagram");
        } else {
            System.out.println("Not Anagram");
        }
    }
}
```

Output:

```text
Anagram
```

- **Time Complexity: O(n log n)** — dominated by sorting the characters. A character-frequency map (as in Problem 4) can do it in O(n); try that as an exercise.

## 6. Find the First Non-Repeated Character

**Problem:** Find the first character that appears exactly once.

Input:

```text
AABBCCD
```

Output:

```text
D
```

### Logic

Count frequencies as before — but this time the **order** matters, because we need the *first* character (left to right) whose count is 1. A plain `HashMap` does not preserve order, so use a `LinkedHashMap`, which remembers insertion order.

### Java code

```java
import java.util.LinkedHashMap;
import java.util.Map;

public class Main {

    public static void main(String[] args) {

        String str = "AABBCCD";

        Map<Character, Integer> map = new LinkedHashMap<>();

        for (int i = 0; i < str.length(); i++) {
            char ch = str.charAt(i);
            map.put(ch, map.getOrDefault(ch, 0) + 1);
        }

        for (Map.Entry<Character, Integer> entry : map.entrySet()) {
            if (entry.getValue() == 1) {
                System.out.println(entry.getKey());
                break;
            }
        }
    }
}
```

Output:

```text
D
```

> **Why `LinkedHashMap`?** It maintains insertion order, so scanning its entries visits characters in the order they first appeared — the first entry with a count of 1 is exactly the first non-repeated character.

- **Time Complexity: O(n)** — one pass to count, one short pass over the distinct characters.

## Homework

Try solving these problems yourself. Do not worry if you need some time.

### Problem 1 — Reverse String

Input: `HOSPITAL`

Expected output: `LATIPSOH`

### Problem 2 — Palindrome Check

Input: `LEVEL`

Expected output: `Palindrome`

### Problem 3 — Count Characters

Input: `HELLO`

Expected output:

```text
H = 1
E = 1
L = 2
O = 1
```

### Problem 4 — Anagram Check

Input: `HEART` and `EARTH`

Expected output: `Anagram`

### Problem 5 — First Non-Repeated Character

Input: `SWISS`

Expected output: `W`

## Mini Quiz

1. Which method compares string values correctly?
   - A. `==`
   - B. `equals()`
   - C. `compareValue()`

2. What is the output of reversing `JAVA`?
   - A. `JAVA`
   - B. `AVAJ`
   - C. `JAAA`

3. Which collection is useful for character frequency counting?
   - A. `HashMap`
   - B. `Stack`
   - C. `Queue`

4. `LISTEN` and `SILENT` are:
   - A. Palindromes
   - B. Anagrams
   - C. The same string

5. What is the time complexity of sorting characters using `Arrays.sort()`?
   - A. O(n)
   - B. O(n log n)
   - C. O(n²) always

<details>
<summary>Answer Key</summary>

1. **B** — `equals()` compares string values; `==` compares object references.
2. **B** — Reversing `JAVA` gives `AVAJ`.
3. **A** — A `HashMap` maps each character to its count.
4. **B** — They contain the same characters with the same frequencies, in a different order.
5. **B** — Sorting `n` characters costs O(n log n).

</details>

## Summary / Key Takeaways

- Java strings are **immutable** — use `StringBuilder` when building or reversing strings efficiently.
- Compare string values with **`.equals()`**, never `==`.
- **Character frequency** problems are solved with a `HashMap` in O(n).
- **Anagrams** can be checked by sorting characters — O(n log n) — or by comparing frequency maps in O(n).
- Use **`LinkedHashMap`** when insertion order matters, such as finding the first non-repeated character.

**Next:** [Day 20 → String DSA Interview Problems](day-20-string-dsa-interview-problems.md)
