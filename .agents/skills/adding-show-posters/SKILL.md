---
name: adding-show-posters
description: Adds new show posters to the website (index.html and shows.html). Use when uploading posters to the site, adding new shows, or updating the shows pages.
---

# Adding Show Posters

Adds compressed `_web.jpg` poster images to `index.html` and `shows.html`, keeping everything in reverse chronological order (newest first).

## Prerequisites

Posters must already be compressed as `_web.jpg` files in `assets/posters/`. If not, use the `compressing-posters` skill first.

## Workflow

### 1. index.html — Featured posters grid

The homepage shows only the **4 most recent** posters in the "UPCOMING & RECENT SHOWS" section.

- Show the 4 newest posters in the grid (newest first). Use the square poster wrappers below where applicable.
- Update the `onclick="openPosterLightbox(N)"` indices to be 0–3.
- Update the `const posters = [...]` JS array to match those same 4 posters.
- Update the "VIEW ALL (N) →" link count to reflect the total number of shows.

### 2. shows.html — Full poster gallery

This page lists **all** posters in reverse chronological order.

- Add new poster entries at the top of the grid, following this pattern:
  ```html
  <div class="flex flex-col">
    <img src="assets/posters/poster-YYYY-MM-DD_web.jpg" alt="Show Month DD, YYYY" class="cursor-pointer hover:opacity-80 transition-opacity shadow-lg mb-2" style="aspect-ratio: 0.77;" onclick="openLightbox(N)" />
    <p class="text-sm font-semibold">Month DD, YYYY</p>
  </div>
  ```
- Re-index **all** `onclick="openLightbox(N)"` values sequentially from 0.
- Add the new posters to the top of the `const posters = [...]` JS array.

### Square and nearly square posters on both pages

Keep the full poster visible with `object-contain`. Use these wrappers for other nonstandard aspect ratios too.

- In `shows.html`, replace the grid image with the appropriate wrapper below and keep the date caption.
- In `index.html`, use the same wrapper with `openPosterLightbox(N)` and omit `shadow-lg mb-2`.

For **light artwork** (December 5, 2026), use the same `_web.jpg` for the background and foreground. Blur only the decorative span.

```html
<div class="relative overflow-hidden bg-white cursor-pointer hover:opacity-80 transition-opacity shadow-lg mb-2" style="aspect-ratio: 0.77;" onclick="openLightbox(N)">
  <span aria-hidden="true" class="absolute pointer-events-none" style="inset: -24px; background: url('assets/posters/poster-YYYY-MM-DD_web.jpg') center / cover; filter: blur(20px); opacity: 0.8;"></span>
  <img src="assets/posters/poster-YYYY-MM-DD_web.jpg" alt="Show Month DD, YYYY" class="relative w-full h-full object-contain" />
</div>
```

For **dark artwork** (August 1, 2026), keep the solid black background.

```html
<div class="bg-black cursor-pointer hover:opacity-80 transition-opacity shadow-lg mb-2" style="aspect-ratio: 0.77;" onclick="openLightbox(N)">
  <img src="assets/posters/poster-YYYY-MM-DD_web.jpg" alt="Show Month DD, YYYY" class="w-full h-full object-contain" />
</div>
```

## Checklist

- [ ] Poster `_web.jpg` file exists in `assets/posters/`
- [ ] Check each square poster wherever it appears. The full image stays sharp, with a blurred background for light artwork and black for dark artwork.
- [ ] index.html: 4 most recent posters in grid
- [ ] index.html: JS `posters` array updated
- [ ] index.html: "VIEW ALL (N)" count updated
- [ ] shows.html: New poster added to grid at correct position
- [ ] shows.html: All `openLightbox()` indices are sequential
- [ ] shows.html: JS `posters` array updated
