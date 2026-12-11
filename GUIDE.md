# Quick Guide (flat version: all files in one folder)

## Replace the placeholder images
Every picture sits next to `index.html`. Save your photo with the SAME filename (e.g. `profile.jpg`) and upload it to replace the placeholder. No code changes needed. Tip: crop photos to a square for the best fit.

## Change your Facebook link
In `index.html`, find `<!-- TODO: replace the link below -->` and put your profile URL inside `href="..."`.

## Demo cheat sheet
- `<section id="about">` and `<a href="#about">`: the id and the link match, so clicking scrolls there.
- `<ol>` timeline: ordered list because the order matters. The line and dots are CSS (`border-left` and `::before`).
- `:root { --charcoal: ... }` CSS variables: change one color, the whole site updates.
- `display: grid` with `repeat(auto-fit, minmax(210px, 1fr))`: cards rearrange to fit any screen.
- `display: flex`: lines up the navigation links in a row.
- `@media (min-width: 800px)`: rules that only apply on tablets and computers (responsive design).
- `position: sticky`: keeps the nav bar visible while scrolling.
- `scroll-behavior: smooth`: smooth scrolling.
- `:hover` + `transition`: the subtle hover effects.
- `object-fit: cover`: crops a photo to fill its box without stretching.
- `script.js`: opens the phone menu and highlights the current section.
