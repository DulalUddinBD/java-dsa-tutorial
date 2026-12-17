# Day 30 — Graph Data Structure in Java

Congratulations — today is **Day 30**, the final lesson of your Java DSA journey. We finish with the **Graph**: vertices, edges, adjacency lists, and the two great traversal algorithms, **BFS** and **DFS**. Graphs model anything connected — maps, social networks, computer networks, and hospital referral systems.

## Learning Objectives

By the end of this lesson, you will be able to:

- Explain what a vertex and an edge are, and recognise undirected, directed, and weighted graphs
- Represent a graph with an adjacency matrix and with an adjacency list, and say when each is better
- Implement BFS (Breadth First Search) using a Queue
- Implement DFS (Depth First Search) using recursion
- Compare BFS and DFS, including why BFS finds the shortest path in an unweighted graph
- State the O(V + E) complexity of graph traversal

## 1. What Is a Graph?

A Graph is a non-linear data structure consisting of:

- **Vertex (node):** represents an object or location.
- **Edge:** represents a connection between two vertices.

Example: hospital departments connected through a referral system. Consider this graph:

```text
      A
     / \
    B   C
    |   |
    D---E
```

Here `A, B, C, D, E` are vertices, and the connections between them are edges. Unlike a tree, a graph may contain cycles — above, `A → B → D → E → C → A` loops back to the start — and a vertex may connect to any number of others.

## 2. Types of Graphs

### A. Undirected Graph

Connections work in both directions: if A is connected to B, then B is also connected to A. Friendships in a social network work this way.

### B. Directed Graph

Connections have a specific direction:

```text
A ---> B ---> C
```

A can reach B, but B cannot necessarily reach A. One-way streets and "follows" relationships are directed.

### C. Weighted Graph

Each edge has a weight or cost:

- A to B = 5 km
- A to C = 10 km
- B to D = 3 km

This is useful for finding the shortest route, for example between hospitals in a referral network.

## 3. Graph Representation in Java

There are two common ways to represent graphs: the adjacency matrix and the adjacency list.

### A. Adjacency Matrix

An adjacency matrix uses a 2D array. For three vertices A, B, C that are all connected to each other:

```text
    A B C
A   0 1 1
B   1 0 1
C   1 1 0
```

```java
int[][] graph = {
    {0, 1, 1},
    {1, 0, 1},
    {1, 1, 0}
};
```

Here `1` means an edge exists and `0` means no edge. Checking whether an edge exists is O(1), but the matrix always costs O(V²) space, even when very few edges exist.

### B. Adjacency List

An adjacency list stores the neighbours of each vertex:

```text
A → B, C
B → A, D
C → A, D
D → B, C
```

```java
import java.util.Arrays;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

public class Main {
    public static void main(String[] args) {

        Map<String, List<String>> graph = new HashMap<>();

        graph.put("A", Arrays.asList("B", "C"));
        graph.put("B", Arrays.asList("A", "D"));
        graph.put("C", Arrays.asList("A", "D"));
        graph.put("D", Arrays.asList("B", "C"));

        System.out.println(graph);
    }
}
```

**Why use an adjacency list?** It saves memory when a graph has relatively few edges compared with the maximum possible number — which is true of most real-world graphs. It is the representation used in the BFS and DFS code below.

## 4. BFS — Breadth First Search

BFS is an important interview topic. It visits nodes **level by level** — all neighbours of the start first, then their neighbours — and it uses a **Queue** (Day 10).

Imagine visiting hospital departments by checking all directly connected departments first, then the next level. Consider this graph:

```text
        A
       / \
      B   C
     / \   \
    D   E   F
```

The BFS traversal from A is:

```text
A → B → C → D → E → F
```

### How BFS works

1. Start at A: put A into the queue and mark it visited.
2. Remove A from the queue and visit it; add its unvisited neighbours B and C.
3. Remove B and visit it; add D and E.
4. Remove C and visit it; add F.
5. Continue removing from the front of the queue until it is empty.

Marking a vertex visited **when it is added to the queue** (not when it is removed) prevents the same vertex being queued twice.

### Java Code — BFS

```java
import java.util.Arrays;
import java.util.HashSet;
import java.util.LinkedHashMap;
import java.util.LinkedList;
import java.util.List;
import java.util.Map;
import java.util.Queue;
import java.util.Set;

public class Main {

    static void bfs(Map<String, List<String>> graph, String start) {

        Queue<String> queue = new LinkedList<>();
        Set<String> visited = new HashSet<>();

        queue.add(start);
        visited.add(start);

        while (!queue.isEmpty()) {

            String current = queue.poll();
            System.out.print(current + " ");

            for (String neighbour : graph.get(current)) {
                if (!visited.contains(neighbour)) {
                    visited.add(neighbour);
                    queue.add(neighbour);
                }
            }
        }
    }

    public static void main(String[] args) {

        Map<String, List<String>> graph = new LinkedHashMap<>();

        graph.put("A", Arrays.asList("B", "C"));
        graph.put("B", Arrays.asList("A", "D", "E"));
        graph.put("C", Arrays.asList("A", "F"));
        graph.put("D", Arrays.asList("B"));
        graph.put("E", Arrays.asList("B"));
        graph.put("F", Arrays.asList("C"));

        bfs(graph, "A");
    }
}
```

Output:

```text
A B C D E F
```

### Understand these three lines

```java
Queue<String> queue = new LinkedList<>();
```

The queue stores the nodes waiting to be visited, in first-in, first-out order — this is what produces the level-by-level traversal.

```java
Set<String> visited = new HashSet<>();
```

The visited set prevents visiting the same node repeatedly, which matters because graphs contain cycles.

```java
String current = queue.poll();
```

This removes and returns the node at the front of the queue — the one that has been waiting longest.

## 5. DFS — Depth First Search

DFS visits one path **as deeply as possible** before going back. It uses a **Stack**, or equivalently **recursion** (Day 11) — the call stack does the same job.

For the same graph:

```text
        A
       / \
      B   C
     / \   \
    D   E   F
```

One possible DFS traversal from A is:

```text
A → B → D → E → C → F
```

From A we go to B, from B deep to D; D has nowhere new to go, so we backtrack to B and try E; then backtrack to A and explore C and F. The exact order depends on the order of neighbours in the adjacency list.

### Java Code — DFS Using Recursion

```java
import java.util.Arrays;
import java.util.HashSet;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
import java.util.Set;

public class Main {

    static void dfs(Map<String, List<String>> graph,
                    String current,
                    Set<String> visited) {

        visited.add(current);
        System.out.print(current + " ");

        for (String neighbour : graph.get(current)) {
            if (!visited.contains(neighbour)) {
                dfs(graph, neighbour, visited);
            }
        }
    }

    public static void main(String[] args) {

        Map<String, List<String>> graph = new LinkedHashMap<>();

        graph.put("A", Arrays.asList("B", "C"));
        graph.put("B", Arrays.asList("A", "D", "E"));
        graph.put("C", Arrays.asList("A", "F"));
        graph.put("D", Arrays.asList("B"));
        graph.put("E", Arrays.asList("B"));
        graph.put("F", Arrays.asList("C"));

        Set<String> visited = new HashSet<>();

        dfs(graph, "A", visited);
    }
}
```

Output:

```text
A B D E C F
```

## 6. BFS vs DFS

| Feature | BFS | DFS |
| --- | --- | --- |
| Full form | Breadth First Search | Depth First Search |
| Data structure | Queue | Stack / Recursion |
| Traversal | Level by level | Deep first |
| Shortest path | Yes, in unweighted graphs | Not guaranteed |
| Complexity | O(V + E) | O(V + E) |

Where **V** is the number of vertices and **E** is the number of edges. BFS finds the shortest path (fewest edges) in an unweighted graph because it explores in increasing distance from the start — the first time it reaches a vertex, it has used the fewest possible edges.

## 7. Real-Life Applications

- **Maps and routes:** cities are vertices and roads are edges; weighted graphs help calculate shortest routes.
- **Social networks:** people are vertices and friendships or connections are edges.
- **Computer networks:** computers and routers are vertices and network connections are edges.
- **Hospital information systems:** departments, services, and referral relationships can be represented as connected nodes.

## 8. Important Graph Complexity

Using an adjacency list:

| Operation | Complexity |
| --- | --- |
| Add vertex | O(1) average |
| Add edge | O(1) average |
| BFS | O(V + E) |
| DFS | O(V + E) |
| Check whether an edge exists | O(degree of vertex) |

Every vertex is visited once and every edge is examined when its endpoint is processed, which is why traversal is O(V + E) rather than O(V²).

## Homework

Try these without looking at the lesson.

### Problem 1 — Understand the Graph

Given:

```text
      A
     / \
    B   C
   /     \
  D       E
```

How many vertices and edges are there?

### Problem 2 — BFS

For the same graph, what is the BFS traversal starting from A?

### Problem 3 — DFS

For the same graph, what is one possible DFS traversal starting from A, visiting left-side neighbours first?

### Problem 4 — Java Coding

Create this graph using an adjacency list and print all neighbours of A:

```text
A → B, C
B → A, D
C → A, D
D → B, C
```

### Problem 5 — Concept

Why do we need a `visited` set in BFS and DFS?

<details>
<summary>Homework Answers</summary>

1. **5 vertices** (A, B, C, D, E) and **4 edges** (A–B, A–C, B–D, C–E).
2. `A B C D E` — level by level: A, then its neighbours B and C, then D and E.
3. `A B D C E` — go deep down the left side first (A → B → D), backtrack, then explore C and E.
4. Build a `Map<String, List<String>>` as in Section 3, then `System.out.println(graph.get("A"));` prints `[B, C]`.
5. Graphs can contain cycles, so without `visited` the traversal would revisit nodes forever. The set guarantees each vertex is processed exactly once.

</details>

## Mini Quiz

1. What does a vertex represent in a graph?
   - A. A connection
   - B. A node
   - C. A weight

2. Which data structure does BFS use?
   - A. Stack
   - B. Queue
   - C. HashMap

3. Which technique is commonly used to implement DFS?
   - A. Recursion
   - B. Queue only
   - C. Binary Search

4. What is the time complexity of BFS using an adjacency list?
   - A. O(n²)
   - B. O(log n)
   - C. O(V + E)

<details>
<summary>Answer Key</summary>

1. **B** — A vertex is a node; the connections between vertices are edges.
2. **B** — The queue's first-in, first-out order produces the level-by-level traversal.
3. **A** — Recursion (or an explicit stack) gives the go-deep, then backtrack behaviour.
4. **C** — Each vertex is visited once and each edge is examined, so O(V + E).

</details>

## Summary / Key Takeaways

- A **graph** is vertices connected by edges; it may be undirected, directed, or weighted, and unlike a tree it may contain cycles.
- An **adjacency list** (`Map<String, List<String>>`) is the usual representation for sparse real-world graphs; an adjacency matrix costs O(V²) space.
- **BFS** uses a Queue, visits level by level, and finds the shortest path in an unweighted graph.
- **DFS** uses recursion or a Stack, goes as deep as possible, then backtracks.
- Both traversals need a `visited` set and run in **O(V + E)** time.

## Course Complete

You have reached the end of the 30-day series — congratulations. Look back at how far the journey has come:

- **Days 1–5 — Foundations:** thinking like a programmer, variables, operators, loops, and nested loops.
- **Days 6–10 — Core structures:** arrays, searching, `ArrayList`, `LinkedList`, Stack, and Queue.
- **Days 11–13 — Algorithms and complexity:** recursion, sorting, and Big O analysis.
- **Days 14–22 — Hashing and patterns:** `HashMap` and `HashSet`, the Collections Framework, Two Sum, Two Pointers, Sliding Window, String problems, and Binary Search.
- **Days 23–30 — Advanced structures:** Binary Search interview problems, Trees, Binary Search Trees, AVL Trees, Backtracking, Heap and `PriorityQueue`, and finally Graphs with BFS and DFS.

You now have the core DSA toolkit used in Java interviews and real systems — from counting duplicate patient IDs with a `HashSet` to modelling hospital referrals as a graph.

### Suggested next steps

- **Practise interview problems regularly:** revisit the pattern lessons (Two Pointers, Sliding Window, HashMap problems) and solve a few problems each week, explaining your logic out loud before coding.
- **Revisit your weak topics:** redo the homework and quizzes for any day that felt difficult; the answer keys make self-checking easy.
- **Go one level deeper:** weighted-graph shortest paths (Dijkstra's algorithm uses the heap from Day 29), dynamic programming, and system design basics build naturally on what you have learned.

Thank you for learning day by day. Keep the habit that started on Day 1: **Problem → Logic → Algorithm → Code**.

Return to the course index: [Course README](../README.md)
