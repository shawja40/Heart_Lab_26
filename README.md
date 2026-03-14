# SkullLab26 — BYU-Idaho Skull Anatomy Lab

An interactive anatomy lab application for BYU-Idaho students learning skull bone anatomy. The project serves two purposes simultaneously:

1. **A standalone React web app** — a navigable lab with images, videos, and lecture pages organized by week.
2. **A reusable React component library** — the UI components are bundled with Rollup and can be published to npm and reused in other anatomy lab courses.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Project Structure](#project-structure)
- [How the App Works](#how-the-app-works)
  - [Data Layer](#data-layer)
  - [Content Types](#content-types)
  - [Navigation](#navigation)
- [Component Reference](#component-reference)
- [Public Pages](#public-pages)
- [Development](#development)
- [Building the Component Library](#building-the-component-library)
- [Adding New Content](#adding-new-content)

---

## Project Overview

Students navigate a two-week skull anatomy curriculum using a sidebar tree menu. Clicking a menu item loads the appropriate content into the main pane — either an image viewer (with audio pronunciation), a video player (Kaltura), or an HTML lecture page loaded in an iframe.

The app is data-driven: all navigation structure and content links live in `public/lab_data.json`. No code changes are needed to add or rearrange content items.

---

## Project Structure

```
SkullLab26/
├── public/                    # Static assets served directly by the browser
│   ├── index.html             # React app mount point
│   ├── lab_data.json          # All navigation and content data (see Data Layer)
│   ├── manifest.json          # PWA manifest
│   ├── Images/                # Bone anatomy images referenced by lab_data.json
│   ├── Sounds/                # Audio pronunciation files (.wav) for bone names
│   └── Pages/                 # Self-contained HTML lecture/intro pages
│       ├── skull_main_intro.html
│       ├── 4_1_1_intro_bone_anat.html
│       ├── 4_1_2_2D_intro.html
│       ├── 4_1_3_skull_3D.html
│       ├── 4_1_4_skull_videos_*.html   # Video collection pages
│       ├── 4_2_1_descriptions.html
│       └── Flashcards.html
│
├── src/
│   ├── index.js               # React DOM entry point
│   ├── App.js                 # Root component — fetches data, wires layout
│   ├── lib-entry.js           # Library entry point (exports all components for npm)
│   ├── context/
│   │   └── SelectionContext.js  # Global state: which menu item is selected
│   ├── lib/                   # All reusable React components
│   │   ├── Header.js          # Top navigation bar
│   │   ├── SectionMenu.js     # Responsive left sidebar (desktop + mobile)
│   │   ├── SectionMenuImprove.js  # Alternate/experimental sidebar variant
│   │   ├── SectionTreeView.js # MUI RichTreeView wrapper for one week's data
│   │   ├── SectionTreeItem.js # Styled individual tree node
│   │   ├── ContentWindow.js   # Dispatches to the correct content renderer
│   │   ├── ImgWindow.js       # Image viewer with button navigation and audio
│   │   ├── VideoPlayer.js     # Kaltura iframe video player
│   │   ├── Lecture.js         # HTML page loader (iframe)
│   │   └── ExternalLink.js    # Utility for opening external links
│   └── assets/
│       └── pageData.json      # (legacy/example) alternate data format
│
├── rollup.config.mjs          # Rollup bundler config — builds the npm library
├── tailwind.config.js         # Tailwind CSS configuration
└── package.json               # Dependencies, scripts, library metadata
```

---

## How the App Works

### Data Layer

All content is described in **`public/lab_data.json`**. The top-level structure has two keys — `week1` and `week2` — each containing a `title` string and a `data` array of tree nodes.

#### Tree Node Schema

Every node in the `data` array (and recursively in `children`) can have the following fields:

| Field | Type | Description |
|---|---|---|
| `id` | number | Unique identifier (used by the tree view) |
| `label` | string | Display text in the sidebar menu |
| `type` | string | Content type: `"img"`, `"video"`, or `"html"` (omit for lecture/iframe) |
| `load` | string | Path to an HTML page in `public/Pages/` — used when type is a lecture |
| `buttons` | array | For `img` type: list of view buttons (see below) |
| `sound` | string | Path to a `.wav` file in `public/Sounds/` for audio pronunciation |
| `child_items` | array | For `video` type: contains `{ video_link }` with a Kaltura embed URL |
| `children` | array | Nested child nodes displayed as sub-items in the tree |

#### Button Schema (for `img` nodes)

Each entry in `buttons` represents a labeled view of the bone:

```json
{
  "label": "Anterior",
  "img": "Images/ethmoid-ant.jpg"
}
```

Multiple buttons let the student switch between different orientations of the same bone image.

#### Example — Image Node

```json
{
  "id": 4,
  "label": "Cribriform Plate",
  "type": "img",
  "sound": "Sounds/cribriformplate.wav",
  "buttons": [
    { "label": "Superior",      "img": "Images/cribiform-plt.jpg" },
    { "label": "Superior Zoom", "img": "Images/cribiform-plt-zoom.jpg" }
  ],
  "children": []
}
```

#### Example — Video Node

```json
{
  "id": 20,
  "label": "Anterior View Video",
  "type": "video",
  "child_items": [
    { "video_link": "https://cdnapisec.kaltura.com/..." }
  ]
}
```

#### Example — Lecture (iframe) Node

```json
{
  "id": 1,
  "label": "4.1.1 - Introduction to Skeletal System and Skull Bones",
  "load": "Pages/4_1_1_intro_bone_anat.html",
  "children": []
}
```

#### Example — External HTML Node (opens in new tab)

```json
{
  "id": 99,
  "type": "html",
  "label": "External Resource",
  "child_items": [{ "page": "https://example.com" }]
}
```

---

### Content Types

When a user clicks a tree node, `ContentWindow` inspects `selectedItem.type` and renders the appropriate component:

| `type` value | Component rendered | How it gets content |
|---|---|---|
| `"img"` | `ImgWindow` | Reads `selectedItem.buttons` for image URLs; `selectedItem.sound` for audio |
| `"video"` | `VideoPlayer` | Reads `selectedItem.child_items[0].video_link` for Kaltura URL |
| anything else (or absent) | `Lecture` | Reads `selectedItem.load` as an iframe `src` path |
| `"html"` | (browser, new tab) | `SectionTreeView` calls `window.open()` instead of selecting the item |

---

### Navigation

The selected item state is stored in **`SelectionContext`** and shared across all components via React Context. The flow is:

```
User clicks tree node
  → SectionTreeView.onItemClick
    → setSelected(item)          (updates SelectionContext)
      → ContentWindow re-renders
        → renders ImgWindow / VideoPlayer / Lecture based on item.type
```

The sidebar is **responsive**:
- **≥ 850 px wide**: `DesktopMenu` — a fixed left sidebar always visible.
- **< 850 px wide**: `MobileMenu` — hidden by default; a hamburger button (☰) slides it in from the left using CSS `translateX` transitions. Rendered via React Portal so it layers correctly over all content.

---

## Component Reference

### `<Header sectionTitle="..." />`

Top bar displaying the lab title. Background color `#1a5e80` (BYU-Idaho blue).

| Prop | Type | Description |
|---|---|---|
| `sectionTitle` | string | Text shown centered in the header |

---

### `<SectionMenu week1={...} week2={...} />`

Responsive sidebar. Renders either `DesktopMenu` or `MobileMenu` based on viewport width.

| Prop | Type | Description |
|---|---|---|
| `week1` | object | `{ title: string, data: TreeNode[] }` |
| `week2` | object | `{ title: string, data: TreeNode[] }` |

---

### `<SectionTreeView section="..." data={[...]} />`

Wraps MUI `RichTreeView`. Builds an `id → node` map for fast lookup, converts numeric IDs to strings (MUI requirement), and calls `setSelected` from context on click.

| Prop | Type | Description |
|---|---|---|
| `section` | string | Section heading displayed above the tree |
| `data` | TreeNode[] | Array of tree nodes (with nested `children`) |

---

### `<ContentWindow />`

No props — reads `selectedItem` from context. Acts as a router, delegating to `ImgWindow`, `VideoPlayer`, or `Lecture`.

---

### `<ImgWindow />`

No props — reads from context. Displays labeled navigation buttons at the top to switch between images of a bone, a volume icon button to play pronunciation audio, the bone's label, and the currently selected image.

---

### `<VideoPlayer />`

No props — reads from context. Embeds a Kaltura iframe using the URL from `selectedItem.child_items[0].video_link`.

---

### `<Lecture />`

No props — reads from context. Loads `selectedItem.load` into a full-size iframe (no border).

---

### `<SelectionContextProvider initialSelectedItem={...}>`

Wraps the app to provide selection state. The `initialSelectedItem` is the item shown on first load (set in `App.js` to `week1.data[1]`).

```js
import { useSelectionContext } from './context/SelectionContext';
const { selectedItem, setSelected } = useSelectionContext();
```

---

## Public Pages

The `public/Pages/` directory contains standalone HTML files loaded inside the `Lecture` iframe. They are plain HTML + CSS (no React), styled with a dark background (`#2d2d2d`) and white text matching the app's theme.

| File | Purpose |
|---|---|
| `skull_main_intro.html` | Week intro text for the Skull Lab |
| `4_1_1_intro_bone_anat.html` | Introduction to bone anatomy |
| `4_1_2_2D_intro.html` | Intro to 2D skull images |
| `4_1_3_skull_3D.html` | 3D skull anatomy overview |
| `4_1_4_skull_videos_*.html` | Individual video collection pages (Anterior, Inferior, Lateral, etc.) |
| `4_1_4_TA video intro.html` | TA-narrated video introduction |
| `4_2_1_descriptions.html` | Bone landmark descriptions |
| `Flashcards.html` | Flashcard review tool |

The `public/powerpoint/Skull_misc1/` folder contains an exported PowerPoint-to-HTML presentation with its own `player.js` and per-slide CSS/JS files.

---

## Development

### Prerequisites

- Node.js ≥ 16
- npm ≥ 8

### Install and run

```bash
npm install
npm start       # Starts dev server at http://localhost:3000
```

### Run tests

```bash
npm test
```

### Lint

```bash
npm run lint          # Check for issues
npm run lint:fix      # Auto-fix issues
```

### Format

```bash
npm run format        # Prettier formatting on all src files
```

---

## Building the Component Library

This project is **also a publishable React component library**. Rollup bundles `src/lib-entry.js` into two formats:

```bash
npm run build
```

Outputs:
- `dist/index.js` — ES module format (for modern bundlers)
- `dist/index.cjs` — CommonJS format (for older toolchains)

React is listed as a `peerDependency` and is intentionally excluded from the bundle. Consumers must have React 18+ installed.

### Importing from the library

```js
import {
  Header,
  SectionMenu,
  SectionTreeView,
  ContentWindow,
  ImgWindow,
  VideoPlayer,
  Lecture,
  SelectionContextProvider,
  useSelectionContext
} from 'shared-components';
```

---

## Adding New Content

All content changes are made in **`public/lab_data.json`** only — no code changes needed.

### Add a new image item

1. Add the image file(s) to `public/Images/`.
2. Optionally add a pronunciation `.wav` to `public/Sounds/`.
3. Add a new node to the appropriate `children` array:

```json
{
  "id": 999,
  "label": "New Bone Name",
  "type": "img",
  "sound": "Sounds/newbone.wav",
  "buttons": [
    { "label": "Anterior", "img": "Images/newbone-ant.jpg" },
    { "label": "Lateral",  "img": "Images/newbone-lat.jpg" }
  ],
  "children": []
}
```

### Add a new video item

```json
{
  "id": 998,
  "label": "New Video Topic",
  "type": "video",
  "child_items": [
    { "video_link": "https://cdnapisec.kaltura.com/..." }
  ],
  "children": []
}
```

### Add a new lecture page

1. Create the HTML file in `public/Pages/`.
2. Add a node:

```json
{
  "id": 997,
  "label": "New Lecture Title",
  "load": "Pages/my_new_page.html",
  "children": []
}
```

> **ID uniqueness**: Every node must have a unique `id` across the entire `lab_data.json` file. Duplicate IDs will cause the tree selection to behave incorrectly.

### Analyzing the Bundle Size

This section has moved here: [https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size](https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size)

### Making a Progressive Web App

This section has moved here: [https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app](https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app)

### Advanced Configuration

This section has moved here: [https://facebook.github.io/create-react-app/docs/advanced-configuration](https://facebook.github.io/create-react-app/docs/advanced-configuration)

### Deployment

This section has moved here: [https://facebook.github.io/create-react-app/docs/deployment](https://facebook.github.io/create-react-app/docs/deployment)

### `npm run build` fails to minify

This section has moved here: [https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify](https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify)
