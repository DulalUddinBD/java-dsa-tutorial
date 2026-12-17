# Day 27 — Binary Search Tree (BST) in Java

Yesterday you built a Binary Tree and learned to traverse it. Today the tree gets a rule that makes it searchable: the **Binary Search Tree (BST)**. You will learn how to **insert, search and delete** data in a BST — a core Java interview topic.

## Learning Objectives

By the end of this lesson, you will be able to:

- State the BST rule and check whether a tree satisfies it
- Insert a value into a BST using recursion
- Search for a value by following one path down the tree
- Delete a node in all three cases: leaf, one child, and two children (inorder successor)
- Explain why inorder traversal of a BST prints values in ascending order
- Compare balanced and worst-case (skewed) BST complexity

## 1. What Is a Binary Search Tree?

A Binary Search Tree is a special type of Binary Tree that follows a simple rule at **every** node:

- Values **smaller** than the current node go in its **left** subtree.
- Values **greater** than the current node go in its **right** subtree.
- For this lesson, we will not insert duplicate values.

```text
        50
       /  \
      30   70
     / \   / \
    20 40 60 80
```

Check the rule at the root: everything in the left subtree (`20, 30, 40`) is smaller than `50`, and everything in the right subtree (`60, 70, 80`) is greater. The same holds at `30` (left `20`, right `40`) and at `70` (left `60`, right `80`).

**Real-life example:** imagine organising patient IDs. Smaller IDs are placed on the left, larger IDs on the right. To find one ID, each comparison tells you which side to search — just like binary search (Day 22), but on a tree. This structure helps us search efficiently when the tree is balanced.

## 2. Create a TreeNode Class

We use the same node as Day 26:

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

| Field | Purpose |
| --- | --- |
| `data` | Stores the value |
| `left` | Reference to the left child (smaller values) |
| `right` | Reference to the right child (greater values) |

## 3. Insert a Value into a BST

Suppose we want to insert `40` into this tree:

```text
    50
   /
  30
```

Step by step:

- Compare `40` with `50`: `40 < 50`, so go **left**.
- Compare `40` with `30`: `40 > 30`, so go **right**.
- The right child of `30` is empty — insert `40` there.

Result:

```text
    50
   /
  30
    \
     40
```

Notice that new values are always inserted as a **leaf** — we walk down following the BST rule until we find an empty spot.

### Java code — insert

```java
static TreeNode insert(TreeNode root, int value) {

    if (root == null) {
        return new TreeNode(value);
    }

    if (value < root.data) {
        root.left = insert(root.left, value);
    } else if (value > root.data) {
        root.right = insert(root.right, value);
    }
    // value == root.data: duplicate — do nothing

    return root;
}
```

Understand the logic:

- If the current position is empty (`root == null`), create the new node there and return it — the caller links it in as a child.
- If the value is smaller, recursively insert into the **left** subtree; if greater, into the **right** subtree.
- The method returns the (possibly new) root of each subtree, so the tree stays connected. That is why we write `root = insert(root, value);` when inserting into a possibly empty tree.

## 4. Search a Value in a BST

Suppose we want to search for `60`:

```text
        50
       /  \
      30   70
     / \   / \
    20 40 60 80
```

Step by step:

- `60 > 50` → go right.
- `60 < 70` → go left.
- `60 == 60` → found.

Only 3 comparisons, and we never touched the left half of the tree. Each step discards a whole subtree — the same halving idea as binary search.

### Java code — search

```java
static boolean search(TreeNode root, int value) {

    if (root == null) {
        return false;
    }

    if (root.data == value) {
        return true;
    }

    if (value < root.data) {
        return search(root.left, value);
    } else {
        return search(root.right, value);
    }
}
```

If we walk off the bottom of the tree (`root == null`), the value is not present.

## 5. Delete a Value from a BST

Deletion is the trickiest BST operation — and an important interview topic. There are three cases, depending on how many children the node has.

### Case 1: Node has no children (leaf node)

Delete `20`:

```text
        50                 50
       /  \               /  \
      30   70    --->     30   70
     / \                    \
    20 40                    40
```

Simply remove the node — return `null` in its place.

### Case 2: Node has one child

Delete `30` from this smaller tree:

```text
    50                 50
   /                  /
  30       --->       40
    \
     40
```

Replace the node with its only child — return that child in its place. The BST rule still holds, because the child subtree was already on the correct side.

### Case 3: Node has two children

Delete `50` (the root):

```text
        50                 60
       /  \               /  \
      30   70     --->    30   70
     / \   / \           / \     \
    20 40 60 80         20 40     80
```

We cannot simply remove `50` — both subtrees need a parent. Instead, replace its value with its **inorder successor**: the smallest value in its right subtree (here `60`, found by going right once, then left as far as possible). The successor is the next value after `50` in sorted order, so the BST rule still holds. Then delete the successor's original node from the right subtree — that node has at most one child, so it falls into Case 1 or 2.

### Java code — delete

```java
static TreeNode delete(TreeNode root, int value) {

    if (root == null) {
        return null;
    }

    if (value < root.data) {
        root.left = delete(root.left, value);
    } else if (value > root.data) {
        root.right = delete(root.right, value);
    } else {
        // Found the node to delete

        // Case 1: No children
        if (root.left == null && root.right == null) {
            return null;
        }

        // Case 2: One child
        if (root.left == null) {
            return root.right;
        }

        if (root.right == null) {
            return root.left;
        }

        // Case 3: Two children
        TreeNode successor = findMin(root.right);

        root.data = successor.data;

        root.right = delete(root.right, successor.data);
    }

    return root;
}
```

The helper finds the smallest value in a subtree by following `left` references to the bottom:

```java
static TreeNode findMin(TreeNode root) {

    while (root.left != null) {
        root = root.left;
    }

    return root;
}
```

## 6. Inorder Traversal of a BST

An important BST property:

> **Inorder traversal (Left → Root → Right) prints the values in ascending order.**

That makes sense: everything smaller than a node is visited before it, and everything greater after it.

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

Output for our BST:

```text
20 30 40 50 60 70 80
```

This is a favourite interview check: if you are unsure whether your insert logic is correct, print the inorder traversal — it must come out sorted.

## 7. Complete Program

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

    static TreeNode insert(TreeNode root, int value) {

        if (root == null) {
            return new TreeNode(value);
        }

        if (value < root.data) {
            root.left = insert(root.left, value);
        } else if (value > root.data) {
            root.right = insert(root.right, value);
        }

        return root;
    }

    static boolean search(TreeNode root, int value) {

        if (root == null) {
            return false;
        }

        if (root.data == value) {
            return true;
        }

        if (value < root.data) {
            return search(root.left, value);
        } else {
            return search(root.right, value);
        }
    }

    static TreeNode findMin(TreeNode root) {

        while (root.left != null) {
            root = root.left;
        }

        return root;
    }

    static TreeNode delete(TreeNode root, int value) {

        if (root == null) {
            return null;
        }

        if (value < root.data) {
            root.left = delete(root.left, value);
        } else if (value > root.data) {
            root.right = delete(root.right, value);
        } else {

            if (root.left == null && root.right == null) {
                return null;
            }

            if (root.left == null) {
                return root.right;
            }

            if (root.right == null) {
                return root.left;
            }

            TreeNode successor = findMin(root.right);

            root.data = successor.data;

            root.right = delete(root.right, successor.data);
        }

        return root;
    }

    static void inorder(TreeNode root) {

        if (root == null) {
            return;
        }

        inorder(root.left);
        System.out.print(root.data + " ");
        inorder(root.right);
    }

    public static void main(String[] args) {

        TreeNode root = null;

        int[] values = {50, 30, 70, 20, 40, 60, 80};

        for (int value : values) {
            root = insert(root, value);
        }

        System.out.println("BST Inorder:");
        inorder(root);

        System.out.println("\nSearch 60: " + search(root, 60));

        root = delete(root, 50);

        System.out.println("After deleting 50:");
        inorder(root);
    }
}
```

Output:

```text
BST Inorder:
20 30 40 50 60 70 80
Search 60: true
After deleting 50:
20 30 40 60 70 80
```

## 8. Time Complexity

| Operation | Balanced BST | Worst Case |
| --- | --- | --- |
| Search | O(log n) | O(n) |
| Insert | O(log n) | O(n) |
| Delete | O(log n) | O(n) |
| Inorder traversal | O(n) | O(n) |

Search, insert and delete each follow **one path** from the root down, so their cost is proportional to the height of the tree. When the tree is balanced, the height is O(log n).

Why can the worst case be O(n)? If we insert values in sorted order, every new value goes to the right:

```text
10
  \
   20
     \
      30
        \
         40
```

The tree becomes **skewed** and behaves like a linked list — searching for the last value checks every node. Fixing exactly this problem is tomorrow's topic: the self-balancing AVL Tree.

## Homework

### Problem 1 — Draw the BST

Insert these values in order and draw the resulting tree:

```java
int[] values = {40, 20, 60, 10, 30, 50, 70};
```

### Problem 2 — Search

In the tree from Problem 1, search for `30`. Which path do you follow?

### Problem 3 — Delete

Delete `20` from the tree in Problem 1. What does the tree look like afterwards?

### Problem 4 — Coding

Write Java code to insert these values into a BST and print them using inorder traversal:

```java
int[] values = {25, 15, 35, 10, 20, 30, 40};
```

<details>
<summary>Homework Answers</summary>

1. A perfectly balanced tree — `40` at the root, `20` and `60` below it, and `10, 30, 50, 70` as the leaves:

   ```text
           40
          /  \
         20   60
        / \   / \
       10 30 50 70
   ```

2. Path: `40 → 20 → 30`. Since `30 < 40` go left, since `30 > 20` go right, and `30` is found.
3. `20` has two children, so it is replaced by its inorder successor — the smallest value in its right subtree, which is `30` — and the original `30` node is removed:

   ```text
           40
          /  \
         30   60
        /     / \
       10    50 70
   ```

   Inorder check: `10 30 40 50 60 70` — still sorted.
4. Reuse the `insert` and `inorder` methods from Section 7 with the given values. Output: `10 15 20 25 30 35 40`

</details>

## Mini Quiz

1. In a BST, where are smaller values stored?
   - A. Left subtree
   - B. Right subtree
   - C. Anywhere

2. What does inorder traversal of a BST print?
   - A. Descending order
   - B. Ascending order
   - C. Random order

3. What is the worst-case search time in an unbalanced (skewed) BST?
   - A. O(log n)
   - B. O(n)
   - C. O(1)

<details>
<summary>Answer Key</summary>

1. **A** — By the BST rule, values smaller than a node go in its left subtree and greater values in its right subtree.
2. **B** — Inorder visits the left (smaller) subtree, then the node, then the right (greater) subtree, so the output is sorted ascending.
3. **B** — A skewed BST behaves like a linked list, so search may have to check every node.

</details>

## Summary / Key Takeaways

- A **BST** keeps smaller values in the left subtree and greater values in the right subtree of every node.
- **Insert** walks down following the rule and adds the new value as a leaf; **search** follows the same single path, discarding a subtree at each step.
- **Delete** has three cases: leaf (remove it), one child (replace it with the child), two children (copy the **inorder successor** — smallest in the right subtree — then delete that successor node).
- **Inorder traversal prints a BST in ascending order** — a quick correctness check for your code.
- Balanced BST operations cost **O(log n)**, but inserting sorted data creates a skewed tree with **O(n)** worst case — which is why balanced trees exist.

**Next:** [Day 28 → AVL Tree](day-28-avl-tree.md)
