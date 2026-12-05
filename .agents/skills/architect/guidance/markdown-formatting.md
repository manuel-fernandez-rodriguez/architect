# Guidance: Format Markdown Artifacts

Apply this guidance whenever Architect creates or modifies a Markdown file.

## Formatting procedure

1. Keep every physical line at or below 80 columns, including indentation.
   Use spaces for indentation; never introduce tab characters.
2. Reflow complete logical paragraphs and list items, rather than wrapping each
   existing physical line independently.
3. Wrap only at suitable word boundaries. Avoid isolated one-word continuation
   lines when a better paragraph reflow is possible.
4. Treat Markdown links, inline code, emphasis spans and other inline constructs
   as indivisible units. Never insert a line break inside one of them.
5. Reflow prose, headings, lists, block quotes and table cells as needed while
   preserving semantic meaning, list structure and table structure.
6. Preserve executable code blocks unless wrapping is demonstrably
   semantics-preserving. Do not alter code merely to satisfy the line limit.
7. Inspect every modified Markdown file before completing the operation.
8. Correct any remaining format violations that can be fixed without changing
   semantics.

When a line cannot be safely wrapped, restructure the Markdown around it where
possible. If the content is an executable example or another syntax-sensitive
value, preserve its semantics and report the unavoidable exception rather than
silently changing it.
