# Task: Build a Response URL Editor

## Overview

Build a single-page React app (`.jsx`) that lets a user visually edit a structured JSON object containing a prompt, a markdown/KaTeX response, and a list of source URL citations. The app outputs copyable JSON for both the response and the URL array.

---

## Design Direction

Follow the **frontend-design skill** aesthetic guidelines. Commit to a **refined editorial/utilitarian** tone — think a clean document editor with strong typographic hierarchy. Use a light theme with a muted paper-like background, strong ink-black text, and a single sharp accent color (e.g. a deep teal or rust). Avoid purple gradients, Inter/Roboto, or any generic AI-tool aesthetics.

Font pairing suggestion: a slab serif or geometric display font for labels/headers, a monospace font for JSON output fields.

---

## Input Format

On load, the app accepts (via a paste-in JSON input box) a JSON string in this shape:

```json
{
  "prompt": "string",
  "response": "string (markdown with optional KaTeX)",
  "url": "stringified JSON array of citation objects"
}
```

The `url` field is a **stringified** JSON array with this structure:

```json
[
  {
    "quota": "Red Nose Day is a fundraising event organized by Comic Relief.",
    "urls": [
      { "url": "https://www.comicrelief.com/rednoseday/" }
    ]
  },
  {
    "quota": "In the UK: Red Nose Day is usually held in March...",
    "urls": [
      { "url": "https://en.wikipedia.org/wiki/Comic_Relief#2026_event" },
      { "url": "https://www.awarenessdays.com/awareness-days-calendar/comic-relief-red-nose-day/" }
    ]
  }
]
```

Parse this string into editable state on load.

---

## Layout: Three Sections (stacked vertically or two-column)

### 1. Prompt Field
- A simple single-line or short textarea labelled **"Prompt"**
- Editable plain text

---

### 2. Response Field

Two side-by-side panels:

**Left panel — Markdown/KaTeX Editor**
- A `<textarea>` for raw markdown input
- Supports KaTeX math syntax (e.g. `$x^2$`, `$$\sum_{i=1}^n$$`)
- User can **select/highlight text** in this textarea to populate a quote in the URL section (see below)

**Right panel — Live Preview**
- Renders the markdown with live KaTeX preview as the user types
- Use `marked` (or similar) for markdown parsing and `katex` for math rendering
- Updates in real time (no button needed)

**Copy Button**
- A **"Copy Response"** button beneath or beside the editor
- Copies the raw markdown string to clipboard

---

### 3. Source URLs Field

This section manages an array of citation rows. It should visually match the style shown in the reference screenshot: a table-like layout with columns `#`, `Quote`, `URLs`, and `Action`.

#### Quote Population via Highlight
- When the user **selects/highlights text** in the Response editor (left panel), a floating or inline button/tooltip appears saying **"Add as Quote"** (or similar)
- Clicking it appends a new citation row with the selected text pre-filled into the `quota` field
- If all existing rows already have a quote, a new row is created; if an empty row exists, it fills that one

#### Citation Row Structure
Each row contains:
- **Quote field**: A short textarea or auto-expanding input pre-filled with the `quota` string
- **URL inputs**: Up to **2 URL input fields** per row
  - Show 1 URL input by default; an **"+ Add URL"** button appears if fewer than 2 URLs are present
  - A **"Delete URL"** button removes a URL input
- **Delete Row** button (red): Removes the entire citation row
- An **"+ Add Quote"** button at the top-right of the section creates a new empty row

#### Max constraints
- Max **2 URLs per quote row** (hide/disable "+ Add URL" once 2 are present)
- No hard limit on number of quote rows

#### Copy Button
- A **"Copy URL JSON"** button at the bottom of this section
- Copies the current citation array as a **stringified JSON** (same format as input) to clipboard

---

## State & Data Flow

- Parse the input JSON string on paste/load into three pieces of React state: `prompt`, `response`, `citations[]`
- All edits are live — no save button needed
- On copy, serialise the current state back to the original format:
  - **Response copy**: raw markdown string
  - **URL copy**: `JSON.stringify(citations)` where each citation is `{ quota, urls: [{ url }] }`

---

## Technical Requirements

- **React** (functional components + hooks)
- **KaTeX** via CDN (`https://cdnjs.cloudflare.com/ajax/libs/KaTeX/...`) — import CSS and JS
- **marked** via CDN for markdown parsing
- All in a **single `.jsx` file** (or `.html` if easier for CDN imports)
- No backend, no persistence — purely in-memory editor
- Clipboard API for copy buttons (`navigator.clipboard.writeText`)
- Text selection detection via `window.getSelection()` on `mouseup` event on the textarea

---

## UX Details

- Copy buttons should show a brief **"Copied!"** confirmation state (e.g. 1.5s) before reverting to the original label
- Empty URL inputs should show placeholder text like `https://...`
- Quote textarea should show placeholder: `Highlight text in the response editor, or type here...`
- The input JSON loader at the top can be a collapsible section or a modal — keep it out of the way once loaded
- Rows should be clearly delineated (light border or alternating background)

---

## Reference Screenshot

The URL table in the screenshot shows:
- A header row: `#`, `Quote`, `URLs`, `Action`
- Each data row has a quote textarea on the left, a URL text input in the middle, and blue `Add URL` + red `Delete URL` + `Delete` buttons on the right
- Match this general layout and button styling

---

## Deliverable

A single working `.jsx` artifact. No separate CSS file needed — use inline styles or Tailwind utility classes consistent with the design direction.