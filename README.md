# 📚 Data Structures & Algorithms in C++

![Language](https://img.shields.io/badge/language-C%2B%2B-blue.svg)
![IDE](https://img.shields.io/badge/IDE-Visual%20Studio%20%7C%20VS%20Code-purple.svg)
![Status](https://img.shields.io/badge/status-learning%20in%20progress-brightgreen.svg)

Classic **data structures and algorithms written from scratch in C++**. Everything uses raw pointers, manual memory management and class templates, with no STL containers for the core structures.

The repository follows a university Data Structures course step by step: stacks, queues, linked lists, dynamic arrays, binary search trees, AVL trees, recursion, sorting and searching. It also includes stack problems (bracket matching, infix/postfix/prefix conversion, expression evaluation) and a full midterm revision file.

---

## 📑 Table of Contents

- [Project Structure](#-project-structure)
- [Data Structures](#-data-structures)
  - [Stack](#1-stack)
  - [Queue](#2-queue)
  - [Dynamic Array](#3-dynamic-array)
  - [Singly Linked List](#4-singly-linked-list)
  - [Doubly Linked List](#5-doubly-linked-list)
  - [Binary Search Tree](#6-binary-search-tree-bst)
  - [AVL Tree](#7-avl-tree-self-balancing-bst)
- [Algorithms](#-algorithms)
  - [Sorting](#sorting-algorithms)
  - [Searching](#searching-algorithms)
  - [Recursion](#recursion-problems)
- [Problems Solved with Stacks](#-problems-solved-with-stacks)
- [Midterm Revision](#-midterm-revision)
- [Complexity Cheat Sheet](#-complexity-cheat-sheet)
- [Getting Started](#-getting-started)
- [Learning Timeline](#-learning-timeline)
- [Author](#-author)

---

## 📁 Project Structure

```
DataStructureAndAlgrothimWithCpp/
│
├── DataStructure/                    # Visual Studio solution (main code lives here)
│   ├── DataStructure.sln
│   └── DataStructure/
│       ├── DataStructure.cpp         # Entry point (main)
│       │
│       ├── StackWithArray.cpp        # Stack – fixed array
│       ├── StackWithLinkedList.cpp   # Stack – linked nodes
│       ├── QueueArray.cpp            # Queue – circular array
│       ├── QueueLinkedList.cpp       # Queue – linked nodes
│       ├── DynamicArray.cpp          # Array list with insert/delete at index
│       ├── SingleLinkedList.cpp      # Singly linked list (2 versions)
│       ├── DoubleLinkedList.cpp      # Doubly linked list
│       ├── BST.cpp                   # Binary Search Tree
│       ├── AVLTree.cpp               # Self-balancing AVL Tree
│       │
│       ├── SortAlgrothim.cpp         # Selection, Bubble, Insertion, Merge, Quick
│       ├── SearchAlgrothim.cpp       # Linear & Binary search
│       ├── Recursion.cpp             # Recursion practice problems
│       ├── ProblemsOnStack.cpp       # Expression & bracket problems
│       └── RevsionToMidTerm.cpp      # Midterm revision (stack, queue, list, expressions)
│
├── .vscode/                          # VS Code config (used for the early Stack work)
├── build/Debug/                      # Old VS Code build output
└── README.md
```

> **Note:** The project started in **VS Code** and moved to **Visual Studio Community** when the Queue was implemented. All up-to-date code is inside `DataStructure/DataStructure/`.

---

## 🧱 Data Structures

### 1. Stack
**LIFO** (Last In, First Out): the last element pushed is the first one removed.

| Implementation | File | Storage | Generic |
|---|---|---|---|
| Array-based | `StackWithArray.cpp` | Fixed array of 100 elements | ✅ `template <class t>` |
| Linked-based | `StackWithLinkedList.cpp` | Dynamically allocated nodes | ✅ `template <class t>` |

**Operations:** `Push`, `Pop`, `GetTop` / `getTop`, `IsEmpty`, `IsFull` (array only), `Print` / `Display`

```cpp
Stack<int> s;
s.Push(10);
s.Push(20);
s.Push(30);
s.Display();      // [ 30 20 10 ]
s.Pop();
cout << s.getTop(); // 20
```

---

### 2. Queue
**FIFO** (First In, First Out): elements leave in the order they arrived.

| Implementation | File | Storage | Generic |
|---|---|---|---|
| Circular array | `QueueArray.cpp` | Array with wrap-around `front` / `back` indexes (`% MaxSize`) | ✅ |
| Linked-based | `QueueLinkedList.cpp` | Nodes with `front` & `back` pointers | ✅ |

**Operations:** `Enqueue`, `Dequeue`, `Front`, `Back`, `IsEmpty`, `IsFull` (array), `Size` (linked), `Clear` (linked), `Display`

```cpp
QueueArray<int> q(5);
q.Enqueue(1);
q.Enqueue(2);
q.Enqueue(3);
q.Dequeue();
cout << q.Front();  // 2
```

---

### 3. Dynamic Array
**File:** `DynamicArray.cpp`: an array-backed list with a configurable capacity (default 10).

**Operations:**
| Method | Description |
|---|---|
| `InsertAt(pos, element)` | Insert at any index, shifting elements right |
| `DeleteAt(pos)` | Remove at any index, shifting elements left |
| `Push(element)` | Append to the end |
| `Enqueue(element)` | Insert at the beginning |
| `GetElement(index)` / `UpdateElement(index, value)` | Read / modify by index |
| `Search(element)` | Linear search, returns index or `-1` |
| `PushIfNotExist(element)` | Append only if not already present |
| `Size()`, `IsEmpty()`, `IsFull()`, `Clear()`, `Display()` | Utilities |

Memory is released in the destructor (`delete[] arr`).

---

### 4. Singly Linked List
**File:** `SingleLinkedList.cpp`, with two implementations:

**a) `singleLinkedList<T>`**: generic, keeps `head`, `tail` and `length`
- `Enqueue` (insert front), `Push` (insert back), `Insert(element, pos)`
- `Dequeue` (remove front), `Pop` (remove back), `RemoveAt(pos)`
- `Search`, `Reverse`, `Clear`, `Display`, `IsEmpty`

**b) `LinkedListV2`**: `int` list using only a `Head` pointer
- `InsertAtFirst`, `InsertAtLast`, `InsertAtAnyPosition`
- `DeleteAtFirst`, `DeleteAtLast`, `DeleteAtAnyPosition`
- `Search`, `Count`, `Reverse`, `Display`

---

### 5. Doubly Linked List
**File:** `DoubleLinkedList.cpp`: `DoubleLinkedList<T>`. Each node has `next` **and** `prev` pointers, so removing from the tail is O(1).

**Operations:** `Enqueue`, `Push`, `Insert(element, pos)`, `Dequeue`, `Pop`, `RemoveAt(pos)`, `Search`, `Reverse`, `Clear`, `IsEmpty`, and two ways to print:
- `DisplayLikeQueue()`: head → tail
- `DisplayLikeStack()`: tail → head

---

### 6. Binary Search Tree (BST)
**File:** `BST.cpp`, class `Tree`

Every node's left subtree holds smaller (or equal) values and its right subtree holds larger values.

| Category | Methods |
|---|---|
| Insert | `Insert(element)` (iterative) |
| Delete | `Delete(item)`: handles leaf, one child, and two children (replaced by in-order successor) |
| Min / Max | `FindMin()`, `FindMax()` (iterative) · `FindMinRecursion()`, `FindMaxRecursion()` |
| Breadth-First | `BreadthTraverse()`: level-order using a queue |
| Depth-First | `PreOrder()` (Root-L-R) · `InOrder()` (L-Root-R → sorted output) · `PostOrder()` (L-R-Root) |

```cpp
Tree t;
t.Insert(50); t.Insert(30); t.Insert(70);
t.Insert(20); t.Insert(40);
t.InOrder();          // 20 30 40 50 70
t.BreadthTraverse();  // 50 30 70 20 40
t. Delete(30);
```

---

### 7. AVL Tree (Self-Balancing BST)
**File:** `AVLTree.cpp`, class `AVLTree`

A BST that rebalances itself after every insert and delete so that the heights of each node's two subtrees differ by at most 1.

**How balancing works:**
- `BalanceFactor(node) = height(left) − height(right)`
- If the factor is **+2** → left-heavy → **Right Rotation** (or **Left-Right** if the left child leans right)
- If the factor is **−2** → right-heavy → **Left Rotation** (or **Right-Left** if the right child leans left)

| Rotation case | Fix |
|---|---|
| LL | `RightRotation(r)` |
| RR | `LeftRotation(r)` |
| LR | `LeftRotation(r->Left)` → `RightRotation(r)` |
| RL | `RightRotation(r->Right)` → `LeftRotation(r)` |

**Operations:** `Insert`, `Delete`, `Search`, `GetMinValue`, `GetMaxValue`, `IsEmpty`, `BFS`, `PreOrder_DFS`, `InOrder_DFS`, `PostOrder_DFS`

```cpp
AVLTree avl;
for (int x : {10, 20, 30, 40, 50, 25})
    avl.Insert(x);   // rotations keep the tree balanced
avl.BFS();           // 30 20 40 10 25 50
```

---

## ⚙️ Algorithms

### Sorting Algorithms
**File:** `SortAlgrothim.cpp`

| Algorithm | Function | Idea | Best | Average | Worst | Space |
|---|---|---|---|---|---|---|
| Selection Sort | `SelectionSort(arr, n)` | Repeatedly select the minimum and swap it forward | O(n²) | O(n²) | O(n²) | O(1) |
| Bubble Sort | `BubbleSort(arr, n)` | Swap adjacent pairs; **stops early** when no swaps occur | O(n) | O(n²) | O(n²) | O(1) |
| Insertion Sort | `InsertionSort(arr, n)` | Shift each element left into its sorted place | O(n) | O(n²) | O(n²) | O(1) |
| Merge Sort | `Div(arr, l, r)` + `Merge(...)` | Divide in halves, sort, merge | O(n log n) | O(n log n) | O(n log n) | O(n) |
| Quick Sort | `Partition(arr, l, r)` + `Sort(...)` | Place a pivot in its final position, recurse on each side | O(n log n) | O(n log n) | O(n²) | O(log n) |

```cpp
int arr[] = {5, 2, 9, 1, 6};
int n = 5;
Div(arr, 0, n - 1);        // Merge Sort
// Partition(arr, 0, n - 1); // Quick Sort
Print(arr, n);             // 1 2 5 6 9
```

### Searching Algorithms
**File:** `SearchAlgrothim.cpp`

| Algorithm | Function | Requirement | Complexity |
|---|---|---|---|
| Linear Search | `LinearSearch(arr, n, item)` | none | O(n) |
| Binary Search | `BinarySearch(arr, n, item)` | array must be **sorted** | O(log n) |

Both return the index of the item, or `-1` if it isn't found.

### Recursion Problems
**File:** `Recursion.cpp`

| Function | What it does |
|---|---|
| `GetSumFrom0ToN(n)` / `GetSum(n)` | 1 + 2 + … + n |
| `GetPower(x, y)` | xʸ |
| `Product(x, y)` | x × y using only addition (swaps so the smaller number is the loop count) |
| `GetSumOfDigit(n)` | Sum of the digits of n |
| `ShowDigitOfNum(n)` | Prints each digit in order |
| `GetReversedNum(n)` | Prints the number reversed |
| `Fibonacci(n)` | Prints the first n Fibonacci numbers |
| `GetFibonacciAtPos(n)` | Returns the n-th Fibonacci number |

---

## 🧩 Problems Solved with Stacks
**File:** `ProblemsOnStack.cpp`

| Problem | Function | Example |
|---|---|---|
| Balanced brackets `() [] {}` | `IsBalancedParathness(exp)` | `"{[()]}"` → `true`, `"([)]"` → `false` |
| Infix → Postfix | `ConvertFromInfixToPostFix(exp)` | `a+b*c` → `abc*+` |
| Infix → Prefix | `ConvertFromInfixToPrefix(exp)` | `a+b*c` → `+a*bc` |
| Evaluate Postfix | `EvaluationPostFix(exp)` | `"23*4+"` → `10` |
| Evaluate Prefix | `EvaluatePreFix(exp)` | `"+*234"` → `10` |
| Decimal → Binary | `ConvertFromDecimalToBinary(num)` | `10` → `1010` |

Operator precedence used: `^` (3) > `*` `/` (2) > `+` `-` (1). Division by zero is detected and reported.

> Expression evaluation works with **single-digit operands** (`0`–`9`).

---

## 📝 Midterm Revision
**File:** `RevsionToMidTerm.cpp`

A self-contained revision of the first half of the course, rewritten from memory:
- Array-based **Stack** and circular **Queue** (kept as commented reference code)
- A full **LinkedList**: `InsertFirst`, `InsertLast`, `InsertAtPosition`, `InsertBeforeItem`, `DeleteFirst`, `DeleteLast`, `DeleteAtAnyPos`, `SearchForElement`, `Reverse`, `Count`
- Signed **Decimal → Binary** conversion (`ConvertDecimalToBinary`)
- Infix → Postfix / Prefix, **balanced brackets**, and **postfix evaluation**

---

## ⏱ Complexity Cheat Sheet

| Structure | Access | Search | Insert | Delete |
|---|---|---|---|---|
| Stack (array / linked) | O(n) | O(n) | O(1) push | O(1) pop |
| Queue (circular / linked) | O(n) | O(n) | O(1) enqueue | O(1) dequeue |
| Dynamic Array | O(1) | O(n) | O(n) (O(1) at end) | O(n) |
| Singly Linked List | O(n) | O(n) | O(1) head/tail · O(n) middle | O(1) head · O(n) tail |
| Doubly Linked List | O(n) | O(n) | O(1) head/tail · O(n) middle | O(1) head/tail · O(n) middle |
| BST | — | O(h) | O(h) | O(h) |
| AVL Tree | — | O(log n) | O(log n)* | O(log n)* |

*h = tree height (log n when balanced, n in the worst case).*
\* *Tree height stays O(log n). This implementation recalculates heights recursively instead of storing them in each node, which keeps the code simple but adds extra work per operation.*

---

## 🚀 Getting Started

### Prerequisites
- A C++ compiler: **MSVC** (Visual Studio), **g++** (MinGW / GCC) or **clang++**
- *Optional:* **Visual Studio Community** with the "Desktop development with C++" workload

### Option 1: Visual Studio (recommended)
1. Clone the repository
   ```bash
   git clone https://github.com/omargomah/DataStructureAndAlgrothimWithCpp.git
   ```
2. Open `DataStructure/DataStructure.sln`
3. Write your test code in `main()` inside `DataStructure.cpp`
4. Press **Ctrl + F5** to build and run

### Option 2: Command line (g++)
Each `.cpp` file contains the implementation only (no `main`). To try one, include it in a small driver file:

```cpp
// test.cpp  (place it next to the source files)
#include "SortAlgrothim.cpp"

int main() {
    int arr[] = {7, 3, 9, 1, 4};
    InsertionSort(arr, 5);
    Print(arr, 5);   // 1 3 4 7 9
}
```

```bash
cd DataStructure/DataStructure
g++ -std=c++17 test.cpp -o test
./test
```

> ⚠️ Include **one structure file per driver**. Several files define classes with the same names (e.g. `Stack` and `Node`), so including them together causes redefinition errors.

---

## 🗓 Learning Timeline

| Date | Milestone |
|---|---|
| Feb 8, 2026 | 🎬 First commit · Stack with array & linked nodes · Balanced brackets & Infix → Postfix |
| Feb 13, 2026 | Queue with circular array & linked list · moved to Visual Studio Community |
| Feb 16, 2026 | Dynamic Array |
| Feb 20, 2026 | Singly & Doubly Linked Lists |
| Feb 24, 2026 | Fixed Infix → Postfix · Postfix evaluation · Decimal → Binary · **Trees begin** (insert, BFS & DFS) |
| Mar 25, 2026 | 📝 Midterm revision |
| Apr 2, 2026 | BST completed · first recursion problems |
| Apr 10, 2026 | More recursion · Selection, Bubble & Insertion Sort |
| Apr 12, 2026 | Merge Sort & Quick Sort |
| Apr 19, 2026 | BST revision · Linear & Binary Search |
| Apr 23, 2026 | 🌳 AVL Tree |

---

## 🛣 Roadmap
- [ ] Heap / Priority Queue & Heap Sort
- [ ] Hash Table
- [ ] Graphs (BFS, DFS, Dijkstra)
- [ ] Separate `.h` / `.cpp` files and add unit tests

---

## 🤝 Contributing
This is a personal learning repo, but suggestions are welcome. Open an issue or a pull request if you spot a bug or have a cleaner approach.

---

## 👤 Author

**Omar Gomaa**
GitHub: [@omargomah](https://github.com/omargomah)

⭐ If this repository helped you study data structures, consider giving it a star!
