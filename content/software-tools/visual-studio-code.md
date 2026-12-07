---
title: Visual Studio Code
date: '2026-12-07'
description: Use a code editor, terminal, extensions, and debugging tools effectively.
---

*Category: [[software-tools/index|Software Tools]]*

Visual Studio Code is a code editor that supports many programming languages. It combines a file explorer, editor, integrated terminal, source control interface, and debugging tools. Developers can install extensions to support languages and specific workflows.

## A useful workspace

| Feature | Why it matters |
|---|---|
| File Explorer | Organize and open project files |
| Integrated terminal | Run programs and commands |
| IntelliSense | Suggest available code and show information |
| Debugger | Pause execution and inspect program state |

An extension is not always required for basic editing. Install tools relevant to your language and verify their publisher before granting access to your workspace.

## Practical debugging example

```python
prices = [12, 8, 10]
total = 0
for price in prices:
    total += price
print(total)  # 30
```

Set a breakpoint on the line that updates the total and launch a Python debugging session using the appropriate extension. When the program pauses, inspect the values of price and total. Step through the loop to understand how the state changes after each iteration.

If the result is incorrect, comparing actual values with expected values helps isolate the cause. This is often more efficient than randomly rewriting code.

## Building an effective workflow

Open only the project folder you intend to edit. Save changes before running tests and check which interpreter or runtime is selected. Use the source control panel to review modifications before committing. Debugging and source control solve different problems: debugging explains program behavior, while version control records changes over time.

The editor is especially useful when practicing [[programming/python-fundamentals|Python Fundamentals]] and working with [[software-tools/git-and-github|Git and GitHub]].

## Related Topics

- [[web-development/javascript|JavaScript]]
- [[software-tools/software-development-life-cycle|Software Development Life Cycle]]

## Sources

- [Microsoft. Visual Studio Code Documentation](https://code.visualstudio.com/docs)
- [Microsoft. Quickstart: Debug Your First Application](https://code.visualstudio.com/docs/debugtest/quickstart)

See the [[references|References]] page for the full source index.
