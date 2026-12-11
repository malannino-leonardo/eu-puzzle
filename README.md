# EU Puzzle

EU Puzzle is a browser game where you put the European Union back together. The 27 member states are cut along their real borders and scattered across the screen, and you drag each one into place. Pieces that share a border snap together when you drop them close enough.

## How to play

Drag countries with the mouse or a finger, zoom with the scroll wheel, and pan around the map. You can also select a piece and move it with the arrow keys (hold Shift for bigger steps), then press Enter or Space to try to snap it. When you place a country, the game shows its capital, population, and a short fact about it.

There are three difficulty levels:

- Easy shows the outline of the map as a guide and is forgiving about where you drop a piece.
- Medium removes the outline, so you have to know which countries border each other.
- Hard rotates every piece by 90, 180, or 270 degrees and needs more precise placement. Right-click a piece to rotate it, or use the rotate button on mobile.

There is also a quiz with four topics: what the EU is, how it works, the EU in daily life, and the EU agenda.

The game has music and sound effects, and it is available in English and Italian.

## Accounts

You can play as a guest. If you sign in with a magic link sent to your email, the game saves your best time on each difficulty, puts it on the leaderboard for that difficulty, and remembers your language setting. Your quiz results are saved to your account too.

## Running it locally

Install the dependencies and start the dev server:

```bash
npm install
npm run dev
```

Then open http://localhost:3000.

Accounts and leaderboards need a Supabase project. Copy `scripts/supabase-config.example.js` to `scripts/supabase-config.js` and fill in your project URL and anon key. The real config file is gitignored. On a host like Netlify, set `SUPABASE_URL` and `SUPABASE_ANON_KEY` as environment variables instead, and `npm run build` will generate the file. Without this config the game still runs in guest mode.

## Credits

Made during the 2025/2026 school year.
