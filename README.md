# Enhanced PDF Export

A stronger PDF exporter for rendered Markdown in Obsidian. This is a fork of the original plugin with fixes and small improvements.

Enhanced PDF Export is designed for notes that contain rich visual content such as Mermaid diagrams, inline HTML, SVG, tables, callouts, and images. It renders the active Markdown file through the app preview renderer first, then exports that rendered result to PDF with Electron printing.

The goal is to preserve visual content that the default PDF exporter may miss or flatten incorrectly.

## Features

- Exports the active Markdown file to PDF.
- Preserves rendered Mermaid, inline HTML, SVG, tables, callouts, and images.
- Waits for fonts, images, SVG, and Mermaid diagrams before printing.
- Adds an optional cover page and table of contents.
- Uses A4 paper, print backgrounds, and stable margins by default.
- Adds a ribbon action, command palette actions, and a file context menu action.

### Changes in this fork

- Local images in the vault are embedded correctly in the PDF.
- UI controls (buttons, zoom and pan controls, image lightbox icons) are removed from the exported PDF.
- Callouts keep their type colours and icons, as in the default light theme.
- New command: export to PDF without opening the result.

## Installation

> [!IMPORTANT]
> This fork uses the same plugin ID (`enhanced-pdf-export`) as the original plugin. Uninstall the original plugin before you install this fork. If you do not, the two versions overwrite each other. **Or install with BRAT method**.

### Install with BRAT (recommended)

[BRAT](https://github.com/TfTHacker/obsidian42-brat) (Beta Reviewers Auto-update Tool) installs plugins directly from a GitHub repository and keeps them up to date.

1. Install BRAT:
   1. Go to `Settings -> Community plugins`.
   2. Turn off `Restricted mode` if needed.
   3. Click `Browse`, search for `BRAT`, then click `Install` and `Enable`.
2. Add this plugin to BRAT:
   1. Open the command palette (`Ctrl+P` / `Cmd+P`), type `BRAT`, and run the command `Add a beta plugin for testing`.
      You can also go to `Settings -> BRAT` and click `Add beta plugin`.
   2. Enter the repository:

      ```text
      https://github.com/MikeshCZ/obsidian-enhanced-pdf-export
      ```

   3. Keep the latest version selected.
   4. Select `Enable after installing the plugin`.
   5. Click `Add plugin`.
3. Make sure that `Enhanced PDF Export` is enabled in `Settings -> Community plugins`.

#### Updates with BRAT

- To update manually, type `BRAT` in the command palette and run the command `Check for updates to all beta plugins and UPDATE`.
- To update automatically, go to `Settings -> BRAT` and turn on `Auto-update plugins at startup`.

### Install with Git

Clone this repository into your vault's plugins directory:

```bash
cd /path/to/your-vault
mkdir -p .obsidian/plugins
git clone https://github.com/MikeshCZ/obsidian-enhanced-pdf-export.git .obsidian/plugins/enhanced-pdf-export
```

Then open the app:

1. Go to `Settings -> Community plugins`.
2. Turn off `Restricted mode` if needed.
3. Reload the app or run `Reload app without saving`.
4. Enable `Enhanced PDF Export`.

To update, run `git pull` in the plugin directory and reload the app.

### Manual Installation

Create this directory in your vault:

```text
<your-vault>/.obsidian/plugins/enhanced-pdf-export/
```

Download these files from the [latest release](https://github.com/MikeshCZ/obsidian-enhanced-pdf-export/releases/latest) and copy them into that directory:

- `manifest.json`
- `main.js`
- `styles.css`

The final structure should look like this:

```text
your-vault/
└── .obsidian/
    └── plugins/
        └── enhanced-pdf-export/
            ├── manifest.json
            ├── main.js
            └── styles.css
```

Then go to `Settings -> Community plugins` and enable `Enhanced PDF Export`.

## Usage

1. Open the Markdown file you want to export.
2. Click the ribbon export button, or run one of these commands from the command palette:
   - `Enhanced PDF Export: Export active Markdown to PDF` exports the note and opens the PDF.
   - `Enhanced PDF Export: Export active Markdown to PDF without opening` exports the note only.

You can also right-click a Markdown file in the file explorer and choose `Export to PDF`.

The PDF is written next to the source Markdown file with the same base name and a `.pdf` extension.

## Limitations

- Desktop only.
- Exports one Markdown file at a time.
- Output path is currently fixed to the same directory as the source Markdown file.
- Dynamic third-party plugin rendering may require additional wait time before export.

## Publishing a release

BRAT and manual installation use GitHub releases. For each new version:

1. Update `version` in `manifest.json` (for example `0.1.8`).
2. Commit and push the change.
3. Create a GitHub release. The tag must be the same as the version in `manifest.json`, with no `v` prefix (for example `0.1.8`).
4. Attach `manifest.json`, `main.js`, and `styles.css` to the release as separate files.

---

Fork maintained by **Michal Šára** · [GitHub](https://github.com/MikeshCZ)

Original version by **Cygnus Yang** · [GitHub](https://github.com/cygnusyang) · [Enhanced PDF Export](https://github.com/cygnusyang/obsidian-enhanced-pdf-export) · MIT License
