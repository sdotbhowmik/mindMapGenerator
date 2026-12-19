# Mind Map Generator

Turn Markdown files or pasted text into an interactive mind map.

**Live:** [mindmap.subrata.tech](https://mindmap.subrata.tech/)  
**Portfolio:** [subrata.tech](https://subrata.tech/)

## Features

- **Upload or paste Markdown:** drag and drop a `.md` / `.markdown` / `.txt` file (up to 10 MB) or type/paste Markdown directly.
- **Interactive mind map:** zoom, pan, fit to screen, expand all and collapse all.
- **Outline view:** clean rendered view of the Markdown source.
- **Markdown editor:** edit Markdown with live preview, sync-scroll option, and update the mind map in place.
- **Export and share:** download the mind map as **SVG** or **PNG**, download/copy the **Markdown**, or use the fullscreen mode.
- **Auto-saved draft:** the last Markdown draft is saved in `localStorage` and restored on your next visit.
- **Sample content:** one-click sample release-readiness mind map to explore the tool quickly.
- **Mobile friendly:** responsive layout for smaller screens.

## Keyboard shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl/⌘ + Enter` on the landing page | Generate mind map from the Markdown box |
| `Ctrl/⌘ + Enter` in the editor | Update the mind map from the editor |

## Usage

1. Open [mindmap.subrata.tech](https://mindmap.subrata.tech/).
2. Upload a Markdown file, drag and drop it onto the drop zone, or paste Markdown into the text area.
3. Click **Generate Mind Map** (or click **Load Sample** to try a demo).
4. Use the **Mind Map**, **Outline** and **Editor** tabs to view or edit the content.
5. Use the toolbar to zoom, fit, expand/collapse, and the header actions to export SVG/PNG/Markdown.
6. Click **New** to go back and edit or generate another mind map.

## Run locally

This is a single static `index.html` page with no build step.

```bash
# Open index.html directly in a browser, or serve it locally:
python -m http.server 8080
# Then visit http://localhost:8080/
```

An internet connection is needed for the CDN libraries:

- [markmap-lib](https://www.npmjs.com/package/markmap-lib) `0.11.3`
- [markmap-view](https://www.npmjs.com/package/markmap-view) `0.2.5`
- [d3](https://d3js.org/) `6.7.0`
- [marked](https://marked.js.org/) `12.0.2`
- Google Fonts: Inter and JetBrains Mono

## Project structure

```text
index.html      Static app (UI + styles + logic)
assets/logo.png Brand logo
README.md       Project documentation
```

## Recent improvements

- Fixed duplicate editor markup and removed broken/missing-element references.
- Fixed mind map updates from the editor (fresh SVG node is re-created after destroy).
- Added Markdown paste/input workspace with sample content and draft auto-save.
- Added SVG, PNG and Markdown export, copy Markdown, fullscreen, and synced editor scrolling.
- Improved accessibility, responsive layout and toast feedback.

## Developer

**Subrata Kumar Bhowmik**

- Website: [subrata.tech](https://subrata.tech/)
- GitHub: [github.com/sdotbhowmik](https://github.com/sdotbhowmik)
- Email: [sdotbhowmik@gmail.com](mailto:sdotbhowmik@gmail.com)
