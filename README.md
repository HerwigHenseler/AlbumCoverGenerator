# Album Cover Generator (ACG)

A [single page](https://herwighenseler.github.io/AlbumCoverGenerator/acg.html) that creates a square album cover (JPEG) from a music file and a photo. Everything runs locally in the browser: no server, no installation, no other files. Nothing ever leaves your device.

![The ACG page with a song and a photo dropped in and the generated cover below](screenshot.png)

## Usage

1. Open [acg.html](https://herwighenseler.github.io/AlbumCoverGenerator/acg.html) in a browser.
2. Drop a music file onto the **Song** field (or click it and choose a file). Artist and album are read from the tags.
3. Drop a photo onto the **Photo** field, ideally with an aspect ratio of 3:2.
4. Adjust artist, album, font (two fonts are built in: Baloo Bhaijaan and Floydian), font sizes, output resolution and background color if needed.
5. Save with **Download cover**, or drag the cover straight to the desktop. The file name is `<music file>.jpg`.

## Embedding the cover into music files

Below the finished cover is the section **Add the cover to music files**:

1. Drop or choose one or more music files (MP3, M4A, FLAC).
2. Click **Download music files with cover**.

The cover is embedded into every file and replaces any existing cover; all other tags and the audio data stay unchanged. A single file is downloaded directly, several are delivered as a ZIP file named after the album title. OGG and WAV files are skipped.

## Cover layout

Drawn on an 800 grid and scaled to the chosen resolution (default 800 × 800 px):

- 133 px artist band at the top
- 533 px photo in the middle (fitted without distortion, overflow cropped evenly)
- 133 px album band at the bottom
- a light 2 px line between the bands

The album is entered in two fields, one per line on the cover; leave the second empty for a single line. When a music file is read, an album of the form `YYYY - Venue` or `YYYY-MM-DD - Venue` is split into date and venue automatically.

## Background color

- **Based on year** (default): a very dark tint computed deterministically from the year (the first four digits at the start of the album title). Same year → same color. If the title doesn't start with a year, the whole title is used.
- **Average of photo**: the average color of the part of the photo that is visible on the cover (averaged in linear light).
- **Prominent in photo**: the color that covers most of the visible part of the photo, ignoring dark areas such as a black stage or shadows. So it is one of the lighter colors that actually occur in the photo rather than a blend. If the photo is almost entirely dark, the dark areas count after all.
- **Black**: pure black.
- **Custom**: any color from the color picker.

The text color (light grey or black) adapts to the background so it stays readable.

The browser remembers the settings (background, font, sizes, resolution).

## Supported formats

- Music: MP3 (ID3v1/v2), M4A/AAC, FLAC, OGG Vorbis/Opus, WAV (ID3 or RIFF INFO)
- Photos: any format the browser can open
