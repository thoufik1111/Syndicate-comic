# Guardians Syndicate
Setup: `npm i`, copy `.env.example` to `.env`, run `supabase.sql` in Supabase, `npm run dev`. Deploy anywhere static (Vercel/Netlify; add an SPA rewrite to index.html).

## Where to drop your files (no code changes needed)
- Episode pages: `src/episodes/01/` ... `src/episodes/09/`. Name pages so they sort (`001.webp`, `002.webp`...). Optional cover: `cover.webp` in the same folder (else page 1 is the cover). WebP recommended, ~1200px wide.
- Volume II PDFs: `public/episodes/11/ep11.pdf`, `public/episodes/12/ep2.pdf`, then `public/episodes/13/ep13.pdf` ... `public/episodes/19/ep19.pdf`. Volume II posters: `src/assets/posters/ep11.jpeg` ... `ep19.jpeg` (PNG, JPG, and WebP are also supported).
- Volume III: PDFs are `public/episodes/21/ep21.pdf` through `public/episodes/29/ep29.pdf`, with matching posters `src/assets/posters/ep21.jpeg` through `ep29.jpeg`. View-count IDs use the same episode numbers.
- Masked Man spinoff: four episodes are complete. Place episode PDFs and posters in `public/spinoff - rampage/<episode>/`; view-count IDs use 101–104, separate from the numbered volume episodes.
- Hero / poster: `src/assets/hero.(jpg|webp)`. Social image: `public/og.jpg`.
- Character art: `src/characters/<slug>.webp` (slugs in `src/data.ts`, e.g. `alpha-void.webp`).
- Edit titles/descriptions/character facts in `src/data.ts`. Anything unfilled shows CLASSIFIED.

## Episode charts
Charts shows the top 10 episodes across both volumes and the Masked Man spinoff, sorted by their shared Supabase view counts. An episode enters the ranking when its poster is added; the list re-ranks from the latest counts when the charts page loads.
