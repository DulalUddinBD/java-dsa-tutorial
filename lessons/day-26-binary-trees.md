# Day 26 — Binary Trees in Java

So far, most of our data structures have stored data in a line: arrays, linked lists, stacks and queues. Today we move to a **hierarchical** structure — the **Binary Tree** — which is a very important topic for Java developer interviews and the foundation for the Binary Search Tree (Day 27) and AVL Tree (Day 28).

## Learning Objectives

By the end of this lesson, you will be able to:

- Explain what a tree is and identify the root, children and leaf nodes
- State the rule that makes a tree a *binary* tree
- Create a binary tree in Java using a `TreeNode` class
- Write preorder, inorder and postorder traversals using recursion
- Trace each traversal by hand and state its time and space complexity

## 1. What Is a Tree?

A **tree** is a data structure that stores data in a hierarchical structure — one item at the top, branching out below it.

Real-life example: a hospital organisation.

- Hospital → root
- Departments → child nodes
- Sub-departments → further child nodes

For example, a hospital might branch into Pathology, Radiology and Emergency; Pathology might branch further into Haematology, Biochemistry and Microbiology. Unlike an array, a tree does not store elements in a simple linear sequence — it stores *relationships*.

## 2. What Is a Binary Tree?

A **Binary Tree** is a tree where each node can have **at most two children**:

- a **left child**
- a **right child**

Either child may be missing (`null`).

```text
    10
   /  \
  20   30
 / \
40  50
```

Here:

- `10` is the **root** node (the top of the tree)
- `20` is the left child of `10`; `30` is the right child of `10`
- `40` and `50` are the children of `20`
- `40`, `50` and `30` are **leaf nodes** — they have no children

## 3. Create a Binary Tree in Java

First, we need a `TreeNode` class. It is similar to the `Node` class from the LinkedList lesson (Day 9), except it holds **two** references instead of one:

```java
class TreeNode {
    int data;
    TreeNode left;
    TreeNode right;

    TreeNode(int data) {
        this.data = data;
        this.left = null;
        this.right = null;
    }
}
```

| Code | Meaning |
| --- | --- |
| `int data` | Stores the node value |
| `TreeNode left` | Reference to the left child |
| `TreeNode right` | Reference to the right child |
| `TreeNode(int data)` | Constructor — creates a node with no children yet |

Now build the tree from Section 2 by linking nodes together:

```java
public class Main {

    public static void main(String[] args) {

        TreeNode root = new TreeNode(10);

        root.left = new TreeNode(20);
        root.right = new TreeNode(30);

        root.left.left = new TreeNode(40);
        root.left.right = new TreeNode(50);
    }
}
```

Read `root.left.left` as "the left child of the left child of the root" — that is where `40` lives. Every node is reached by following `left` and `right` references down from the root.

## 4. Tree Traversal

**Traversal** means visiting every node in the tree. Because a tree branches, there is more than one sensible visiting order. Today we learn the three classic depth-first traversals. All three use recursion (Day 11), and all three share the same base case: if the current node is `null`, return.

We will use this tree throughout:

```text
    10
   /  \
  20   30
 / \
40  50
```

### A. Preorder — Root → Left → Right

The root is printed **first**, then the whole left subtree, then the whole right subtree.

```java
static void preorder(TreeNode root) {

    if (root == null) {
        return;
    }

    System.out.print(root.data + " ");

    preorder(root.left);
    preorder(root.right);
}
```

Trace: print `10`, go left to `20`, print `20`, go left to `40`, print `40` (its children are `null`), back up, print `50`, back up to the root, go right and print `30`.

Output:

```text
10 20 40 50 30
```

Easy way to remember: print root, visit left, visit right.

### B. Inorder — Left → Root → Right

The root is printed **in the middle**: left subtree first, then the root, then the right subtree.

```java
static void inorder(TreeNode root) {

    if (root == null) {
        return;
    }

    inorder(root.left);

    System.out.print(root.data + " ");

    inorder(root.right);
}
```

Trace: go left as far as possible to `40` and print it, back up to `20` and print it, then `50`, back up to the root `10`, then right to `30`.

Output:

```text
40 20 50 10 30
```

Keep this traversal in mind — tomorrow you will see that inorder traversal of a Binary Search Tree prints values in sorted order.

### C. Postorder — Left → Right → Root

The root is printed **last**, after both subtrees.

```java
static void postorder(TreeNode root) {

    if (root == null) {
        return;
    }

    postorder(root.left);
    postorder(root.right);

    System.out.print(root.data + " ");
}
```

Trace: `40` and `50` are printed before their parent `20`; `30` is printed before the root; the root `10` comes last of all.

Output:

```text
40 50 20 30 10
```

> **Memory aid:** the name tells you where the *root* is printed — **pre**order = root before its children, **in**order = root in between, **post**order = root after its children. Left always comes before right.

## 5. Complete Program

Putting it all together — one program that builds the tree and prints all three traversals:

```java
class TreeNode {
    int data;
    TreeNode left;
    TreeNode right;

    TreeNode(int data) {
        this.data = data;
        this.left = null;
        this.right = null;
    }
}

public class Main {

    static void preorder(TreeNode root) {
        if (root == null) {
            return;
        }

        System.out.print(root.data + " ");
        preorder(root.left);
        preorder(root.right);
    }

    static void inorder(TreeNode root) {
        if (root == null) {
            return;
        }

        inorder(root.left);
        System.out.print(root.data + " ");
        inorder(root.right);
    }

    static void postorder(TreeNode root) {
        if (root == null) {
            return;
        }

        postorder(root.left);
        postorder(root.right);
        System.out.print(root.data + " ");
    }

    public static void main(String[] args) {

        TreeNode root = new TreeNode(10);

        root.left = new TreeNode(20);
        root.right = new TreeNode(30);

        root.left.left = new TreeNode(40);
        root.left.right = new TreeNode(50);

        System.out.println("Preorder:");
        preorder(root);

        System.out.println("\nInorder:");
        inorder(root);

        System.out.println("\nPostorder:");
        postorder(root);
    }
}
```

Output:

```text
Preorder:
10 20 40 50 30
Inorder:
40 20 50 10 30
Postorder:
40 50 20 30 10
```

## 6. Complexity

| Traversal | Time Complexity | Space Complexity |
| --- | --- | --- |
| Preorder | O(n) | O(h) |
| Inorder | O(n) | O(h) |
| Postorder | O(n) | O(h) |

- `n` is the number of nodes — every node is visited exactly once, so the time is O(n).
- `h` is the height of the tree — the extra space is O(h) because of the recursion call stack: the deepest the calls nest is one per level of the tree.

## Homework

Try these without looking at the answers.

### Problem 1 — Preorder

What is the preorder output of this tree?

```text
    5
   / \
  3   8
 / \
1   4
```

### Problem 2 — Inorder

What is the inorder output of the same tree?

### Problem 3 — Postorder

What is the postorder output of the same tree?

### Problem 4 — Coding

Create this tree using Java, then print its preorder traversal:

```text
     100
    /   \
   50   150
  / \
25  75
```

<details>
<summary>Homework Answers</summary>

1. **Preorder (Root → Left → Right):** `5 3 1 4 8`
2. **Inorder (Left → Root → Right):** `1 3 4 5 8`
3. **Postorder (Left → Right → Root):** `1 4 3 8 5`
4. Build it with `TreeNode root = new TreeNode(100);`, `root.left = new TreeNode(50);`, `root.right = new TreeNode(150);`, `root.left.left = new TreeNode(25);` and `root.left.right = new TreeNode(75);`, then call `preorder(root)`. Output: `100 50 25 75 150`

</details>

## Mini Quiz

1. How many children can a Binary Tree node have at most?
   - A. 1
   - B. 2
   - C. 3

2. What is the preorder traversal order?
   - A. Left → Root → Right
   - B. Root → Left → Right
   - C. Left → Right → Root

3. What is the base case in tree traversal?
   - A. If root is `null`, return
   - B. Print the root
   - C. Create a new node

<details>
<summary>Answer Key</summary>

1. **B** — A binary tree node has at most two children: a left child and a right child.
2. **B** — Preorder prints the root first, then traverses the left subtree, then the right subtree.
3. **A** — When the current node is `null` there is nothing to visit, so the recursive method returns.

</details>

## Summary / Key Takeaways

- A **tree** stores data hierarchically — like a hospital with departments and sub-departments — rather than in a linear sequence.
- A **Binary Tree** node has at most two children: `left` and `right`, either of which may be `null`.
- In Java, a tree is built from `TreeNode` objects linked by references, reached from the **root**.
- **Preorder** (Root → Left → Right), **inorder** (Left → Root → Right) and **postorder** (Left → Right → Root) differ only in *when* the root is printed.
- Every traversal visits each node once — **O(n)** time and **O(h)** extra space for the recursion stack.

**Next:** [Day 27 → Binary Search Tree](day-27-binary-search-tree.md)
