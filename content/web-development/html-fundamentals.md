---
title: HTML Fundamentals
date: '2026-12-07'
description: Structure accessible web pages with semantic elements.
---

*Category: [[web-development/index|Web Development]]*

HTML (HyperText Markup Language) describes the structure and meaning of content in a web browser. It uses elements to identify headings, paragraphs, images, forms, and links. A browser interprets this markup to build a document that users can read and interact with.

## Elements and semantics

| Element | Role |
|---|---|
| `<h1>` | Main page heading |
| `<nav>` | Navigation links |
| `<main>` | Primary content |
| `<a>` | Link to another resource |
| `<button>` | User-triggered action |

Semantic elements explain the purpose of content instead of merely controlling appearance. They improve navigation for people using assistive technology and help maintain a predictable page structure.

## Practical example

```html
<main>
  <h1>My Study Guide</h1>
  <p>Explore the topics below.</p>
  <nav aria-label="Topics">
    <ul>
      <li><a href="python.html">Python</a></li>
      <li><a href="security.html">Security</a></li>
    </ul>
  </nav>
</main>
```

This example creates a heading, a description, and a list of navigation links. The filenames illustrate how links would work in a standalone website. When making a real page, create the destination files before testing the links.

## Accessibility and organization

Use meaningful link text rather than generic labels such as "click here." Add descriptive alternative text to meaningful images, and use headings in a logical sequence. Every form input should have an associated label. These practices make the content understandable even without a particular visual design.

HTML establishes the structure; [[web-development/css-responsive-design|CSS and Responsive Design]] determines its appearance, while [[web-development/javascript|JavaScript]] adds behavior. Learning the distinction makes it easier to diagnose problems without changing unrelated parts of a website.

## Related Topics

- [[web-development/frontend-backend|Frontend and Backend Development]]
- [[software-tools/obsidian|Obsidian]]

## Sources

- [MDN Web Docs. Structuring Content with HTML](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content)

See the [[references|References]] page for the full source index.
