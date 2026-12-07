---
title: CSS and Responsive Design
date: '2026-12-07'
description: Create layouts that adapt to screen sizes and preserve readability.
---

*Category: [[web-development/index|Web Development]]*

Cascading Style Sheets (CSS) control the visual presentation of a document. Styles can change colors, font sizes, spacing, alignment, and layout without rewriting the underlying HTML. The cascade determines which rules apply when multiple declarations target the same element.

## Designing for different devices

A responsive layout adjusts to the space available rather than assuming every screen has the same dimensions. A page that looks good on a desktop may need different spacing or a different number of columns on a phone.

- Flexbox helps arrange items along a row or column.
- Grid helps coordinate rows and columns in a structured layout.
- Flexible lengths and media queries allow content to adapt.
- Consistent typography and sufficient contrast improve readability.

## Practical example

```css
.cards {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1rem;
}
@media (min-width: 700px) {
  .cards {
    grid-template-columns: repeat(3, 1fr);
  }
}
```

This layout starts with one column for smaller displays. When the viewport provides at least 700 pixels of width, it switches to three equal columns. The gap helps separate the cards without adding complicated margins.

## Testing visual decisions

Resize the browser and check the page with a keyboard. Confirm that text does not overlap, essential controls stay visible, and headings remain readable. Do not rely on color alone for status information. For instance, an error message should include text explaining the issue rather than using only a red outline.

Responsive design builds on [[web-development/html-fundamentals|HTML Fundamentals]]. It also demonstrates a practical skill to showcase in [[career-development/building-a-technical-portfolio|Building a Technical Portfolio]], where a project should be usable on both mobile and desktop.

## Related Topics

- [[web-development/javascript|JavaScript]]
- [[web-development/frontend-backend|Frontend and Backend Development]]

## Sources

- [MDN Web Docs. Responsive Web Design](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Responsive_Design)
- [MDN Web Docs. Structuring Content with HTML](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content)

See the [[references|References]] page for the full source index.
