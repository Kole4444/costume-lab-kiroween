# Design: Costume Lab

## Architecture
Single `index.html` with three parts: form markup, `<style>` block, `<script>` block. No modules, no bundler.

- `COSTUMES`: static array of 12+ costume objects
- `generate(occasion, scary, budget, group, materials)`: scores each costume (exact matches weighted) and returns top 3
- `render(list)`: builds suggestion cards into `#results`
- `toggleFav(id)`, `loadFavs()`, `saveFavs()`: localStorage handling
- `downloadChecklist(id)`: creates a Blob .txt download

## UI
- Dark gradient background (plum to near-black), orange accent, moon emoji
- Form on the left, results on the right (stack on narrow screens)
- Scariness slider 1-5 with live label (Friendly, Mild, Creepy, Haunted, Nightmare)
- Cards show: name, spookiness, difficulty, time, materials, steps, Save + Checklist buttons

## Data Model
Costume fields: `id, name, tagline, occasions[], scary (1-5), budget (low|medium|high), group (solo|pair|group), needs[], difficulty, timeMins, steps[], spookyTip`

## Error Handling
- Empty materials selection is allowed; scoring simply ignores material bonus
- LocalStorage unavailable falls back to in-memory favourites
