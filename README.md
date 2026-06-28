# LeetCode 155 - Min Stack

## Problem

Design a stack that supports the following operations in **O(1)** time:

* `push(val)`
* `pop()`
* `top()`
* `getMin()`

The `getMin()` function should always return the minimum element currently present in the stack.

---

## Example

```python
MinStack()

push(-2)
push(0)
push(-3)

getMin()   # -3

pop()

top()      # 0

getMin()   # -2
```

---

## Pattern Used

* Stack
* Data Structure Design

---

## Intuition

Using only one stack, finding the minimum requires scanning every element, which takes **O(n)** time.

To achieve **O(1)** time for all operations, use **two stacks**:

1. **Main Stack**

   * Stores all elements.

2. **Minimum Stack**

   * Stores the minimum value at each level of the main stack.

Whenever a new value is pushed, compare it with the current minimum and store the smaller value in the minimum stack.

---

## Approach

1. Create two stacks:

   * `stack`
   * `min_stack`
2. For every `push(val)`:

   * Push `val` into `stack`.
   * Push the smaller value between `val` and the current minimum into `min_stack`.
3. For `pop()`:

   * Remove the top element from both stacks.
4. For `top()`:

   * Return the top element of `stack`.
5. For `getMin()`:

   * Return the top element of `min_stack`.

---

## Python Solution

```python
class MinStack(object):

    def __init__(self):
        self.stack = []
        self.min_stack = []

    def push(self, val):
        self.stack.append(val)

        if not self.min_stack:
            self.min_stack.append(val)
        else:
            self.min_stack.append(min(val, self.min_stack[-1]))

    def pop(self):
        self.stack.pop()
        self.min_stack.pop()

    def top(self):
        return self.stack[-1]

    def getMin(self):
        return self.min_stack[-1]
```

---

## Dry Run

Operations:

```python
push(5)
push(2)
push(7)
push(1)
```

| Stack      | Min Stack  |
| ---------- | ---------- |
| 5          | 5          |
| 5, 2       | 5, 2       |
| 5, 2, 7    | 5, 2, 2    |
| 5, 2, 7, 1 | 5, 2, 2, 1 |

After:

```python
pop()
```

| Stack   | Min Stack |
| ------- | --------- |
| 5, 2, 7 | 5, 2, 2   |

Current minimum:

```python
getMin()  # 2
```

---

## Time Complexity

| Operation | Complexity |
| --------- | ---------- |
| push()    | **O(1)**   |
| pop()     | **O(1)**   |
| top()     | **O(1)**   |
| getMin()  | **O(1)**   |

---

## Space Complexity

* **O(n)**

Two stacks are maintained, each storing up to `n` elements.

---

## What I Learned

* How to design a custom data structure.
* Why using two stacks makes `getMin()` efficient.
* How to maintain the minimum element after every push and pop.
* How to achieve **O(1)** time complexity for all stack operations.
* The importance of choosing the right data structure for efficient algorithms.
