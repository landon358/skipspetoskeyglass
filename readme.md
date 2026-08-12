# Skip's Petoskey Glass — static demo site

Live: https://landon358.github.io/skipspetoskeyglass/

Flat, no build step. Open `index.html` directly or serve the folder:

    python3 -m http.server 8000 --directory .

## Structure

    index.html
    auto-glass.html
    residential.html
    commercial.html
    showroom.html
    gallery.html
    about.html
    contact.html
    assets/img/*.jpg
    .nojekyll

## Built to the demo build standard

- Complete stylesheet inlined in every page (`<style id="site-css">`); no external CSS, no @import.
- Nothing loads from another domain — system font stack, local images only.
- Every `onclick` handler (`dkMenu`) is defined inline in the same page (`<script id="site-js">`).
- Mobile drawer carries its closed state inline (opacity/visibility/pointer-events), opens via a single
  `data-open="open"` attribute plus one `!important` rule, and is forced closed above 1121px in CSS.
  Closes on the close button, on any drawer link, on Escape, and across the breakpoint (matchMedia).
- Body scroll locks with `body[data-lock="on"]`, never a style assignment.
- Breakpoints identical on every page: 1120/1121px (nav collapse) and 640px (small phone).
- All paths relative, all filenames lowercase with hyphens, no `<base>`.
- Fixed bottom call bar below 640px with matching `body` bottom padding.

## Not wired up

The quote form posts nowhere — point it at a form handler (or mailto) before launch.
Photos are the client's Google Business Profile and customer review uploads; confirm usage rights
for the customer-submitted ones before publishing.
