# Day 14 — HashMap and HashSet

Today we learn two very important Java collection classes:

- **HashMap** — store data using a key and a value.
- **HashSet** — store unique values and automatically prevent duplicates.

These are frequently used in real-world Java applications, especially when working with patient IDs, sample numbers, test codes, and duplicate records. They are also the tools that turn many slow O(n²) solutions (Day 13) into fast O(n) ones.

## Learning Objectives

By the end of this lesson, you will be able to:

- Store and look up data by key using `HashMap`
- Keep only unique values using `HashSet`
- Use `put()`, `get()`, `containsKey()`, `add()`, and `contains()` correctly
- Loop through a map with `keySet()` and `entrySet()`
- Find duplicate patient IDs efficiently
- Explain the average time complexity of hash-based lookup

## 1. What Is a HashMap?

Think about a hospital patient registration system. Each patient has a Patient ID and a Patient Name, and you want to find a patient's name using their ID.

A HashMap stores data in **key-value pairs**:

| Key (Patient ID) | Value (Patient Name) |
| --- | --- |
| 101 | Rahim |
| 102 | Karim |
| 103 | Salma |

The patient ID is the key; the patient name is the value. Keys must be unique — values may repeat.

### Create a HashMap

```java
import java.util.HashMap;

public class Main {
    public static void main(String[] args) {

        HashMap<Integer, String> patients = new HashMap<>();

        patients.put(101, "Rahim");
        patients.put(102, "Karim");
        patients.put(103, "Salma");

        System.out.println(patients);
    }
}
```

Possible output (order may vary):

```text
{101=Rahim, 102=Karim, 103=Salma}
```

Understand this declaration:

```java
HashMap<Integer, String> patients = new HashMap<>();
```

- `Integer` = key data type
- `String` = value data type
- `patients` = HashMap variable name

> HashMap does not guarantee any order. If you need insertion order, use `LinkedHashMap`; if you need sorted keys, use `TreeMap` (both covered briefly on Day 15).

## 2. Important HashMap Methods

| Method | Purpose |
| --- | --- |
| `put(key, value)` | Add or update data |
| `get(key)` | Get value using key |
| `remove(key)` | Remove an entry |
| `containsKey(key)` | Check whether key exists |
| `containsValue(value)` | Check whether value exists |
| `size()` | Count entries |
| `isEmpty()` | Check whether empty |
| `clear()` | Remove all entries |

### Example

```java
HashMap<Integer, String> patients = new HashMap<>();

patients.put(101, "Rahim");
patients.put(102, "Karim");

// Get patient name
System.out.println(patients.get(101));

// Check patient ID
System.out.println(patients.containsKey(102));

// Update patient name
patients.put(101, "Rahim Uddin");

// Remove patient
patients.remove(102);

System.out.println(patients);
```

Output:

```text
Rahim
true
{101=Rahim Uddin}
```

**Important:** If you insert an existing key again, HashMap updates its value instead of creating a duplicate key.

```java
patients.put(101, "Rahim");
patients.put(101, "Dulal");

System.out.println(patients.get(101)); // Dulal
```

Also note: `get()` returns `null` if the key does not exist, so check with `containsKey()` first when a missing key is possible.

## 3. Loop Through a HashMap

Sometimes you need to print all patient records. Use `keySet()` when you only need the keys:

```java
for (Integer id : patients.keySet()) {
    System.out.println(
        "Patient ID: " + id +
        ", Name: " + patients.get(id)
    );
}
```

You can also use `entrySet()` to get both key and value together:

```java
for (Map.Entry<Integer, String> entry : patients.entrySet()) {
    System.out.println(
        entry.getKey() + " - " + entry.getValue()
    );
}
```

This is generally preferable when you need both the key and the value, because it avoids a second lookup with `get()`.

## 4. What Is a HashSet?

Imagine your LIS receives these sample numbers:

```text
S001
S002
S003
S001
S004
S002
```

You want to store only unique sample numbers. A HashSet automatically removes duplicates:

```text
Before: S001, S002, S003, S001, S004, S002
After:  S001, S002, S003, S004
```

Duplicate values are stored only once, and the order is not guaranteed.

### Create a HashSet

```java
import java.util.HashSet;

public class Main {
    public static void main(String[] args) {

        HashSet<String> samples = new HashSet<>();

        samples.add("S001");
        samples.add("S002");
        samples.add("S003");
        samples.add("S001");
        samples.add("S004");
        samples.add("S002");

        System.out.println(samples);
    }
}
```

Possible output (order may vary):

```text
[S001, S002, S003, S004]
```

## 5. Important HashSet Methods

| Method | Purpose |
| --- | --- |
| `add(value)` | Add a value |
| `remove(value)` | Remove a value |
| `contains(value)` | Check whether value exists |
| `size()` | Count unique values |
| `isEmpty()` | Check whether empty |
| `clear()` | Remove all values |

Example:

```java
HashSet<Integer> numbers = new HashSet<>();

numbers.add(10);
numbers.add(20);
numbers.add(30);
numbers.add(10);

System.out.println(numbers.size());       // 3
System.out.println(numbers.contains(20)); // true

numbers.remove(30);

System.out.println(numbers.size());       // 2
```

## 6. HashMap vs HashSet

| Feature | HashMap | HashSet |
| --- | --- | --- |
| Stores | Key-value pairs | Unique values |
| Duplicate values | Allowed | Not allowed |
| Duplicate keys | Not allowed | Not applicable |
| Main method | `put()` | `add()` |
| Search | `containsKey()` | `contains()` |
| Example | Patient ID → Name | Unique Sample IDs |

**Easy way to remember:**

- HashMap = find a value using a key.
- HashSet = keep only unique values.

## 7. Practical HIS/LIS Example — Find Duplicate Patient IDs

Suppose your system receives patient IDs from a machine, and the same patient may be sent more than once. A HashSet lets you spot the repeats in a single pass:

```java
import java.util.HashSet;

public class Main {

    public static void main(String[] args) {

        String[] patientIds = {
            "P101", "P102", "P103",
            "P101", "P104", "P102"
        };

        HashSet<String> uniqueIds = new HashSet<>();

        for (String id : patientIds) {
            if (uniqueIds.contains(id)) {
                System.out.println("Duplicate patient ID: " + id);
            } else {
                uniqueIds.add(id);
            }
        }

        System.out.println("Unique patients: " + uniqueIds.size());
    }
}
```

Output:

```text
Duplicate patient ID: P101
Duplicate patient ID: P102
Unique patients: 4
```

The logic is simple: if the ID is already in the set, it is a duplicate; otherwise, add it. The same pattern detects duplicate sample numbers, duplicate test orders, or duplicate records from an analyser interface.

## 8. Time Complexity

HashMap and HashSet are fast because of **hashing**: instead of scanning every element, Java computes a hash code for the key/value and jumps almost directly to where it is stored.

| Operation | Average time |
| --- | --- |
| `HashMap.put()` / `get()` / `containsKey()` | O(1) |
| `HashSet.add()` / `contains()` / `remove()` | O(1) |

Compare that with searching an `ArrayList` using `contains()`, which is O(n) because it may scan every element. This is why the duplicate check above is O(n) overall (one pass, O(1) check per ID), while comparing every ID against every other ID with nested loops would be O(n²) — the difference you measured on Day 13.

## Homework

### Problem 1 — Patient lookup

Create a `HashMap<Integer, String>` with patients `101 → Rahim`, `102 → Karim`, `103 → Salma`. Then:

- Print the name for ID `102`.
- Check whether ID `104` exists and print the result.
- Print the total number of patients.

### Problem 2 — Update a value

```java
HashMap<Integer, String> patients = new HashMap<>();
patients.put(101, "Rahim");
patients.put(102, "Karim");
```

Update patient 101's name to `"Dulal"` and print it.

### Problem 3 — HashSet duplicates

Create a HashSet with `10, 20, 30, 10, 40, 20, 50`. Print the unique values and their count. Expected count: `5`.

### Problem 4 — Find duplicate values

Given:

```java
int[] numbers = {10, 20, 30, 10, 40, 20, 50};
```

Use a HashSet to print the duplicate values. Expected output:

```text
10
20
```

### Problem 5 — Count occurrences using HashMap

Given:

```java
int[] numbers = {10, 20, 10, 30, 20, 10};
```

Count how many times each number appears. Expected result (order may vary):

```text
10 = 3
20 = 2
30 = 1
```

Hint: use `get()` and `put()` — or `getOrDefault()`, which you will meet properly on Day 16.

### Problem 6 — Interview question

What is the difference between these two declarations?

```java
HashMap<Integer, String> map;
HashSet<String> set;
```

## Mini Quiz

1. Which collection stores key-value pairs?
   - A. ArrayList
   - B. HashMap
   - C. HashSet

2. Which method adds data to a HashMap?
   - A. `add()`
   - B. `put()`
   - C. `insert()`

3. Can a HashSet store duplicate values?
   - A. Yes
   - B. No

4. What happens when the same key is inserted into a HashMap again?
   - A. A duplicate key is created
   - B. The old value is updated
   - C. The program always crashes

5. What is the average time complexity of `HashSet.contains()`?
   - A. O(n)
   - B. O(n²)
   - C. O(1)

<details>
<summary>Answer Key</summary>

1. **B** — HashMap stores each value using a unique key.
2. **B** — `put(key, value)` adds or updates a mapping.
3. **B** — HashSet stores unique values only.
4. **B** — The new value replaces the existing value for that key.
5. **C** — HashSet lookup is O(1) on average.

</details>

## Summary / Key Takeaways

- **HashMap** stores key-value pairs; keys are unique, values may repeat. Use `put()` to add/update and `get()` to look up.
- Inserting an existing key **updates** its value — it never creates a duplicate key.
- **HashSet** stores unique values only; duplicates are silently ignored.
- Loop a map with `entrySet()` when you need both key and value.
- Both collections give **O(1) average** lookup, which makes duplicate detection and counting fast — O(n) overall instead of O(n²).
- Easy rule: need to find a value by key → HashMap; need only unique values → HashSet.

**Today's target:** understand how HashMap stores key-value pairs and how HashSet prevents duplicates. These two collections are especially useful for solving DSA problems efficiently.

**Next:** [Day 15 → Collections Framework and Iterator](day-15-collections-framework-and-iterator.md)
