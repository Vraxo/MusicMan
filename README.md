<p align="center">
  <img src="assets/MusicMan.svg" width="96" alt="MusicMan logo">
</p>

<h1 align="center">MusicMan</h1>

Console app that builds and maintains a music library from a CSV track list. It downloads audio with
yt-dlp, converts it with ffmpeg, and embeds tags and cover art. On later runs, it reconciles the library
with the CSV: it finds missing or unreadable files, updates metadata, and moves files when their title
or album changes.

## 📋 Requirements

| Dependency | Purpose |
| --- | --- |
| [.NET SDK 11.0](https://dotnet.microsoft.com/download) | Build and run |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) | Downloading audio |
| [ffmpeg](https://ffmpeg.org/) | Conversion, trimming, looping |

The projects target .NET 11 and use C# 15.

Both tools must be on `PATH` or pointed to from the settings file. The default executable names
(`yt-dlp.exe`, `ffmpeg.exe`) target Windows.

## 🚀 First run

```bash
dotnet run --project MusicMan
```

The first run creates `Data/settings.json` and an empty `Music/base/tracks.csv`, then exits.
Add your tracks to the CSV (using the columns described below), make sure `yt-dlp` and `ffmpeg` are
available through `PATH` or the settings file, and run the command again. `Data/` and `Music/` are
relative to the application directory, not the current working directory (including when launched
through a shim). When using `dotnet run`, this is the build output directory under
`artifacts/bin/MusicMan/`.

The application waits for a keypress before closing, including after the first-run setup.

## 🎧 Modes

| Command | Behavior |
| --- | --- |
| `dotnet run --project MusicMan` | Sync the library: download missing tracks, repair broken files, update tags and covers |
| `dotnet run --project MusicMan -- process` | Manually process one `.flac` from `Data/`: optional tempo change and trim, written as `<name>_processed.flac` |
| `dotnet run --project MusicMan -- playlist` | Write one `.m3u` playlist per tag into `Music/tracks/` |

`process` prompts for a file, a tempo percentage, and a trim range (`00:15-01:30` or `15-90`).

## 📄 Track database

The database is a CSV file with a header row. Column order does not matter, but column names do.
Fields containing commas or quotes must be quoted as usual.

| Column | Description |
| --- | --- |
| `source` | URL passed to yt-dlp. Also stored in the file's Comment tag, so renamed or moved files are recognized |
| `title` | Track title, used as the output file name |
| `artist` | Performer tag |
| `album` | Album tag and the subfolder name under `Music/tracks/` |
| `date` | Release date (e.g. `2024-03-01`). Stored in full where supported (`.opus`, `.ogg`, `.flac`, `.m4a`, `.wav`, ID3v2.4); year-only tags such as ID3v2.3 store the 4-digit year |
| `track_number` | Track number tag |
| `album_artist` | Album artist tag |
| `composer` | Composer tag |
| `cover` | Image file name inside `Music/covers/`. Blank means `<title>` plus the thumbnail's extension; `none` embeds no cover |
| `range` | Trim points separated by `;`, e.g. `00:15;01:30`. Leave blank for the full track |
| `tempo` | Speed in percent: `110` is 10% faster, `95` is 5% slower |
| `loop` | Repeat count. Blank or `1` means no looping |
| `tags` | Semicolon-separated list, written as genres and used to generate playlists |

```csv
source,title,artist,album,date,track_number,album_artist,composer,cover,range,tempo,loop,tags
https://www.youtube.com/watch?v=aaaaaaaaaaa,Opening Theme,Example Artist,First Album,2024-03-01,1,Example Artist,Someone Else,opening.png,00:00;01:30,100,2,Favorites;Live
https://www.youtube.com/watch?v=bbbbbbbbbbb,Second Track,Example Artist,First Album,2024-03-01,2,,,,,,,Favorites
```

## ⚙️ Settings

`Data/settings.json` is created with defaults on first run. Relative paths in settings are resolved
against the application directory; absolute paths are used as given. Existing data in a former
working directory is not moved automatically.

| Key | Default | Description |
| --- | --- | --- |
| `DatabaseDir` | `Music/base` | Folder containing `tracks.csv` |
| `BaseDataDir` | `Music/tracks` | Library root for audio files and playlists |
| `CoversDir` | `Music/covers` | Cover art folder |
| `YtDlpExe` | `yt-dlp.exe` | yt-dlp executable name |
| `YtDlpDir` | `""` | Folder containing yt-dlp; blank searches `PATH` |
| `FfmpegExe` | `ffmpeg.exe` | ffmpeg executable name |
| `FfmpegDir` | `""` | Folder containing ffmpeg; blank searches `PATH` |
| `CookiesBrowser` | `firefox` | Browser to read cookies from. Set to `""` to use `CookieFile` instead |
| `CookieFile` | `Data/cookies.txt` | Cookie file, used when `CookiesBrowser` is empty |
| `PreservePitchWhenChangingTempo` | `false` | `false` resamples, so pitch changes with speed; `true` keeps the pitch |
| `DelayBetweenDownloadsMs` | `2500` | Pause after each successful download |
| `CoverFit` | `Original` | Shape of newly downloaded thumbnails: `Original`, `SquareCrop`, or `SquarePad` |
| `CoverSize` | `640` | Edge length of a fitted square cover in pixels; `0` keeps the source resolution |
| `CoverPadColor` | `0x101010` | Background colour used by `SquarePad` |

If yt-dlp cannot read browser cookies, export a `cookies.txt` instead: set `CookiesBrowser` to `""`
and place the file at `CookieFile`.

### 🖼️ Cover art shape

Covers come from the source thumbnail, which is usually 16:9, while most players show covers as a
square. `CoverFit` decides what happens to a newly downloaded thumbnail before it is written to
`Music/covers/`:

| Value | Result |
| --- | --- |
| `Original` | Stored untouched. Default, and the only value that keeps every pixel of the frame |
| `SquareCrop` | Centred square crop, then scaled to `CoverSize`. Sharp edges, but the sides are lost — text or logos near the frame edge can disappear |
| `SquarePad` | Scaled down to fit a `CoverSize` square and letterboxed on `CoverPadColor`. Nothing is cropped, but the image is smaller and gets bars |

With `CoverSize` set to `0`, the image is squared off at its own resolution instead of being scaled
to a fixed edge length.

Fitting runs once, while the thumbnail is still in the temporary download folder, so the file in
`Music/covers/` is exactly what gets embedded in the audio file. Existing covers are never
re-processed, and covers you place yourself are left alone: to re-fit an existing cover, delete the
file (or change the `cover` column) so it is downloaded again. If ffmpeg cannot fit an image, the
original thumbnail is kept and a warning is printed. Fitting applies to `.png`, `.jpg`, and `.jpeg`
covers; any other format (a WebP thumbnail, for example) is stored as downloaded.

## 📁 Output layout

```
Data/
  settings.json
  cookies.txt            (optional)
Music/
  base/
    tracks.csv
  covers/
    opening.png
  tracks/
    First Album/
      Opening Theme.opus
    Favorites.m3u
```

## 🔄 How a sync works

1. Read `Music/base/tracks.csv` and check for tracks that would share an output path after filename
   cleanup. This check ignores case. If any paths collide, sync stops before moving or downloading
   tracks and prints the conflicting paths and CSV line numbers. Edit the album or title, or remove
   duplicate rows, and run sync again.
2. Scan the library and match files by the source URL in their Comment tag, moving files whose album
   or title changed.
3. Compare tags and cover art with the CSV. Up-to-date files are skipped, metadata mismatches are
   fixed in place, and unreadable files are deleted and downloaded again.
4. Download missing tracks, retry a failed download once, convert and tag the audio, then move it into
   `Music/tracks/<album>/`.
5. Print a summary of downloaded, updated, failed, and up-to-date tracks.

## 🛠️ Build and test

`MusicMan.slnx` at the repository root groups both projects, so `dotnet build` and `dotnet test` work
without arguments. The commands below build one project at a time.

```bash
dotnet build MusicMan/MusicMan.csproj
dotnet test MusicMan.Tests/MusicMan.Tests.csproj
```

Tests cover CSV parsing, file name handling, and the generated yt-dlp/ffmpeg arguments. They need no
network access or media files. Build output goes to `artifacts/`, and warnings are treated as errors.

| Folder | Contents |
| --- | --- |
| `MusicMan/Stages` | Fetching, processing, and storage steps |
| `MusicMan/Orchestration` | Queue handling, library scanning, cover art |
| `MusicMan/Infrastructure` | Settings, logging, process execution, paths |
| `MusicMan/Core` | Settings and track models |
| `MusicMan.Tests` | xUnit tests |

## ⚠️ Limitations

- `range`, `tempo`, and `loop` are applied while downloading. Editing them for an existing file does
  not re-render it; delete the file to force a fresh download.
- Tag comparison is strict, so edits made in another tag editor are overwritten on the next run.
- Downloads run one at a time, with a delay between them.
- Only download content you have the rights to, and follow the terms of the sites you download from.
