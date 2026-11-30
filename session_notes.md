# Session notes – ACG browser page (updated 2026-11-30)

## Goal

One self-contained HTML file (`acg.html`), no backend, plain JavaScript that also runs in older browsers. You drop a music file and an image, the page draws an album cover, and you can download it or embed it into music files.

The page started as a browser counterpart to the Python CLI `acg.py`. **The Python code has since been removed** (commit `6cf0175`); the HTML page is now the only program.

## History

| Commit | Change |
| --- | --- |
| `1b49b24` "HTML-Seite" | First version of `acg.html` |
| `cd6ffe0` "Farbe aussehen" | Background colour from the year, custom colour, etc. |
| `a3cccb4` | Output resolution: number field instead of a popup |
| `6cf0175` | Python code (`acg.py`, tests, `requirements.txt`, `run.sh`) removed; README and CLAUDE.md rewritten for the page |
| `06e3dbf`, `23e4ff5`, `eb79d9c` | Embedding the cover into music files; code comments translated to English; images and sample files moved to `media/`; cleanup |
| `27ea7cd`, `a8d69b5`, `a5c5345` | Background option *Average of photo*; UI label tweaks by the user ("Background color", "Custom", "Song"/"Photo" zones, new album placeholder, image hint); README translated to English; moved to GitHub with GitHub Pages links (version 1.0) |
| `ff17217` | Album entered as two separate lines (version 1.0.1) |
| not yet committed | **Version 1.1:** background option *Prominent in photo* (dominant colour of the visible crop, ignoring dark areas); labels of the size/resolution fields right-justified; embedded font Floydian as second font choice |

## Page layout (top to bottom)

1. Title and a short description
2. Two drop zones side by side: **Song** (music file) and **Photo** (ideally aspect ratio 3:2)
3. **Artist** field, *Artist size*, **Font** popup; below it **Album** field, *Album size*, **Output resolution** number field
4. **Background color** choice: Based on year / Average of photo / Prominent in photo / Black / Custom plus colour picker
5. Status line
6. The generated cover, a drag hint and a **Download cover** button
7. **Add the cover to music files**: drop zone for several files, file list with status, **Download music files with cover** and **Clear list**

On phones (width ≤ 600 px) everything stacks in one column.

## Features

- **Drop zones** (click to choose a file also works):
  - Music file: MP3, M4A, FLAC, OGG/Opus, WAV. Anything else dropped there is silently ignored.
  - Image: any image format the browser can open.
  - Files dropped elsewhere on the page are ignored, and dragging the generated cover onto a zone does nothing.
  - The two top zones always have the same height (`equalizeZones()`, a script rather than flexbox for older browsers). When stacked on phones they keep their natural heights.
- **Tag reading in JavaScript**, reading only the parts of the file it needs:
  - MP3: ID3v2.2/2.3/2.4 (Latin-1, UTF-16, UTF-8, unsynchronisation), falling back to ID3v1
  - M4A/MP4: `©ART`, `aART`, `©alb`, `©nam` (moov → udta → meta → ilst)
  - FLAC, OGG Vorbis, Opus: Vorbis comments (packets spanning several Ogg pages are handled)
  - WAV: embedded ID3 chunk or RIFF `LIST/INFO`
  - Missing tags: artist → album artist; album → `Single: <title>`; otherwise "Unknown Artist" / "Unknown Album"
- **Editable fields** for artist and album, filled from the tags. The cover redraws as you type. The album has two fields (`albumField`, `album2Field`), one per line on the cover: `setAlbumFields` fills them from the tag via `splitAlbum`; `currentMeta` joins a non-empty line 2 with `\n`, which `splitAlbum` treats as an explicit split, so the cover shows exactly what is in the two fields. Line 2 empty → one line.
- **Font popup:** default is the embedded Baloo Bhaijaan; second entry is the embedded Floydian (`fonts/floyd.TTF`, ~47 KB, no en dash glyph). Both embedded entries carry a fixed `baseline` offset in em. It also offers common system fonts, listed only if installed (`fillFontSelect()` compares text widths), plus generic sans-serif/serif/monospace.
- **Font size fields:** *Artist size* (default 80) and *Album size* (default 40), in px on the 800 grid, limited to 10–200; empty or invalid means the default. Text that is too wide is shrunk to fit.
- **Output resolution:** a number field (`sizeField`), default 800, clamped to 100–4000 by `readResolution()`; the cover is square. It redraws on `change` (Enter, leaving the field, spinner arrows), not on every keystroke, so typing "1500" doesn't render at 1 and 15 px along the way. Everything is drawn on an 800 grid and scaled with a canvas transform.
- **Layout:** 133 px artist band, 533 px image, 133 px album band, 2 px lines at y = 133–134 and 666–667 (800 grid). The image fills its area without distortion; overflow is cropped evenly. An album of the form `YYYY - Venue` / `YYYY-MM-DD - Venue` is shown on two lines, with ISO hyphens turned into en dashes; an album containing `\n` is split there instead.
- **Background:**
  - *Based on year* (default): SHA1-based dark tint of the year (see below)
  - *Average of photo*: the average colour of the visible (cropped) part of the photo (`averageColor`, see below)
  - *Prominent in photo*: the dominant colour of the visible part (`prominentColor`, see below)
  - *Black*
  - *Custom*: a colour picker. Picking a colour selects this option. The first switch starts at the current year-based colour. Browsers without `<input type="color">` show a text field for `#rrggbb`.
- **Text colour adapts:** text and lines are light grey (240) or black, whichever has the higher WCAG contrast (switch at a relative luminance of about 0.18).
- **Remembered settings:** background mode, custom colour, font (by name), artist size, album size and output resolution are saved in `localStorage` (key `acg.settings.v1`) and restored on load. Every access is wrapped in `try/catch`.
- **Cover download:** `<music file name>.jpg` (`cover.jpg` without a music file), JPEG quality 0.75. The cover can also be dragged to the desktop (Chrome/Edge via `DownloadURL`; IE via `msSaveBlob`).
- **UI and code language:** English UI text, code comments and README (the README was German until 2026-11-30).

### How the automatic background colour is computed

1. **Key:** the first four digits at the start of the album (`colorKey()`), e.g. `1977-01-27 - Festhalle, Frankfurt` → `1977`. Without a leading year, the whole album text is used (empty becomes `default`).
2. SHA1 of the key's UTF-8 bytes (hand-written ES5 `sha1Hex`).
3. Hue = first 8 hex digits mod 360; saturation = 0.12 + (next 4 hex digits mod 40) / 400; lightness 0.2.
4. HLS → RGB (port of Python's `colorsys.hls_to_rgb`), × 255, truncated.

Examples: `1977-01-27 - …` and `1977-03-17 - …` → (47, 44, 57); `1994 - Salford` → (48, 60, 41).

### How the photo's average colour is computed

`averageColor(image, canvas)` draws only the part of the photo visible on the cover (`cropRect`, the same rectangle `drawCropped` uses) scaled down to at most 64 px per side, reads the pixels with `getImageData` and averages them in linear light (sRGB values raised to 2.2, averaged, raised back to 1/2.2), weighted by alpha so transparent pixels don't count. A plain average of the sRGB values would come out too dark. The UI caches the result in `state.avgColor` (`photoColor()`) and resets it when a new image is loaded. The setting is saved as `bgMode: 'photo'`. The cropping and downscaling live in `cropPixels`, shared with the prominent colour.

### How the photo's prominent colour is computed

`prominentColor(image, canvas)` takes the same downscaled crop (`cropPixels`) and first drops dark pixels, those whose brightest channel is below `PROMINENT_MIN_VALUE` (80), so a black stage or night sky doesn't win over the lighter subject; if less than `PROMINENT_MIN_SHARE` (5 %) of the crop is lighter than that, all pixels are used. It then sorts the remaining pixels into one of 8×8×8 = 512 colour boxes (top 3 bits of R, G and B), weighted by alpha. The fullest box wins; the result is the linear-light average of the pixels in that box, so it is a colour that really occurs in the photo instead of a blend (a photo that is 60 % red and 40 % blue gives red, where the average gives purple). Coarse boxes keep slightly different shades of one area together. The UI caches it in `state.promColor` (`photoProminentColor()`), reset when a new image is loaded; saved as `bgMode: 'prominent'`.

## Embedding the cover into music files

Shown below the cover once one exists.

- **Adding files:** drop or choose several files. Each appears in the list with name, size and status (ready, waiting, processing, cover added, or the error). The same file (name + size) isn't added twice. **Clear list** empties it (not while processing).
- **Processing:** clicking **Download music files with cover** takes the current cover (canvas → JPEG 0.75, at the chosen resolution) and processes the files one after another (`runEmbed`), each read completely with `readRange`, so only one file is in memory at a time.
- **Result:** one successful file downloads directly under its original name. Several are packed into an uncompressed ZIP named after the album title (characters not allowed in file names removed; fallback `music with cover.zip`). Duplicate names inside the ZIP get a suffix such as "(2)". The download starts automatically; a "Save … again" link stays on the page in case the browser blocked it. IE uses `msSaveBlob`.
- **What changes in the files:** all existing pictures are removed and the new cover is added as front cover. All other tags and the audio data stay unchanged.

| Format | How (`embedCover`) |
| --- | --- |
| MP3 | Rewrites the ID3v2 tag. v2.3/v2.4 frames are copied as they are (APIC dropped, extended header dropped), v2.2 frames are converted to v2.3 via `ID3V22_IDS` (unknown ones such as `PIC` dropped). New `APIC` frame (Latin-1, `image/jpeg`, type 3). No padding. MP3s without a tag get a new v2.3 tag. v2.3 with global unsynchronisation is de-unsynchronised; v2.4 with global unsynchronisation is refused. |
| FLAC | Removes `PICTURE` blocks and inserts a new one (type 3, with width/height) right after STREAMINFO; the last-block flag is set again. A leading ID3 tag is kept. |
| M4A/MP4 | Replaces `covr` in `moov/udta/meta/ilst` (data type 13 = JPEG); missing `udta`/`meta` (with an `mdir` `hdlr`)/`ilst` are created. The size change of `moov` is applied to all `stco`/`co64` entries pointing at or after the old `moov` start (`shiftChunkOffsets`), which matters because iTunes files have `moov` before `mdat`. Fragmented MP4 (`moof`) is refused. |
| OGG, WAV | Refused with a message ("OGG files are not supported." / "WAV files cannot hold cover art."). |

`zipParts` writes ZIP entries with method 0 (stored), UTF-8 file names (flag bit 11), local headers, central directory and end record; `crc32` is table-based. ZIP64 isn't supported (limit 4 GB).

## Code structure (inside the single `<script>`)

- Byte/text helpers: `str4`, `be32`, `le32`, `synchsafe`, UTF-8/UTF-16/Latin-1 decoders, `concatBytes`
- `readRange(file, start, end, cb)`: reads one slice of the file with `FileReader`
- Tag readers: `readId3v2`/`parseId3v2`/`parseId3v1`, `readFlac`, `readOgg`, `readMp4`, `readWav`, dispatched by `readTags` based on the first bytes
- `resolveMeta`, `splitAlbum`, `sha1Hex`, `hlsToRgb`, `titleToDarkColor`, `colorKey`, `albumColor`
- Drawing: `cropRect`, `drawCropped`, `drawCentered`, `baselineOffset`, `luminance`/`textColorFor`, `cropPixels`, `averageColor`, `prominentColor`, `renderCover(canvas, image, artist, album, { size, background, black, font, artistSize, albumSize })`
- Embedding: `embedCover(bytes, name, jpeg, width, height)` → array of `Uint8Array` parts; `embedMp3`, `embedFlac`, `embedMp4` (`mp4Boxes`, `makeBox`, `rebuildBox`, `shiftChunkOffsets`); `crc32`, `zipParts`
- UI: `saveSettings`/`restoreSettings`, `handleFiles(files, kind)` with kinds `audio`/`image`/`embed`, `loadAudio`, `loadImage`, `equalizeZones`, `photoColor`, `currentBackground`, `readSize`, `readResolution`, `fillFontSelect`, `update`; embedding UI `addEmbedFiles`, `clearEmbed`, `coverBytes`, `zipFileName`, `uniqueName`, `offerDownload`, `runEmbed`
- Exported as `window.ACG`: `readTags`, `resolveMeta`, `splitAlbum`, `sha1Hex`, `titleToDarkColor`, `colorKey`, `albumColor`, `renderCover`, `averageColor`, `prominentColor`, `FONTS`, `embedCover`, `crc32`, `zipParts`. The DOM setup is skipped when there is no `document`, so the logic can run in Node.

## Compatibility choices

- ES5 only: no `let`/`const`, arrow functions, template strings, `fetch`, `TextDecoder` or `crypto.subtle`. Promises only through `document.fonts.load` when it exists.
- Uses `FileReader` + `Blob.slice`, `Uint8Array`, canvas, `Blob`/`URL.createObjectURL` for the downloads. Target: roughly IE10+, older Safari and Firefox.
- CSS without grid, flexbox or custom properties.

## Files

- `acg.html` – the program
- `media/` – the user's source photos (`media/<artist>/<year>.jpg`, `media/<artist>.jpg`), sample audio files (`2-03 Have A Cigar.m4a`, `2-02 Fat Old Sun.mp3` with an ID3v2.2 tag, `1994 - Salford.m4a`, `2013 - Live in Neu Isenburg, Germany.m4a`) and `test.jpg`. The page doesn't read this folder.
- `fonts/BalooBhaijaan-Regular.ttf` – source of the embedded font. If it changes, regenerate the base64 block and check `BASELINE_OFFSET`.
- `fonts/floyd.TTF` – source of the embedded Floydian font (hhea ascent 1150, descent 257 per 1000 units → `FLOYD_BASELINE_OFFSET` = (1.15 − 0.257) / 2 = 0.4465 em). If it changes, regenerate its base64 block too.
- `README.md` (English, shows `screenshot.png`), `CLAUDE.md`

## How it was tested

The test scripts lived in the session scratchpad only; there is no test suite in the repo.

- **Tag reading and colours (first session):** a Node harness ran the page's `<script>` in a `vm` context with a stub `FileReader` and checked the sample files plus generated FLAC, OGG (multi-page comments), Opus, WAV and MP3 variants against mutagen. The colours matched the old Python version.
- **Cover rendering (first session):** headless Firefox, compared with the old `acg.py` output, different image aspect ratios, all sizes, fonts, remembered settings, layout on desktop and phone width.
- **Embedding, in Node:** `embedCover` on all four samples and on generated files: FLAC (made with `afconvert`), M4A without tags, MP3 converted to ID3v2.4 with mutagen, and files that already had a cover (re-embedding).
  - mutagen: all other tags identical, exactly one cover, equal to the inserted JPEG; FLAC picture 800×800, type 3, STREAMINFO MD5 unchanged.
  - Audio decoded with `afconvert` to PCM: bit-identical to the original for every file, including M4A files where `moov` sits before `mdat` and the chunk offsets had to move.
  - The ZIP from `zipParts` passes `unzip -t`.
- **Embedding, in headless Firefox:** a harness page loaded `acg.html` in an iframe via a local `http.server`, dropped files with `DataTransfer` + `DragEvent`, captured the download link and posted the result back to the server.
  - Cover created from `2-03 Have A Cigar.m4a` + `test.jpg`.
  - Embed list: M4A, MP3, a fake OGG and a JPEG dropped, then the MP3 again → 3 entries (JPEG ignored, duplicate ignored).
  - Result: ZIP named `1977-01-27 - Festhalle, Frankfurt, 2 source RMCH.zip` with two files; OGG skipped with its message; status and "Save … again" link correct. The files inside have their tags, an 800×800 cover and unchanged audio.
  - **Clear list** empties the list and hides the buttons; a single MP3 then downloads directly under its own name.
  - Screenshot of the page with the new section looked right.
- **Average of photo:** `averageColor` checked in Node with a stub canvas (one red and one blue pixel → (186, 0, 186), the linear-light mix; a 1000×1000 image is sampled from the centred 1000×666 crop, a 3000×1000 image from the centred 1501×1000 crop, both drawn at 64×43). Not yet tried in a browser.
- **Prominent in photo:** `prominentColor` checked in Node with a stub canvas (60 % pixels around (200–209, 30, 30), 40 % (20, 40, 220)) → (205, 30, 30), while `averageColor` on the same data gives (162, 34, 146). With 70 % near-black (10, 8, 12), 20 % orange (230, 140, 40) and 10 % blue → orange; with 80 % near-black and 20 % dark red (50, 20, 20), everything is dark → falls back to near-black. Not yet tried in a browser.
- **Not tested:** real drag and drop from Finder, the download button and automatic download in an interactive browser, Safari, older browsers, very large files (memory), the text-field fallback for the colour picker.

## Open points / ideas

- Try *Average of photo* and *Prominent in photo* in a browser with real photos; tune `PROMINENT_MIN_VALUE` if needed.
- OGG embedding (base64 `METADATA_BLOCK_PICTURE` in the Vorbis comment, which means re-paginating the Ogg stream and recalculating page CRCs).
- Use cover art already embedded in the dropped music file as the image.
- MP3: the rewritten ID3 tag has no padding, so the next tag edit in another program may have to rewrite the whole file.
