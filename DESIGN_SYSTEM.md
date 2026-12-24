# Design System

## Visual direction

The site is intentionally understated and derived from Samuel Platten's original artboard. Interior pages use plain text, generous empty space, and no decorative interface elements.

## Typography

- Primary typeface: local `ABCArealSuperfamilyVariable.ttf`, exposed as `ABCArealHub`
- Fallbacks: Arial, sans-serif
- Base size: 16px minimum
- Body leading: 1.45
- Titles, section names, years, and entries retain the base font rather than introducing a display hierarchy.

## Color

- Background: `#fffbcf`
- Text and links: `#aeab8b`
- Homepage name and CV titles: `#282422`
- Homepage link labels: `#aeab8b`

## Layout and spacing

- CV page uses a 16-column CSS grid with a maximum content width of 76rem.
- CV page uses a 16-column CSS grid with a maximum content width of 76rem.
- On wide screens, `Visual & Writing` and `Music` each occupy eight columns.
- Below 40rem, sections stack and span all 16 columns.
- Horizontal margin: 1.5rem minimum
- Desktop vertical page padding: 4rem
- Mobile vertical page padding: 2rem
- Structure is communicated through whitespace rather than rules, cards, or changes in type style.

## Responsive behavior

- CV sections sit side-by-side on wide screens and stack below 40rem.
- The homepage artboard has separate desktop and mobile text positions.
- Interior pages reduce vertical padding below 40rem.

## Interaction and accessibility

- Links remain underlined by the browser default.
- Pages use semantic headings and sections.
- The homepage provides a hidden semantic navigation equivalent to its SVG links.
- Content must remain readable without scripts.

## Content conventions

- CV categories are ordered `Visual & Writing`, then `Music`.
- CV entries are grouped by year in reverse chronological order.
- Events within a year are listed newest first.
- Dates use written month, day, and four-digit year.
