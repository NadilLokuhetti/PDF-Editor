# AcroView — Modern PDF Reader & Editor

A client-side PDF reader, annotator, and editor built with React, TypeScript, Vite, Tailwind CSS, [PDF.js](https://mozilla.github.io/pdf.js/), and [pdf-lib](https://pdf-lib.js.org/). All documents, annotations, and signatures are processed and persisted locally in your browser—no files are uploaded to a server.

## Features

### Viewing & Navigation
- **Private Local Loading**: Open PDFs via file picker (`Ctrl+O`), drag-and-drop, or from your recent documents list. Supports password-protected PDFs.
- **Flexible Layouts**: Switch between **Continuous Scroll**, **Single Page**, and **Two-Page Spread** views.
- **Zoom & Rotation**: Preset zoom levels (`50%`–`300%`), **Fit Width**, **Fit Page**, incremental zoom, clockwise/counterclockwise rotation, fullscreen mode, and built-in printing.
- **Navigation Sidebar**:
  - **Pages**: Lazy-rendered page thumbnails for quick jumping.
  - **Bookmarks**: Interactive outline / table of contents navigation.
  - **Attachments**: Inspect and download files embedded inside a PDF.
  - **Comments**: View and jump to both locally saved annotations and embedded PDF annotations.
- **Full-Text Search**: Search across the entire document with case-sensitivity toggling, match counters, and next/previous match jumping (`Ctrl+F`).

### Editing, Annotations & Signing
- **Edit Existing Text**: Click existing text blocks in a PDF to edit or remove them directly on the page, preserving font family (`sans`, `serif`, `mono`), weight, style, and multiline wrapping on export.
- **Text Markup**: Highlight, underline, and strikethrough selected text with customizable color swatches.
- **Notes, Text & Drawing**: Place sticky note comments, insert freeform text boxes, and sketch with a freehand ink pen (configurable color and stroke width).
- **Fill & Sign**: Draw a signature or type one in script/casual handwriting styles (`Dancing Script` / `Caveat`), save up to 6 reusable signatures locally, and place them anywhere on a page.
- **Undo & Redo**: Full undo/redo history for annotations and text edits (`Ctrl+Z` / `Ctrl+Y`).

### Page Organization & Export
- **Organize Pages**: Reorder, rotate individual pages, or delete pages before exporting.
- **Dual Save Options**:
  - **Download Original PDF**: Save the unmodified source file.
  - **Export with Annotations**: Uses `pdf-lib` to bake all highlights, markups, text edits, drawings, sticky notes, signatures, and page rearrangements/rotations into a new PDF file.

### Local Persistence & Settings
- **Browser Storage**: Recent documents (up to 15 entries; PDFs up to 35 MB cached for instant reopening with last-viewed page memory) and annotations are stored in IndexedDB (`acroview_pdf_reader_db`). Preferences and saved signatures are stored in `localStorage`.
- **Settings & Document Info**: Configure default view mode, zoom mode, author name, and annotation defaults, inspect PDF metadata (title, author, producer, PDF version, file size), or clear all local data in one click.

## Tech Stack

- **Framework**: React 19, TypeScript, Vite 8
- **Styling**: Tailwind CSS v4 (`@tailwindcss/vite`), Lucide React icons
- **PDF Rendering & Parsing**: `pdfjs-dist`
- **PDF Modification & Export**: `pdf-lib`
- **Linting**: `oxlint`

## Getting Started

### Prerequisites

- Node.js (v18+ recommended) and `npm`

### Installation & Development

```bash
# Install dependencies
npm install

# Start the development server
npm run dev
```

### Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server with HMR |
| `npm run build` | Type-check (`tsc -b`) and build the production bundle (`vite build`) |
| `npm run lint` | Run `oxlint` across the codebase |
| `npm run preview` | Preview the production build locally |

## Keyboard Shortcuts

| Shortcut | Action |
| --- | --- |
| `Ctrl / Cmd + O` | Open PDF file |
| `Ctrl / Cmd + F` | Search in document |
| `Ctrl / Cmd + P` | Print PDF |
| `Ctrl / Cmd + S` | Download original PDF |
| `Ctrl / Cmd + +` / `Ctrl / Cmd + -` | Zoom in / Zoom out |
| `Ctrl / Cmd + 0` | Reset zoom to 100% |
| `Ctrl / Cmd + Z` | Undo last annotation or text edit |
| `Ctrl / Cmd + Y` or `Ctrl / Cmd + Shift + Z` | Redo annotation or text edit |
| `ArrowLeft` / `PageUp` | Previous page |
| `ArrowRight` / `PageDown` | Next page |
| `Escape` | Close active modal/panel or reset active tool |

## Project Structure

```text
src/
├── components/
│   ├── Modals/
│   │   ├── FillSignModal.tsx       # Draw or type reusable signatures
│   │   ├── OrganizePagesModal.tsx  # Reorder, rotate, and delete pages
│   │   ├── PasswordModal.tsx       # Password prompt for encrypted PDFs
│   │   └── SettingsModal.tsx       # Preferences, document metadata, and shortcuts
│   ├── AnnotationLayer.tsx         # Interactive annotation & text-edit overlay
│   ├── EmptyState.tsx              # Home dropzone and recent documents view
│   ├── LeftSidebar.tsx             # Thumbnails, bookmarks, attachments, comments
│   ├── PdfPageView.tsx             # Individual page canvas, text layer, and overlay
│   ├── PdfToolbar.tsx              # Navigation, zoom, view mode, and markup tools
│   ├── PdfViewer.tsx               # Scrollable page viewport and layout engine
│   ├── RightToolsPanel.tsx         # Quick-access editing and export sidebar
│   ├── SearchPanel.tsx             # Floating in-document search bar
│   ├── Toast.tsx                   # Status notification toasts
│   └── TopNavBar.tsx               # Header bar, recent files, save/export menus
├── hooks/
│   └── useKeyboardShortcuts.ts     # Global keyboard shortcut bindings
├── types/
│   └── pdf.ts                      # Core TypeScript types and interfaces
├── utils/
│   ├── pdfExport.ts                # pdf-lib export, blob download, and print helpers
│   ├── pdfUtils.ts                 # PDF.js worker setup, metadata, outline, search
│   └── storage.ts                  # IndexedDB & localStorage persistence helpers
├── App.tsx                         # Main application state and workspace layout
├── index.css                       # Global styles and Tailwind CSS entry
└── main.tsx                        # React entry point
```
