# Java DSA Tutorial — Learn Data Structures & Algorithms in Java, Day by Day

A beginner-friendly, day-by-day tutorial that teaches **problem-solving first, code second** — built for Java developers who want a solid foundation in Data Structures and Algorithms (DSA) for real projects and technical interviews.

Every lesson follows the same pattern:

> **Problem → Logic → Algorithm → Code**

No memorising code. Understand the logic, then write the Java.

---

## Who Is This For?

- Java beginners who can write basic syntax but struggle to solve problems
- Developers preparing for DSA interviews
- Anyone who wants to understand *why* an algorithm works, not just copy it

Examples are drawn from everyday life — and from real software work such as hospital and laboratory systems (patient queues, lab samples, test results) — so abstract concepts stay concrete.

## Prerequisites

- A JDK (17 or newer recommended) installed
- Any Java editor or IDE (IntelliJ IDEA, Eclipse, VS Code)
- No prior DSA knowledge assumed — the course starts from how to think about a problem

## How to Use This Course

1. Read one lesson per day, in order — each day builds on the previous one.
2. Type the code examples yourself instead of copy-pasting.
3. Do the **Homework** at the end of each lesson before moving on.
4. Try the **Mini Quiz** to check your understanding — most lessons include an answer key.

---

## Course Contents

### Part 1 — Programming Foundations

| Day | Lesson | What You'll Learn |
|-----|--------|-------------------|
| 1 | [Think Like a Programmer](lessons/day-01-think-like-a-programmer.md) | Algorithms, step-by-step thinking, the IPO model |
| 2 | [Variables, Data Types & Input/Output](lessons/day-02-variables-data-types-io.md) | Variables, `int` / `double` / `String` / `boolean`, `Scanner` |
| 3 | [Operators & Decision Making](lessons/day-03-operators-and-decision-making.md) | Arithmetic & comparison operators, `if` / `else if` / `else`, even–odd logic |
| 4 | [Loops](lessons/day-04-loops.md) | `for`, `while`, `do-while`, sum & accumulator patterns |
| 5 | [Nested Loops, Patterns & Number Logic](lessons/day-05-nested-loops-patterns-and-number-logic.md) | Nested loops, star/number patterns, factors, prime numbers |

### Part 2 — Core Data Structures

| Day | Lesson | What You'll Learn |
|-----|--------|-------------------|
| 6 | [Arrays](lessons/day-06-arrays.md) | Declaration, indexing, traversal, sum, max/min |
| 7 | [Array Problem Solving & Searching](lessons/day-07-array-problem-solving-and-searching.md) | Two pointers, second largest, duplicates, Linear & Binary Search |
| 8 | [ArrayList & Dynamic Arrays](lessons/day-08-arraylist-and-dynamic-arrays.md) | `ArrayList` methods, wrapper classes, Array vs ArrayList |
| 9 | [LinkedList](lessons/day-09-linkedlist.md) | Nodes & references, Java `LinkedList`, building your own linked list |
| 10 | [Stack and Queue](lessons/day-10-stack-and-queue.md) | LIFO vs FIFO, `Stack`, `Queue`, `ArrayDeque` |

### Part 3 — Algorithms & Complexity

| Day | Lesson | What You'll Learn |
|-----|--------|-------------------|
| 11 | [Recursion](lessons/day-11-recursion.md) | Base case, call stack, factorial, Fibonacci |
| 12 | [Sorting Algorithms](lessons/day-12-sorting-algorithms.md) | Bubble, Selection & Insertion Sort, comparing algorithms |
| 13 | [Big O and Time Complexity](lessons/day-13-big-o-and-time-complexity.md) | O(1), O(log n), O(n), O(n²), analysing your own code |

### Part 4 — Hashing, Patterns & Interview Problem Solving

| Day | Lesson | What You'll Learn |
|-----|--------|-------------------|
| 14 | [HashMap and HashSet](lessons/day-14-hashmap-and-hashset.md) | Key–value storage, unique values, duplicate detection in O(n) |
| 15 | [Collections Framework and Iterator](lessons/day-15-collections-framework-and-iterator.md) | `List` / `Set` / `Queue` / `Map`, `Iterator`, choosing the right collection |
| 16 | [DSA Problem Solving](lessons/day-16-dsa-problem-solving.md) | Frequency counting, duplicate detection, Two Sum with HashMap |
| 17 | [Two Pointers Technique](lessons/day-17-two-pointers-technique.md) | Opposite-ends and same-direction pointers, palindrome, remove duplicates |
| 18 | [Sliding Window Technique](lessons/day-18-sliding-window-technique.md) | Fixed and variable windows, maximum subarray sum in O(n) |
| 19 | [String DSA Problems](lessons/day-19-string-dsa-problems.md) | Immutability, reverse, anagram, character frequency |
| 20 | [String DSA Interview Problems](lessons/day-20-string-dsa-interview-problems.md) | `StringBuilder`, Two Sum, longest substring without repeating characters |
| 21 | [DSA Revision & Problem-Solving Practice](lessons/day-21-dsa-revision-and-problem-solving-practice.md) | Recognising patterns and choosing the right technique |
| 22 | [Binary Search](lessons/day-22-binary-search.md) | Searching sorted arrays in O(log n), iterative and recursive versions |

### Part 5 — Trees, Heaps, Graphs & Advanced Problem Solving

| Day | Lesson | What You'll Learn |
|-----|--------|-------------------|
| 23 | [Binary Search Interview Problems](lessons/day-23-binary-search-interview-problems.md) | First and last occurrence, counting occurrences in O(log n) |
| 24 | [Recursion and Backtracking](lessons/day-24-recursion-and-backtracking.md) | Choose–explore–unchoose, subsets, the backtracking pattern |
| 25 | [Backtracking Interview Problems](lessons/day-25-backtracking-interview-problems.md) | Permutations, combination sum, pruning the search tree |
| 26 | [Binary Trees](lessons/day-26-binary-trees.md) | Tree terminology, preorder / inorder / postorder traversals |
| 27 | [Binary Search Tree](lessons/day-27-binary-search-tree.md) | BST insert, search and delete, sorted inorder traversal |
| 28 | [AVL Tree](lessons/day-28-avl-tree.md) | Balanced trees, balance factor, LL / RR / LR / RL rotations |
| 29 | [Heap Data Structure](lessons/day-29-heap-data-structure.md) | Min heap, max heap, `PriorityQueue`, Kth largest |
| 30 | [Graph Data Structure](lessons/day-30-graph-data-structure.md) | Adjacency list, BFS with a queue, DFS with recursion |

**The 30-day series is complete.** After Day 30, keep practising interview problems, revisit the topics you found hardest, and explore dynamic programming and system design basics next.

---

## Running the Code Examples

Some examples are complete programs and some are short snippets that illustrate one idea. For a complete program, save it in a file named after the class containing main — for example, public class BubbleSort goes in BubbleSort.java, and public class Main goes in Main.java — then run javac BubbleSort.java and java BubbleSort (using your example's class name). For a short snippet, place it inside the main method of a small program, then compile and run it the same way.

## Author

**Dulal Uddin** — Senior Java Software Engineer based in Dhaka, Bangladesh, specialising in enterprise and healthcare IT systems (LIS/HIS, HL7 & ASTM laboratory integration) with Java, Spring Boot, and microservices.

- LinkedIn: https://linkedin.com/in/dulal-uddin-66637442/

## Contributing

Found a mistake or a clearer way to explain something? Issues and pull requests are welcome.

## License

This tutorial is shared for learning purposes. Feel free to use it for your own study and to share it with attribution.
