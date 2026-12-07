---
title: Algorithms
date: '2026-12-07'
description: Compare search methods, sorting, and basic efficiency.
---

*Category: [[programming/index|Programming]]*

An algorithm is a defined sequence of operations for solving a problem. A useful algorithm has clear inputs, steps that can be followed, and an expected output. Different algorithms can solve the same problem while using different amounts of time or memory.

## Searching and sorting

Imagine looking for a name in a list of student records. Linear search examines one entry at a time. Binary search repeatedly divides a sorted collection in half until it finds the desired value or confirms it is absent.

| Method | Worst-case time | Requirement |
|---|---|---|
| Linear search | O(n) | No sorting required |
| Binary search | O(log n) | Sorted, efficiently indexed data |
| Merge sort | O(n log n) | Additional working space in typical implementations |

Big O describes how resource use grows as the input grows. It does not predict the exact number of seconds a program takes.

## Practical example

```python
def find(items, target):
    for index, item in enumerate(items):
        if item == target:
            return index
    return -1

print(find(["AI", "Web", "Security"], "Web"))  # 1
```

The algorithm checks each item in sequence and returns its index. If the target is missing, it returns -1. Test it with an empty collection, a missing target, and a target at the end.

## Making tradeoffs

Binary search is useful when the same sorted collection is searched many times. If the collection is small or changes constantly, sorting it just for one search might add unnecessary work. Think about the full workflow rather than choosing the algorithm with the best theoretical bound in isolation.

Understanding algorithms makes [[programming/data-structures|Data Structures]] more useful and prepares students for [[career-development/technical-interview-preparation|Technical Interview Preparation]].

## Related Topics

- [[programming/python-fundamentals|Python Fundamentals]]
- [[artificial-intelligence/machine-learning|Machine Learning]]

## Sources

- [Harvard University. CS50x: Week 3, Algorithms](https://cs50.harvard.edu/x/weeks/3/)

See the [[references|References]] page for the full source index.
