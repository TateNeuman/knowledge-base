---
title: Obsidian
date: '2026-12-07'
description: Build a connected knowledge base using Markdown, metadata, and wikilinks.
---

*Category: [[software-tools/index|Software Tools]]*

Obsidian is a note-taking application that works with local Markdown files organized in a vault. A vault is a folder of notes and attachments. The application makes it possible to describe documents with properties, connect related notes, and visualize relationships.

## Organizing resources

Folders are useful for establishing primary categories. Properties record consistent descriptive information, and internal links connect resources that share a meaningful relationship. These approaches work together. A note about machine learning can belong to the AI folder while also linking to programming concepts.

For a knowledge base generated from a repository, open the content folder as the vault rather than the complete repository. Project configuration files should remain outside the note structure.

## Example note

```markdown
---
title: Study Guide
date: 2026-12-07
---

## Topics

- [[programming/index|Programming]]
- [[artificial-intelligence/index|AI]]
```

The title and date are metadata. The heading introduces a section, and the links use a file path followed by an alternate display label. Explicit folder paths help distinguish category notes that share the filename index.

## Navigation and maintenance

A graph view shows how notes connect, but a usable website still needs clear navigation in the text. Category landing pages can organize articles, while related-topic links support exploration across categories. Periodically check whether each note is reachable, whether links point to existing files, and whether titles describe their subjects accurately.

A note should be useful on its own and as part of the wider system. This approach is demonstrated by the [[org-system-analysis|Organizing System Analysis]] and complements [[software-tools/git-and-github|Git and GitHub]], which tracks changes as the knowledge base grows.

## Related Topics

- [[web-development/html-fundamentals|HTML Fundamentals]]
- [[artificial-intelligence/ai-tools|AI Tools]]

## Sources

- [Obsidian. Internal Links](https://obsidian.md/help/Linking%20notes%20and%20files/Internal%20links)
- [Obsidian. Properties](https://obsidian.md/help/properties)

See the [[references|References]] page for the full source index.
