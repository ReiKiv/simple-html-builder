# simple-html-builder

A single-file, offline webpage builder. Drop in images, music and video, arrange blocks, pick a theme — then export one self-contained `.html` file with every asset inlined as a base64 data URI.

No build step, no dependencies, no network. Open `builder.html` in a browser and start.

## What it does

- **Media tray** — add images, audio and video (drag-and-drop or the three add buttons). Shows thumbnails, sizes and warns on oversized assets.
- **Blocks** — nine reorderable section types: Hero, Chip, Intro, Gallery, Video, Gift, Cake, Quote, Ending. Reorder by dragging the ⠿ handle or with ↑/↓.
- **Background music** — choose one audio file; exported as a looping player with a fixed toggle button.
- **Theme** — five colour tokens (background, gradient end, text, muted, accent), four presets, an optional page-wide background image with an opacity slider.
- **Lorem ipsum** — one click fills empty text fields; shift-click overwrites them all.
- **Project save/load** — `Save project` writes a `project.json` including every asset as a data URL, so a project can be reopened and edited without re-uploading anything.
- **Export** — produces a single `keepsake.html`. Fully offline: images, audio and video are all embedded, so the file can be emailed, dropped in a folder, or opened from disk with no other files.

## How the embedding works

It's not compression and not a new format. Each asset is read with `FileReader.readAsDataURL()` and placed directly in the markup:

```html
<img src="data:image/jpeg;base64,/9j/4AAQSkZJRg...">
<audio src="data:audio/mpeg;base64,SUQzBAAAAAAAI1RTU0UAAAAP...">
```

Data URIs have been part of the web since RFC 2397 (1998). Base64 encoding inflates binary data by roughly 33%, which is why the builder shows a projected export size and warns past 25 MB (hard stop at 50 MB).

## Files

| File | Purpose |
|---|---|
| `builder.html` | The whole builder — one file, no dependencies |
| `README.md` | This file |
| `LICENSE` | MIT |
| `.gitignore` | Standard ignores |

## Size guards

- Per-asset warning above 2 MB
- Export warning above 25 MB
- Hard cap notice above 50 MB
- Unused tray media over 5 MB is flagged in the header

## Browser notes

Tested in Brave and Chromium-based browsers. The builder uses standard File API, blob URLs and `FileReader`; no extensions or server are needed. The exported page runs in any modern browser, including on phones.

## License

MIT — see `LICENSE`.
