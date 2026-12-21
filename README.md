# Chaos Chess

A mobile-first installable web chess sandbox.

## Run it
1. Extract the ZIP.
2. Host the folder on an HTTPS static host (for example GitHub Pages, Netlify, or Cloudflare Pages).
3. Open the hosted `index.html` in Chrome on Android.
4. Use Chrome's menu → **Install app** / **Add to Home screen**.

It will not install as a PWA from a `file://` URL. The first launch needs internet for chess.js and the Stockfish engine files. The service worker caches the app shell; external engine assets may still need internet on a first load.

## Controls
- **Chaos**: select one of your pieces, then tap any destination. It can move any distance, ignore check and replace the destination piece.
- **Classic**: standard legal chess moves.
- **Summon**: choose color and piece, tap Summon selected, then tap any square. Summoning replaces what was there.
- **Stockfish**: toggle the engine, choose your side, Elo slider and thinking time.
- **Undo / Reset / Flip**: board controls.

## Engine note
Stockfish 17.1 is loaded from jsDelivr. Stockfish's UCI Elo limiting is designed around its supported Elo range (roughly 1320–3190 in this build); lower slider values also reduce Skill Level, so the 100–1300 labels are approximate rather than calibrated ratings. Stockfish may reject positions that violate standard chess position requirements (for example, missing/multiple kings or otherwise invalid FEN). The custom sandbox still lets you create those positions, but the engine may not be able to reply until the board is restored to an engine-compatible position.
