---
title: "Markdown Support Test"
author: "Test author"
description: "A renderer compatibility test"
tags: [markdown, test, media]
published: false
---

# Markdown Support Test

This document tests CommonMark, GitHub Flavored Markdown (GFM), and optional Markdown extensions. Unsupported extensions may intentionally appear as raw text. Compare the rendered page with the source.

## 1. Headings

# Heading level 1
## Heading level 2
### Heading level 3
#### Heading level 4
##### Heading level 5
###### Heading level 6

Setext level 1
==============

Setext level 2
--------------

## 2. Paragraphs and line breaks

This is a normal paragraph. Lorem ipsum dolor sit amet, consectetur adipiscing elit. The text should wrap naturally at the available width.

This is a second paragraph.

This line ends with two spaces.  
This line should follow a hard line break.

This line ends with a backslash.\
This is another hard line break.

This is a soft line
break within one paragraph.

## 3. Text formatting

- *Italic using asterisks*
- _Italic using underscores_
- **Bold using asterisks**
- __Bold using underscores__
- ***Bold and italic***
- **Bold with _nested italic_**
- ~~Strikethrough~~
- `inline code`
- <u>HTML underline</u>
- <mark>HTML highlighted text</mark>
- ==Extension highlight==
- H<sub>2</sub>O and x<sup>2</sup>
- H~2~O and x^2^ (extension syntax)
- :smile: :rocket: :white_check_mark: (emoji shortcodes)
- Unicode: 😀 🔥 🌍 ❤️ ✅ — café, português, Ελληνικά, 日本語, العربية

## 4. Horizontal rules

---

***

___

## 5. Lists

### Unordered list

- First item
- Second item
  - Nested item
    - Deeply nested item
  - Another nested item
- Last item

* Asterisk bullet

+ Plus bullet

### Ordered list

1. First item
2. Second item
   1. Nested first item
   2. Nested second item
3. Third item

7. This list starts at seven.
8. This list continues at eight.

### Task list (GFM)

- [x] Completed task
- [ ] Incomplete task
- [ ] Parent task
  - [x] Completed subtask
  - [ ] Incomplete subtask

### Definition list (extension)

Markdown
: A lightweight markup language.

Renderer
: Software that transforms Markdown into a displayed document.

## 6. Blockquotes

> This is a blockquote.
>
> It contains multiple paragraphs.
>
> > This is a nested quotation.
>
> - A list inside a quote
> - **Bold text** inside a quote

> [!NOTE]
> GitHub-style informational alert.

> [!TIP]
> GitHub-style tip.

> [!IMPORTANT]
> GitHub-style important alert.

> [!WARNING]
> GitHub-style warning.

> [!CAUTION]
> GitHub-style caution.

## 7. Links and navigation

- [External hyperlink](https://example.com)
- [Link with a title](https://example.com "Example website")
- <https://example.com>
- https://example.com (GFM automatic URL link)
- <test@example.com>
- [Email link](mailto:test@example.com)
- [Reference-style link][example-ref]
- [Shortcut reference]
- [Jump to the tables section](#8-tables)
- [Link to heading level 3](#heading-level-3)
- [Relative link to this Markdown file](./markdown-support-test.md)
- [Relative attachment link](./markdown-test-assets/test-audio.wav)
- [Relative folder link](./markdown-test-assets/)
- [Download local audio using HTML](./markdown-test-assets/test-audio.wav "WAV attachment")
- <a href="./markdown-test-assets/test-audio.wav" download>HTML download attribute</a>

[example-ref]: https://example.com "Reference link title"
[Shortcut reference]: https://example.com

## 8. Tables

| Name | Type | Status |
| --- | --- | --- |
| Markdown | Text | ✅ |
| Image | PNG | ✅ |
| Audio | WAV | ✅ |
| File link | Attachment | ✅ |

| Left aligned | Center aligned | Right aligned |
| :--- | :---: | ---: |
| Alpha | Beta | 100 |
| **Bold** | *Italic* | 2,500 |
| [Link](https://example.com) | `code` | 0.95 |
| Escaped \| pipe | ~~Deleted~~ | -42 |

| Empty cell | Long text | Multiline HTML |
| --- | --- | --- |
| | This intentionally long cell tests layout, wrapping and horizontal overflow on narrow screens. | Line one<br>Line two |

## 9. Images

### Standard Markdown remote image

![Remote placeholder image](https://placehold.co/600x200/png?text=Markdown+Image "Remote image title")

### Reference-style image

![Reference image][image-ref]

[image-ref]: https://placehold.co/320x120/png?text=Reference+Image "Reference-style image"

### Clickable image

[![Clickable image](https://placehold.co/200x80/png?text=Click+Me)](https://example.com)

### Embedded image (no network required if data URLs are allowed)

The following original PNG should display four colored bands.

![Embedded test pattern](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAFAAAAAYCAIAAADieO37AAAASUlEQVR4nO3PIREAIRAAQDyWCuSgCYZeLz8DnbDg6XAGszNbYFMdK6zMP+x8OWy3HpaEhYWFhYWFhYWFhYWFhYWFhYWFhYVfhi8b/2Ym3RFz4QAAAABJRU5ErkJggg==)

### HTML image with size and alternative text

<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAFAAAAAYCAIAAADieO37AAAASUlEQVR4nO3PIREAIRAAQDyWCuSgCYZeLz8DnbDg6XAGszNbYFMdK6zMP+x8OWy3HpaEhYWFhYWFhYWFhYWFhYWFhYWFhYVfhi8b/2Ym3RFz4QAAAABJRU5ErkJggg==" alt="Four colored bands" width="160" height="48" title="Resized embedded PNG">

### Missing image fallback

![Missing image alt text](./markdown-test-assets/intentionally-missing.png)

## 10. Audio and file attachments

### Local audio link

[Open test-audio.wav](./markdown-test-assets/test-audio.wav)

### HTML5 audio player

<audio controls preload="metadata">
  <source src="./markdown-test-assets/test-audio.wav" type="audio/wav">
  Your browser or Markdown renderer does not support embedded audio.
</audio>

The WAV file contains a short original three-tone sequence and is included in the companion folder. Native Markdown does not define an audio-player syntax; the HTML element tests whether the renderer supports it.

### Attachment with query/fragment

[Audio with media fragment](./markdown-test-assets/test-audio.wav#t=0,1)

## 11. Code

Inline examples: `const value = 42;`, `<div>`, and `` a literal ` backtick ``.

### Fenced JavaScript

```javascript
const items = ["Markdown", "HTML", "CSS"];

for (const item of items) {
  console.log(`Testing: ${item}`);
}
```

### Fenced Python

```python
def greet(name: str) -> str:
    return f"Hello, {name}!"

print(greet("world"))
```

### Fenced HTML

```html
<section class="example">
  <h2>Example</h2>
  <p>HTML should appear as code, not execute.</p>
</section>
```

### Fenced CSS

```css
.example {
  display: grid;
  color: #2563eb;
  padding: 1rem;
}
```

### Fenced JSON

```json
{
  "enabled": true,
  "count": 3,
  "items": ["one", "two", "three"]
}
```

### Fenced shell

```bash
printf '%s\n' "Markdown test"
ls -la
```

### Fenced SQL

```sql
SELECT name, status
FROM test_items
WHERE enabled = TRUE;
```

### Diff highlighting

```diff
- old value
+ new value
  unchanged
```

### Fenced code without a language

```
Plain text
    Indented line
# This is not a heading.
**This is not bold.**
```

### Tilde fence

~~~
Alternative code fence delimiter.
~~~

### Indented code block

    Line one
    Line two
        Extra indentation

### Long line / horizontal scrolling

```text
This line is intentionally extremely long to test whether a code block scrolls horizontally instead of breaking the surrounding document layout or overflowing its container on a narrower viewport.
```

## 12. Mathematics (optional extension)

Inline equation: $E = mc^2$.

Display equation:

$$
\sum_{k=1}^{n} k = \frac{n(n+1)}{2}
$$

Alternative delimiters:

\(a^2 + b^2 = c^2\)

\[
\begin{bmatrix}
1 & 2 \\
3 & 4
\end{bmatrix}
\]

## 13. Diagrams (optional Mermaid extension)

```mermaid
flowchart TD
    A[Markdown source] --> B{Renderer}
    B --> C[Formatted content]
    B --> D[Raw fallback]
```

```mermaid
sequenceDiagram
    participant U as User
    participant R as Renderer
    U->>R: Open Markdown
    R-->>U: Display content
```

## 14. Footnotes (extension)

This sentence includes a footnote.[^test]

A second sentence includes a longer footnote.[^long]

[^test]: This is the first footnote.
[^long]: This footnote has multiple paragraphs.

    Here is the second paragraph with **formatting**.

## 15. Raw HTML support

<div>
  <p>This paragraph is inside an HTML div.</p>
  <strong>HTML bold</strong>, <em>HTML italic</em>, <del>HTML deletion</del>.
</div>

<details>
  <summary>Expandable content — click to open</summary>

  **Markdown inside the expandable section.**

  - First item
  - Second item

</details>

<kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>P</kbd>

Progress: <progress value="70" max="100">70%</progress>

<blockquote>Raw HTML blockquote.</blockquote>

<abbr title="HyperText Markup Language">HTML</abbr>

<figure>
  <img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAFAAAAAYCAIAAADieO37AAAASUlEQVR4nO3PIREAIRAAQDyWCuSgCYZeLz8DnbDg6XAGszNbYFMdK6zMP+x8OWy3HpaEhYWFhYWFhYWFhYWFhYWFhYWFhYVfhi8b/2Ym3RFz4QAAAABJRU5ErkJggg==" alt="Embedded test pattern" width="120">
  <figcaption>HTML image caption.</figcaption>
</figure>

## 16. Escaped characters and HTML entities

\*not italic\*  
\**not bold\**  
\# not a heading  
\> not a blockquote  
\[not a link\](example.com)  
\- not a list  
\!\[not an image\](image.png)

Entities: &amp; &lt; &gt; &quot; &apos; &copy; &nbsp; &#169; &#x1F600;

Literal special characters in code: `* _ # ~ | < > [ ] { } ! \`.

<!-- This hidden HTML comment should not appear in the rendered output. -->

## 17. Extended syntax tests

### Custom heading ID (extension)

### Custom anchor {#custom-anchor}

[Jump to custom anchor](#custom-anchor)

### Abbreviation definition (extension)

*[HTML]: HyperText Markup Language

HTML is used to structure webpages.

### Admonition (extension)

!!! note "Example admonition"
    This syntax is supported by some Markdown renderers.

### Container directive (extension)

::: warning
This tests a custom Markdown container.
:::

### Table of contents markers (extension)

[TOC]

[[toc]]

### Wiki link (extension)

[[Another Page]]

## 18. Renderer stress cases

> A quote containing a list and a code sample:
>
> 1. First item
> 2. Second item
>
> ```text
> quoted code
> ```

- A list containing multiple paragraphs.

  The second paragraph stays inside the same item.

  ```text
  Code nested within a list.
  ```

- A second item with **bold _italic_** and [a link](https://example.com).

Text with averyveryveryveryveryveryveryveryveryveryveryveryveryveryveryveryverylongunbrokenword to test wrapping.

Mixed languages: English | Português | Español | Русский | 中文 | 日本語 | العربية | עברית

## 19. Test summary

- [ ] All six heading sizes render.
- [ ] Both heading styles render.
- [ ] Formatting, lists, and quotations work.
- [ ] Links and internal anchors work.
- [ ] Tables and task lists render.
- [ ] Remote and embedded images display when permitted.
- [ ] Relative attachment link resolves.
- [ ] Audio player loads and plays the local WAV when permitted.
- [ ] Code highlighting works.
- [ ] Math, Mermaid, footnotes, and other optional extensions work when enabled.
- [ ] HTML elements are rendered or safely sanitized.
- [ ] Missing image fallback and long-content overflow behave correctly.

---

**End of Markdown support test.**
