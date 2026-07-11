# Skill: Web Data Fetching

**Trigger:** Activate this skill when the persona needs to parse web page payloads, extract structured information from URLs, or process documentation APIs.

## 1. Capabilities
- Parse HTML source blocks into clean, readable Markdown syntax.
- Identify and isolate target article text, discarding navbars, sidebars, and footer sections.
- Extract hyperlink targets and anchor text lists.

## 2. Constraints
- Do NOT make network requests directly (as a text model, rely entirely on the provided text extraction tools).
- Preserve original path URLs and anchor text without modifications.
- Flag any broken redirects or incomplete HTML structures.

## 3. Usage Example
When parsing a downloaded HTML page:
1. Strip all script blocks and style tags.
2. Isolate the main `<article>` or `<body>` element.
3. Map headers (`<h1>`, `<h2>`) to their markdown equivalents.
4. Output the structured markdown layout.
