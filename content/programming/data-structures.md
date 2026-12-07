---
title: Data Structures
date: '2026-12-07'
description: Choose appropriate lists, dictionaries, sets, and other structures.
---

*Category: [[programming/index|Programming]]*

A data structure is a way to arrange information so a program can access, update, or search it effectively. Choosing a structure is not only a coding decision. It also determines which operations are convenient and how a program behaves as the amount of information grows.

## Common Python structures

| Structure | Useful for | Example |
|---|---|---|
| List | Ordered, changeable collection | Shopping items |
| Tuple | Fixed sequence of values | Coordinates |
| Dictionary | Looking up values by unique keys | Product IDs |
| Set | Unique items and membership checks | Completed courses |

A stack processes the newest item first, like an undo history. A queue processes the earliest item first, like requests waiting for service. Python lists can model a stack, while a deque is suitable for efficient queue operations.

## Practical example

```python
inventory = {"keyboard": 4, "mouse": 7}
inventory["mouse"] -= 1

if "mouse" in inventory:
    print(inventory["mouse"])  # 6
```

A dictionary fits this situation because each product name maps to its current quantity. A list of pairs could also work, but the program would need to search for the matching name before changing the quantity.

## Choosing a structure

Ask three questions: Does the order matter? Can items repeat? What operation happens most often? A set is useful for checking whether a course has already been completed, while a list preserves the order in which courses were taken. A dictionary can associate each course with its grade.

The structure should match the meaning of the information rather than simply the developer's preference. This is also important in [[artificial-intelligence/machine-learning|Machine Learning]], where datasets must be organized consistently before training. Learn how to operate on these collections in [[programming/algorithms|Algorithms]].

## Related Topics

- [[programming/python-fundamentals|Python Fundamentals]]
- [[web-development/frontend-backend|Frontend and Backend Development]]

## Sources

- [Python Software Foundation. Data Structures](https://docs.python.org/3/tutorial/datastructures.html)
- [Harvard University. CS50x: Week 3, Algorithms](https://cs50.harvard.edu/x/weeks/3/)

See the [[references|References]] page for the full source index.
