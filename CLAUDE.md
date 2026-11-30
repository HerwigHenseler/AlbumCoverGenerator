# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Album Cover Generator (ACG): a single self-contained HTML page (`acg.html`) that builds a square JPEG cover from a music file's tags (artist, album) plus a dropped image, entirely in the browser. Code comments, the page's UI text and the README are in English. Keep that convention.

There is no build step, package manager, linter or test suite. Open `acg.html` in a browser to use it. `session_notes.md` documents how the page was built and tested and lists open points; update it along with feature changes.

## Architecture (inside the single `<script>`)

- **Compatibility:** ES5 only (no `let`/`const`, arrow functions, template strings, `fetch`, `TextDecoder`, `crypto.subtle`); CSS without grid/flexbox/custom properties. Target is roughly IE10+ and older Safari/Firefox.
- **Tag reading:** `readRange` reads file slices with `FileReader`; `readTags` dispatches by magic bytes to `readId3v2`/`parseId3v1`, `readMp4` (`©ART`/`aART`/`©alb`/`©nam`), `readFlac`, `readOgg` (Vorbis/Opus comments), `readWav` (ID3 chunk or `LIST/INFO`).
- **Cover:** `renderCover(canvas, image, artist, album, {size, background, black, font, artistSize, albumSize})` draws on an 800 grid scaled to `size`: 133px artist band, 533px image (fill + centred crop, no distortion), 133px album band, 2px lines. `splitAlbum` splits at a `\n` if present (the UI joins the two album fields `albumField`/`album2Field` that way), else puts `YYYY - Venue` / `YYYY-MM-DD - Venue` on two lines (ISO hyphens → en dashes).
- **Background:** five modes (radios `bgAuto`/`bgPhoto`/`bgProminent`/`bgBlack`/`bgCustom`, saved as `bgMode` `auto`/`photo`/`prominent`/`black`/`custom`); `currentBackground` returns `null` for the year-based colour, which `renderCover` then computes itself.
  - Based on year: `colorKey` (first four digits of the album, else the whole title) → `sha1Hex` (hand-written) → `titleToDarkColor` (hue/saturation from the hash, lightness 0.2, ported `hls_to_rgb`).
  - Average of photo: `averageColor(image, canvas)` draws the visible part of the photo (`cropRect`, shared with `drawCropped`) at ≤ 64 px and averages in linear light (gamma 2.2, alpha-weighted). It takes the canvas as a parameter so it can be tested in Node with a stub; the UI caches the result in `state.avgColor` (`photoColor`), reset in `loadImage`. `cropPixels` (shared with `prominentColor`) does the cropped, downscaled sampling.
  - Prominent in photo: `prominentColor(image, canvas)` skips dark pixels (brightest channel < `PROMINENT_MIN_VALUE` 80, unless fewer than `PROMINENT_MIN_SHARE` 5 % are lighter), sorts the rest into 8×8×8 colour boxes (3 bits per channel, alpha-weighted) and returns the linear-light average of the fullest box; cached in `state.promColor` (`photoProminentColor`), reset in `loadImage`.
  - Custom: `<input type="color">` (text field fallback for `#rrggbb`); the first switch starts from the year-based colour.
  - Text and lines are light grey or black, whichever has more WCAG contrast (`textColorFor`).
- **Cover embedding:** `embedCover(bytes, name, jpeg, w, h)` returns the new file as an array of `Uint8Array` parts; it removes existing pictures and keeps all other tags. MP3: rewrites the ID3v2 tag (v2.3/v2.4 frames kept as is, v2.2 converted to v2.3 via `ID3V22_IDS`, new `APIC`). FLAC: `PICTURE` block after STREAMINFO. M4A: `covr` in `moov/udta/meta/ilst` (created if missing), then `shiftChunkOffsets` fixes `stco`/`co64` by the size change (needed when `moov` precedes `mdat`). OGG/WAV throw. `zipParts` writes an uncompressed ZIP (UTF-8 names, `crc32`). The UI (`addEmbedFiles`/`runEmbed`) reads the files one after another and downloads one file directly or several as `<album>.zip`.
- **UI:** drop zones are labelled *Song* and *Photo*, plus *Music files* for embedding. `update()` re-renders on every change. Output resolution is a number input (`sizeField`, default 800, clamped 100–4000 by `readResolution`); font sizes use `readSize` (10–200). Settings are saved in `localStorage` key `acg.settings.v1`, every access wrapped in `try/catch`.
- Core functions are exported as `window.ACG`; DOM setup is skipped without `document`, so the logic can be run in Node (e.g. extract the `<script>` and run it in a `vm` context).

## Gotchas

- Commit directly on `main`; the user doesn't use branches for this repo.
- The Baloo Bhaijaan font is embedded as base64 `@font-face`. `fonts/BalooBhaijaan-Regular.ttf` is only the source; if it changes, regenerate the base64 block and check `BASELINE_OFFSET`. Its family name (`"Baloo Bhaijaan Regular"`) appears in four places: the `@font-face` rule, `.font-probe`, `FONT_FAMILY` and the `document.fonts.load` call; rename all of them together.
- The Floydian font (`fonts/floyd.TTF`, second popup entry) is embedded the same way. Its family `"Floydian"` appears in the second `@font-face` rule, `.font-probe-floyd`, `FLOYD_FAMILY` and a second `document.fonts.load` call; its baseline offset is `FLOYD_BASELINE_OFFSET` ((hhea ascent − descent) / 2 = 0.4465 em). It has no en dash, so ISO dates (`1977–01–27`) fall back to the next font for the dashes.
- `media/` holds the user's source photos (`media/<artist>/<year>.jpg`) plus sample audio files and `test.jpg`, handy for manual testing of tag reading and cover embedding. The page doesn't read this folder; the user drops files by hand.
