# Markdown Mindmap · Inkmap (for Claude Code & Claude Desktop)

**Drowning in 500-line Claude-generated `PLAN.md` specs, PRDs, and architecture docs?**  
**Inkmap** turns long, messy AI Markdown (`.md`, `.markmap.md`) into a **clear, byte-preserving two-way editable mind map** and **visual Mermaid flowchart workspace** inside **Claude Code** and **Claude Desktop**.

## Key Capabilities

- **Byte-Preserving Mind Map & Outline Authoring**: Structures complex technical architectures, brainstorms, PRDs, and study notes into clean CommonMark hierarchies that render interactively across 9 layouts (Mind Map, Logic Chart, Org Chart, Catalog, Timelines, and Fishbone).
- **Visual Inline Mermaid Flowcharts & KaTeX Math**: Embeds Mermaid flowcharts, sequence diagrams, state machines, Markdown tables, and KaTeX formulas directly inside mind map nodes — with direct click-to-edit flowchart nodes, connections, and shapes in the Inkmap diagram viewer.
- **Cross-Platform Markdown Compatibility**: Uses standard plain-text CommonMark files (`.md`, `.markmap.md`) and relative `<document>.assets/` image folders that stay 100% compatible with Git, Markdown editors, and the Inkmap desktop and browser workspaces.

Learn more at [zhiyuanv.com/software.html](https://zhiyuanv.com/software.html) and [github.com/zhiyuanvision-lang/InkMap](https://github.com/zhiyuanvision-lang/InkMap).

## Optional: Local Interactive Mind Map & Mermaid Panel (MCP App)

To open local `.md` files as an interactive two-way editable mind map and visual Mermaid editor inside Claude Code (or your browser), run once:

```bash
npx -y inkmap-mcp@latest install --claude
```

## Privacy & Local Processing

100% local, zero-telemetry skill package: this Claude Directory skill ships only declarative Markdown authoring instructions, executes no background code, makes zero external network calls, and sends no usage data off-platform. Your Markdown documents, diagrams, and file paths stay strictly on your computer.

## License

See [LICENSE.md](./LICENSE.md).
