<p align="center">
  <img src="src-tauri/icons/128x128@2x.png" alt="Shorui logo" width="96" height="96">
</p>

<h1 align="center">Shorui</h1>

<p align="center">A Markdown editor for the Linux desktop, with a rich view and a raw code view.</p>

## What it does

Shorui edits `.md` and `.txt` files. It never re-serialises your text, so a save writes exactly what you typed.

- The rich editor renders headings, emphasis, links, lists, quotes and code blocks in place, and shows the Markdown markers around the cursor.
- Code mode shows the same document as raw Markdown. `Alt + M` switches between the two.
- Fenced code blocks have a copy button.
- Shorui asks before it discards unsaved changes, and a toast confirms each save or reports a failed save or open.
- Settings holds the light and dark themes and nine accent colours, kept across restarts.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| `Ctrl + N` | New file |
| `Ctrl + O` | Open file |
| `Ctrl + S` | Save file |
| `Ctrl + Z` | Undo |
| `Ctrl + Shift + Z` or `Ctrl + Y` | Redo |
| `Ctrl + B` | Toggle bold |
| `Ctrl + I` | Toggle italic |
| `Ctrl + Shift + C` | Toggle inline code |
| `Ctrl + H` | Cycle the heading level, H1 to H6 and back to none |
| `Ctrl + L` | Cycle the list type, bullet, numbered and none |
| `Ctrl + K` | Insert a link |
| `Alt + Up` or `Alt + Down` | Move the selected lines up or down |
| `Tab` or `Shift + Tab` | Indent or outdent |
| `Alt + M` | Switch between the rich editor and code mode |
| `Alt + T` | Switch between light and dark |
| `Escape` | Leave Settings |

## Install

Download the latest `.deb` from [Releases](https://github.com/petrusjohannesmaas/shorui/releases/latest) and install it:

```bash
sudo apt install ./Shorui_*_amd64.deb
```

## Build from source

You need Node.js 22.22.2 or later, Rust and the Tauri build dependencies. On Debian or Ubuntu:

```bash
sudo apt install build-essential curl file libwebkit2gtk-4.1-dev libxdo-dev libssl-dev librsvg2-dev patchelf
```

Then:

```bash
npm install
npm run tauri dev     # run the app with hot reload
npm run tauri build   # build a .deb in src-tauri/target/release/bundle/deb/
```

## Tests

```bash
npm test           # unit and component tests (Vitest)
npm run test:e2e   # end-to-end tests (WebdriverIO and Cucumber) against a debug build
```

## Built with

- Tauri 2 and Rust
- Svelte 5 and TypeScript
- CodeMirror 6, with a live preview extension in `src/livePreview.ts`
- Tailwind CSS 4, shadcn-svelte and Lucide icons

## Licence

GPL-3.0. See [LICENSE](LICENSE).
