---
title: Python Fundamentals
date: '2026-12-07'
description: Learn variables, conditions, loops, and functions through a small working
  example.
---

*Category: [[programming/index|Programming]]*

Python is a general-purpose programming language used for automation, data analysis, web applications, and artificial intelligence. Its readable syntax makes it a useful starting point for learning how to turn a problem into instructions. A Python program processes input, performs operations, and produces output.

## Building blocks

| Concept | Purpose | Example |
|---|---|---|
| Variable | Store a value | `score = 85` |
| Conditional | Choose an action | `if score >= 70:` |
| Loop | Repeat a task | `for score in scores:` |
| Function | Reuse a task | `def average(scores):` |

Indentation defines which statements belong together. A function can accept arguments and return a result, making it easier to divide a large problem into smaller pieces.

## Practical example

Suppose a student wants to calculate an average across three assignments.

```python
def average(scores):
    if not scores:
        return None
    return sum(scores) / len(scores)

grades = [80, 90, 85]
result = average(grades)
print(result)  # 85.0
```

The list stores the grades, the conditional handles an empty list, and the function performs the calculation. The example is small enough to test with several inputs. Try changing the grades and passing an empty list to see how the result changes.

## Developing good habits

Use descriptive variable names and write functions that solve one clear task. Test normal inputs and unusual cases instead of assuming the first successful run proves the program works. When a mistake occurs, read the error message and inspect the values involved.

Python skills connect directly to [[programming/data-structures|Data Structures]] and [[artificial-intelligence/machine-learning|Machine Learning]], where programs must organize and process information before producing useful results.

## Related Topics

- [[programming/object-oriented-programming|Object-Oriented Programming]]
- [[software-tools/visual-studio-code|Visual Studio Code]]

## Sources

- [Python Software Foundation. The Python Tutorial](https://docs.python.org/3/tutorial/index.html)
- [Python Software Foundation. More Control Flow Tools](https://docs.python.org/3/tutorial/controlflow.html)

See the [[references|References]] page for the full source index.
