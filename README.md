# Click Counter

An interactive click counter app built with vanilla JavaScript. Single self-contained HTML file — no dependencies, no build step.

## Usage

Open `index.html` directly in any web browser:

```bash
# macOS
open index.html

# Linux
xdg-open index.html

# Or double-click the file in your file manager
```

## Features

- **Increment / Decrement / Reset** buttons
- **Color-coded counter display:** green (positive), red (negative), gray (zero) with smooth CSS transitions
- **History log:** last 10 actions with timestamps, newest first; "No actions yet." empty state
- **Keyboard shortcuts:** `+`/`=` increment · `−`/`_` decrement · `R` reset
- Mobile-responsive (works at 320px and up)
- Dark mode via `prefers-color-scheme: dark`
- Respects `prefers-reduced-motion`
- Accessible: `aria-live`, `role="status"`, explicit button labels
- Zero external dependencies — pure HTML, CSS, vanilla JS

## Deploy

Drop `index.html` onto any static host (GitHub Pages, Netlify, Vercel, etc.).
