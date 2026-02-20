# Riverside Massage and Spa

Static multi-page marketing site built with semantic HTML and hand-authored CSS (no JavaScript, no build step).

**Live preview:** https://riversidemassage.fcjamison.com/

## Quick Start

### Option A: Open directly

Open `index.html` in your browser and navigate via the site links.

### Option B: Run a local static server (recommended)

From the repository root:

```bash
python -m http.server 8000
```

Then open: http://127.0.0.1:8000/

### VS Code task

This repo includes a VS Code task **Open in Browser** that opens the live preview in Chrome.

## Project Structure

Top-level pages:

- `index.html` — home
- `services.html` — services hub
- `massage.html`, `facial.html` — service detail pages
- `staff.html` — staff listing
- `brenda.html`, `rolita.html` — staff bio pages
- `scheduling.html` — scheduling form (front-end only)
- `contact.html` — contact form (front-end only)

Assets:

- `css/myStyles.css` — global site stylesheet
- `images/` — images used across pages

## Tech Stack

- HTML5
- CSS3 (Flexbox layout)
- No JavaScript
- No package manager / bundler

## Implementation Notes (How the Site Works)

### Shared layout

Each page follows the same overall structure:

`header` (masthead image) → `nav` (site links) → `main` (content) → `footer`.

### Navigation “active” state

The active navigation item is controlled by adding the `active` class to the current page’s nav button.
When creating a new page or renaming a page, update the nav on every HTML file to keep the active state consistent.

### Common layout pattern

Many pages use a two-column layout with `#colLeft` and `#colRight` and rely on Flexbox + wrapping for smaller viewports.

### Forms

`scheduling.html` and `contact.html` are front-end-only implementations. They do not submit to a back-end endpoint.

## Making Changes

- **Styles:** edit `css/myStyles.css`
- **Content:** edit the relevant `.html` file(s)
- **Images:** add/replace assets in `images/` and update `<img>` `src` paths accordingly

## Deploying

This is a static site; it can be hosted on any static host (IIS, GitHub Pages, Netlify, S3, etc.).
The current live preview is hosted at https://riversidemassage.fcjamison.com/.

## Context

Originally built for SNHU IT-649 (Interface Design for Web) to practice multi-page information architecture and CSS layout fundamentals.
