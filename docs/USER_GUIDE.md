# Aurum user guide

Checked against Aurum **0.1.0**. Aurum is a local music player. This guide covers the Windows builds.

## Install

Get a file from the [releases page](https://github.com/duchuynguyen93/aurum/releases):

- `aurum-x.y.z-windows-x64-setup.exe`: installs for your user only, no administrator rights needed.
  A desktop icon is optional.
- `aurum-x.y.z-windows-x64-portable.zip`: unzip and run `aurum.exe`.

The binaries are not code-signed. If SmartScreen warns, choose **More info → Run anyway**.

## First run

1. Aurum shows **Your library is empty**. Click **Add a music folder** and pick one or more folders.
2. Aurum scans them. Progress is shown under **Settings**.
3. Browse **Albums**, **Artists** or **Tracks** from the sidebar.

Formats scanned: FLAC, MP3, M4A/AAC (including ALAC), Ogg Vorbis, WAV and AIFF
(`.flac .mp3 .m4a .aac .ogg .oga .wav .aif .aiff`).

Cover art comes from the file. If a track has none, Aurum looks for an image named `cover`, `folder`,
`front` or `album` (jpg, png or webp) next to it.

## Playing music

- **Tracks:** double-click a track to play the list from there.
- **Albums:** open an album, then press **Play** or **Shuffle**, or double-click a track.
- **Artists:** open an artist to see their albums.
- The bar at the bottom has shuffle, previous, play/pause, next, repeat (off → all → one), a progress
  bar you can drag, volume and mute.
- **Previous** restarts the current track if more than 3 seconds have played.
- Playback is gapless. Track ReplayGain tags are applied when present.
- Aurum supports media keys and the Windows media controls.
- The **Search** box filters what you see by name.

## Settings

- **Music folders:** **Add folder**, remove a folder with the trash icon, or **Rescan**. Removing a
  folder removes its tracks from the library. Your files are not touched.
- **Watch folders for changes:** **On** by default; Aurum rescans when files change.

Volume, shuffle, repeat, folders and the watch setting are remembered.

## Keyboard

| Key | Action |
|---|---|
| Space | play / pause |
| Ctrl+Right / Ctrl+Left | next / previous track |
| Ctrl+F | go to the search box |
| Esc | clear the search |
| Ctrl+, | open Settings |

Space and Ctrl+Left/Right do nothing while you are typing in the search box. On macOS builds from
source, use Cmd instead of Ctrl.

## Where your data is

Everything is in `%APPDATA%\aurum`:

| File | Contents |
|---|---|
| `settings.json` | folders, volume, shuffle, repeat, watch |
| `library.db` | the library index |
| `covers\` | cover image cache |
| `aurum.log` | log (restarted when it passes 2 MB) |

## Updating

Aurum has no built-in updater. Download the newer setup from the releases page and run it, or replace
the portable `aurum.exe`.

## Uninstall

Close Aurum, then uninstall it from Windows Settings → Apps. `%APPDATA%\aurum` is kept; delete it by
hand to reset the library. Your music files are never removed. For the portable version, just delete
the folder.

## Questions and problems

**Windows says the app is unrecognised.** The builds are not signed: **More info → Run anyway**.

**Some tracks or a whole folder are missing.** Check the file type is in the list above and that the
folder is listed under **Settings**, then press **Rescan**. The line under the buttons shows how many
files had errors.

**New files do not appear.** Make sure **Watch folders for changes** is **On**, or press **Rescan**.

**"Audio output unavailable".** Aurum could not open a sound device. Check that an output device is
connected and enabled in Windows, then restart Aurum.

**No cover art.** Embed it in the files, or put `cover.jpg` (or `folder`, `front`, `album`) in the
album folder, then **Rescan**.

**"Library database error".** Close Aurum, delete `%APPDATA%\aurum\library.db` (with `library.db-wal` and
`library.db-shm` if present) and start it again.
Your folders are kept in `settings.json` and are scanned again.

**Keyboard shortcuts stop working.** Click an empty area of the window to move the focus out of the
search box, or press Esc.
