---
title: Object-Oriented Programming
date: '2026-12-07'
description: Model data and behavior with classes, instances, and methods.
---

*Category: [[programming/index|Programming]]*

Object-oriented programming (OOP) organizes software around objects. An object combines state, such as the name of a task, with behavior, such as marking that task complete. A class describes how objects of the same kind are constructed. Each instance has its own state.

## Main concepts

- **Encapsulation:** group related state and operations behind a clear interface.
- **Abstraction:** expose what a caller needs without requiring knowledge of every internal detail.
- **Inheritance:** derive a specialized class from an existing one when they share a meaningful relationship.
- **Polymorphism:** allow different objects to respond to the same operation in appropriate ways.

Composition, which builds objects from smaller collaborating objects, is often simpler than a deep chain of inherited classes.

## Practical example

```python
class Task:
    def __init__(self, title):
        self.title = title
        self.completed = False

    def complete(self):
        self.completed = True

task = Task("Study Python")
task.complete()
print(task.completed)  # True
```

The class defines the structure of a task. Calling the constructor creates a particular task, and calling its method changes that object's state. A second task would have its own completion status.

## When should you use objects?

A task manager with descriptions, due dates, and completion rules is a good fit for objects because those values and actions belong together. A simple calculation may only need a function. Creating classes unnecessarily can make software harder to understand.

Start by identifying the concepts in the problem and deciding which behaviors should belong to each concept. Then test the public methods to confirm they produce the expected changes. This builds on [[programming/python-fundamentals|Python Fundamentals]] and supports organized code during the [[software-tools/software-development-life-cycle|Software Development Life Cycle]].

## Related Topics

- [[programming/data-structures|Data Structures]]
- [[career-development/technical-interview-preparation|Technical Interview Preparation]]

## Sources

- [Python Software Foundation. The Python Tutorial](https://docs.python.org/3/tutorial/index.html)

See the [[references|References]] page for the full source index.
