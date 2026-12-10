---
description: Open a Markdown file as an editable mind map in Inkmap · 用 Inkmap 把 Markdown 打开成思维导图
---

Open a Markdown file in Inkmap as an interactive, two-way editable mind map, following the `inkmap` skill:

1. Pick the file: the `.md` or `.markmap.md` file the user named after the command; otherwise the Markdown file currently open in the editor or the one most relevant to this chat.
2. Call `inkmap_open` with `path` set to the file's absolute path (pass `workspace` as the workspace root if you know it), then do what the tool result says to show the map, for example opening the returned editor address in the side preview.
3. If no Markdown file fits, ask the user which file to open, or offer to write a structured outline (headings and nested lists) into a new `.md` file in the workspace and open that. Do not create a file without asking.

Edits on the map are written back to the Markdown file as the user makes them. Reply with one short sentence saying which file was opened; do not paste the file's contents into the chat.
