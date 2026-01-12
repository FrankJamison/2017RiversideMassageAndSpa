# Riverside Massage & Spa — Static Website (HTML/CSS)

Recruiter/developer overview: this is a clean, multi-page marketing site for a fictional wellness business, focused on solid information architecture, consistent page layout, and reusable CSS components—implemented with semantic HTML and hand-authored CSS (no frameworks, no build step).

## Project Goals (What This Demonstrates)

- **Interface design fundamentals**: consistent header/nav/footer, predictable grid, readable typography, and clear content hierarchy.
- **Responsive layout techniques**: Flexbox-based structure with wrapping for smaller viewports.
- **Form UI implementation**: styled fieldsets, labels, inputs, textarea, and primary CTA button.
- **Maintainable static-site structure**: shared navigation pattern across pages and a single stylesheet.

## Tech Stack

- **HTML5** (multi-page site, semantic structure, accessible image `alt` text)
- **CSS3** (Flexbox layout, simple “reset” via `box-sizing`, reusable classes)
- **No JavaScript**, no package manager, no build tooling

## Site Architecture

**Pages**

- Home: `index.html`
- Services hub: `services.html`
- Service detail pages: `massage.html`, `facial.html`
- Staff listing: `staff.html`
- Staff bios: `brenda.html`, `rolita.html`
- Scheduling form: `scheduling.html`
- Contact form: `contact.html`

**Assets**

- Styles: `css/myStyles.css`
- Images: `images/`

## Design & UI System (Implementation Notes)

- **Global frame**: every page uses the same high-level structure: masthead image (header), persistent navigation (nav), main content area (main), and a consistent footer.
- **Navigation state**: active page highlighting is handled with a simple `active` class on the current nav button.
- **Layout pattern**: most content pages use a **two-column layout** (`#colLeft` / `#colRight`) with Flexbox for equal columns and `flex-wrap` for responsive behavior.
- **Readable typography**: larger body copy on content pages and increased line-height to support comfortable scanning.
- **Visual hierarchy**: headings use subtle text-shadow, and images anchor each section (hero/teaser images on key pages).

## CSS Architecture (How Styling Is Organized)

- **Global reset-like baseline**: `box-sizing: border-box` is applied consistently (including pseudo-elements) to make sizing predictable.
- **Component classes**:
	- `.navButton`, `.navPhone`, `.active` for navigation
	- `.services` for service tiles
	- `.bio`, `#bioSections`, `.section` for staff bio layout
	- `.schedule`, `.contact`, `.formScheduling`, `.formContact` for form pages
- **Layout safety**: `.clearfix` is included for float clearing where floats are used (e.g., images/bio layout), even though main layout is Flexbox.

## Forms (Scheduling + Contact)

- Uses semantic grouping with `<fieldset>` / `<legend>`.
- Inputs/selects/textarea are styled for full-width, consistent spacing, and clear affordance.
- Submit button is styled as a primary CTA with hover state.

Note: forms are **front-end only** (no server-side submission handler included).

## Accessibility & Standards

- `lang="en"` and `meta viewport` are present.
- Images include descriptive `alt` attributes.
- Labels are used to support form comprehension.

## Local Preview / Running the Site

Option A — open directly:

1. Open `index.html` in a browser.
2. Navigate via the site header links.

Option B — run a simple local server (recommended):

- If you have Python: `python -m http.server` and then open `http://localhost:8000/`
- Any static server works (VS Code Live Server, nginx, etc.)

If you’re using the provided local domain workflow, open: `http://2017riversidemassageandspa.localhost/`.

## What I’d Improve Next (If Extending This Project)

- Add **mobile-specific navigation** treatment (e.g., stacked layout or hamburger) via media queries.
- Add **:focus-visible** styles for keyboard users and confirm color contrast.
- Consolidate repeated HTML via a templating approach (server-side includes or a static-site generator) while preserving the current design.
- Add lightweight SEO enhancements (page descriptions, Open Graph tags) and performance optimizations (responsive images).

## Context

Originally built as part of SNHU IT-649 (Interface Design for Web) to practice multi-page information architecture and CSS layout fundamentals.
