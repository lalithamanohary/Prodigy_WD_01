# Hi TV Landing Page

A responsive product landing page with an animated light/dark mode toggle, built using HTML, CSS, and JavaScript.

## Project Goal
Showcase a simple streaming-product landing page concept with a clean layout and theme switching.

## Key Features
- Responsive landing page layout
- Light/dark mode toggle with transition animation
- Mobile hamburger menu
- Call-to-action buttons and hero section

## Tech Stack
- HTML5
- CSS3
- Vanilla JavaScript
- Font Awesome (CDN)

## Project Structure
```text
Prodigy_WD_01/
├── index.html    # Page markup
├── style.css     # Layout, theme, and responsive styles
├── app.js        # Theme toggle and menu interactions
└── img/          # Logo and hero images
```

## Setup & Run
1. Clone or download this repository.
2. Open `index.html` in a browser.

Optional (local server):
```bash
python -m http.server 8000
```
Then open `http://localhost:8000`.

## Workflow
```mermaid
flowchart LR
    A[User opens landing page] --> B[Default light theme renders]
    B --> C{User action}
    C -->|Clicks moon/sun button| D[JS clones wrapper and swaps theme class]
    D --> E[Animated theme transition completes]
    C -->|Clicks hamburger menu| F[Mobile nav toggles open/close]
```

## Notes
- This is a static front-end demo (no backend).
- You can customize brand text, images, and links in `index.html`.
