# Day 28 — AVL Tree in Java (Balanced Binary Search Tree)

Yesterday's Binary Search Tree is fast when it is balanced — and slow when it is not. Today we fix that with the **AVL Tree**, a self-balancing BST that keeps search, insert and delete at O(log n) no matter what order values arrive in.

## Learning Objectives

By the end of this lesson, you will be able to:

- Explain why a plain BST can degrade to O(n) and how an AVL Tree prevents it
- Calculate a node's balance factor from subtree heights
- Recognise the four imbalance cases — LL, RR, LR and RL — and the rotation(s) that fix each
- Implement AVL insertion in Java with height tracking and rotations
- State the time complexity of AVL search, insert and delete

## 1. Why Do We Need an AVL Tree?

In Day 27, we learned Binary Search Trees. A normal BST can become unbalanced. For example, insert these values in order:

```java
int[] values = {10, 20, 30, 40, 50};
```

Every new value is greater than all previous ones, so every node gets only a right child:

```text
10
  \
   20
     \
      30
        \
         40
           \
            50
```

This looks like a linked list. Searching for `50` requires checking every node:

- Balanced BST: approximately **O(log n)**
- Skewed BST: **O(n)**

In a real system — say, patient IDs arriving in increasing order — sorted input is common, so this is not a rare edge case.

**Solution: the AVL Tree**, which rebalances itself automatically after every insertion (and deletion).

## 2. What Is an AVL Tree?

An **AVL Tree** is a self-balancing Binary Search Tree. It follows the normal BST rule (smaller left, greater right), plus one extra rule:

> For **every** node, the height difference between its left and right subtrees must be at most 1.

This difference is called the **balance factor**. Whenever an insertion breaks the rule, the tree performs a **rotation** — a small, local rearrangement — to restore balance.

## 3. Understand Balance Factor

```text
BalanceFactor = Height(Left) - Height(Right)
```

Height here counts nodes on the longest downward path: a leaf has height 1, and an empty (`null`) subtree has height 0.

The valid balance factors are:

| Balance Factor | Meaning | Valid? |
| --- | --- | --- |
| -1 | Right subtree is one level taller | Yes |
| 0 | Both subtrees have equal height | Yes |
| +1 | Left subtree is one level taller | Yes |

If a balance factor becomes less than -1 or greater than +1, the tree needs rebalancing.

Example:

```text
    30
   /
  20
 /
10
```

At node `30`:

- Left height = 2 (nodes `20` and `10`)
- Right height = 0
- Balance factor = 2 − 0 = **2** → unbalanced

## 4. Four AVL Rotation Cases

This is the most important part of today's lesson. An imbalance is named by the path from the unbalanced node down to the newly inserted node: **L** for a left turn, **R** for a right turn. There are four cases.

### Case 1: LL (Left-Left)

Insert `{30, 20, 10}` — each new value goes left:

```text
    30
   /
  20
 /
10
```

Fix with a single **right rotation** on `30`:

```text
    20
   /  \
  10   30
```

**LL → Right Rotation**

### Case 2: RR (Right-Right)

Insert `{10, 20, 30}` — each new value goes right:

```text
10
  \
   20
     \
      30
```

Fix with a single **left rotation** on `10`:

```text
    20
   /  \
  10   30
```

**RR → Left Rotation**

### Case 3: LR (Left-Right)

Insert `{30, 10, 20}` — left from the root, then right:

```text
    30
   /
  10
    \
     20
```

Two steps:

1. **Left rotation** on node `10` (this turns the shape into the LL case).
2. **Right rotation** on node `30`.

Result:

```text
    20
   /  \
  10   30
```

**LR → Left Rotation, then Right Rotation**

### Case 4: RL (Right-Left)

Insert `{10, 30, 20}` — right from the root, then left:

```text
10
  \
   30
  /
 20
```

Two steps:

1. **Right rotation** on node `30` (this turns the shape into the RR case).
2. **Left rotation** on node `10`.

Result:

```text
    20
   /  \
  10   30
```

**RL → Right Rotation, then Left Rotation**

> **Pattern to remember:** LL and RR are "straight lines" and need one rotation. LR and RL are "zigzags" and need two rotations — the first one straightens the zigzag, the second one balances the tree. In all four cases, the middle value ends up as the new root of the three.

## 5. Implement an AVL Tree in Java

Let's build it step by step. The structure mirrors the BST from Day 27, with height tracking and rotations added.

### Step 1: Create the Node class

```java
class Node {
    int data;
    int height;
    Node left;
    Node right;

    Node(int data) {
        this.data = data;
        this.height = 1;
    }
}
```

The extra `height` field stores the height of the subtree rooted at this node, so balance factors can be calculated in O(1) instead of re-measuring the tree every time. A new leaf starts with height 1.

### Step 2: Get height

```java
static int height(Node node) {
    if (node == null) {
        return 0;
    }

    return node.height;
}
```

### Step 3: Calculate balance factor

```java
static int getBalance(Node node) {

    if (node == null) {
        return 0;
    }

    return height(node.left) - height(node.right);
}
```

### Step 4: Right rotation

A right rotation lifts the left child `x` up to become the new root of this subtree, and pushes `y` down to become `x`'s right child. The middle subtree `t2` (values between `x` and `y`) is reattached as `y`'s left child, so the BST ordering is preserved:

```java
static Node rightRotate(Node y) {

    Node x = y.left;
    Node t2 = x.right;

    x.right = y;
    y.left = t2;

    y.height = 1 + Math.max(
        height(y.left),
        height(y.right)
    );

    x.height = 1 + Math.max(
        height(x.left),
        height(x.right)
    );

    return x;
}
```

Note the order of the height updates: `y` is now lower in the tree, so its height is recalculated **before** `x`'s.

### Step 5: Left rotation

The mirror image — the right child `y` becomes the new root, and `x` becomes its left child:

```java
static Node leftRotate(Node x) {

    Node y = x.right;
    Node t2 = y.left;

    y.left = x;
    x.right = t2;

    x.height = 1 + Math.max(
        height(x.left),
        height(x.right)
    );

    y.height = 1 + Math.max(
        height(y.left),
        height(y.right)
    );

    return y;
}
```

### Step 6: Insert and balance

This is where everything comes together. Insertion starts as a normal BST insert; then, as the recursion unwinds, each node on the way back up updates its height, checks its balance factor, and rotates if needed:

```java
static Node insert(Node node, int value) {

    // Normal BST insertion
    if (node == null) {
        return new Node(value);
    }

    if (value < node.data) {
        node.left = insert(node.left, value);
    } else if (value > node.data) {
        node.right = insert(node.right, value);
    } else {
        return node; // No duplicates
    }

    // Update height
    node.height = 1 + Math.max(
        height(node.left),
        height(node.right)
    );

    // Calculate balance factor
    int balance = getBalance(node);

    // LL case
    if (balance > 1 && value < node.left.data) {
        return rightRotate(node);
    }

    // RR case
    if (balance < -1 && value > node.right.data) {
        return leftRotate(node);
    }

    // LR case
    if (balance > 1 && value > node.left.data) {
        node.left = leftRotate(node.left);
        return rightRotate(node);
    }

    // RL case
    if (balance < -1 && value < node.right.data) {
        node.right = rightRotate(node.right);
        return leftRotate(node);
    }

    return node;
}
```

How the cases are detected: `balance > 1` means the left subtree is too tall, and comparing `value` with `node.left.data` tells us whether the new node went into the left-left (LL) or left-right (LR) position. The mirror logic handles `balance < -1`.

## 6. Complete Program

```java
class Node {
    int data;
    int height;
    Node left;
    Node right;

    Node(int data) {
        this.data = data;
        this.height = 1;
    }
}

public class Main {

    static int height(Node node) {
        return node == null ? 0 : node.height;
    }

    static int getBalance(Node node) {
        return node == null ? 0 :
            height(node.left) - height(node.right);
    }

    static Node rightRotate(Node y) {
        Node x = y.left;
        Node t2 = x.right;

        x.right = y;
        y.left = t2;

        y.height = 1 + Math.max(
            height(y.left), height(y.right));

        x.height = 1 + Math.max(
            height(x.left), height(x.right));

        return x;
    }

    static Node leftRotate(Node x) {
        Node y = x.right;
        Node t2 = y.left;

        y.left = x;
        x.right = t2;

        x.height = 1 + Math.max(
            height(x.left), height(x.right));

        y.height = 1 + Math.max(
            height(y.left), height(y.right));

        return y;
    }

    static Node insert(Node node, int value) {

        if (node == null) {
            return new Node(value);
        }

        if (value < node.data) {
            node.left = insert(node.left, value);
        } else if (value > node.data) {
            node.right = insert(node.right, value);
        } else {
            return node; // No duplicates
        }

        node.height = 1 + Math.max(
            height(node.left), height(node.right));

        int balance = getBalance(node);

        // LL case
        if (balance > 1 && value < node.left.data) {
            return rightRotate(node);
        }

        // RR case
        if (balance < -1 && value > node.right.data) {
            return leftRotate(node);
        }

        // LR case
        if (balance > 1 && value > node.left.data) {
            node.left = leftRotate(node.left);
            return rightRotate(node);
        }

        // RL case
        if (balance < -1 && value < node.right.data) {
            node.right = rightRotate(node.right);
            return leftRotate(node);
        }

        return node;
    }

    static void inorder(Node root) {

        if (root == null) {
            return;
        }

        inorder(root.left);
        System.out.print(root.data + " ");
        inorder(root.right);
    }

    public static void main(String[] args) {

        Node root = null;

        int[] values = {10, 20, 30, 40, 50, 25};

        for (int value : values) {
            root = insert(root, value);
        }

        System.out.println("AVL Tree Inorder:");
        inorder(root);
    }
}
```

Output:

```text
AVL Tree Inorder:
10 20 25 30 40 50
```

The values were inserted mostly in ascending order — which would skew a plain BST into a chain — yet the inorder output is sorted and the tree stays balanced. Tracing the insertions: inserting `30` triggers an RR left rotation (root becomes `20`), inserting `50` triggers another (subtree root becomes `40`), and inserting `25` triggers an RL double rotation, leaving `30` as the final root:

```text
        30
       /  \
      20   40
     / \     \
    10 25     50
```

Every node's balance factor is -1, 0 or +1 — exactly as the AVL rule requires.

## 7. AVL Tree Time Complexity

| Operation | Time Complexity |
| --- | --- |
| Search | O(log n) |
| Insert | O(log n) |
| Delete | O(log n) |
| Inorder traversal | O(n) |

Because rotations keep the height at O(log n), search, insertion and deletion stay efficient even for sorted input. That guarantee is the whole point of a balanced tree.

> **Note:** This lesson implements AVL insertion and traversal. AVL deletion needs additional rebalancing logic on the way back up the tree; it builds on the same rotations and can be learned separately.

## Homework

### Problem 1 — Identify the rotation

A tree is built by inserting `40`, then `30`, then `20` (each new value goes left). Which rotation case is this, and which rotation fixes it?

### Problem 2 — Identify the rotation

A tree is built by inserting `10`, then `20`, then `30` (each new value goes right). Which rotation case is this, and which rotation fixes it?

### Problem 3 — Final tree

What will the final AVL tree look like after inserting these values?

```java
int[] values = {30, 10, 20};
```

### Problem 4 — Coding

Modify the complete program to insert these values, then print the inorder traversal:

```java
int[] values = {50, 40, 30, 20, 10};
```

<details>
<summary>Homework Answers</summary>

1. **LL case** — fixed with a single **right rotation**, giving root `30` with left child `20` and right child `40`.
2. **RR case** — fixed with a single **left rotation**, giving root `20` with left child `10` and right child `30`.
3. This is the **LR case**: left rotation on `10`, then right rotation on `30`. Final tree:

   ```text
       20
      /  \
     10   30
   ```

4. Inorder output: `10 20 30 40 50`. Even though the values arrive in descending order, rotations keep the tree balanced — the final root is `40`, with left subtree rooted at `20` (children `10` and `30`) and right child `50`.

</details>

## Mini Quiz

1. What is the valid balance factor range in an AVL Tree?
   - A. -1, 0, +1
   - B. -2, 0, +2
   - C. 0, 1, 2

2. Which rotation fixes an LL case?
   - A. Left rotation
   - B. Right rotation
   - C. Left rotation, then right rotation

3. What is the search complexity of an AVL Tree?
   - A. O(n)
   - B. O(1)
   - C. O(log n)

<details>
<summary>Answer Key</summary>

1. **A** — Every node's balance factor must be -1, 0 or +1; anything outside that range triggers a rotation.
2. **B** — An LL imbalance is a straight line to the left, fixed by one right rotation.
3. **C** — Rotations keep the height at O(log n), so search follows one short path down the tree.

</details>

## Summary / Key Takeaways

- A plain BST inserted with sorted data becomes a **skewed chain** with O(n) operations; an **AVL Tree** prevents this by rebalancing itself after every update.
- The **balance factor** — `Height(Left) - Height(Right)` — must stay within **-1, 0, +1** at every node.
- Four imbalance cases: **LL** (right rotation), **RR** (left rotation), **LR** (left then right rotation) and **RL** (right then left rotation).
- Each node stores its subtree **height**; insertion updates heights on the way back up and rotates wherever the balance factor breaks the rule, always recalculating the lower node's height first.
- The payoff: search, insert and delete are guaranteed **O(log n)**, whatever order the data arrives in.

**Next:** [Day 29 → Heap Data Structure](day-29-heap-data-structure.md)
