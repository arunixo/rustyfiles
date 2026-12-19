<p align="center">
  <b>English</b>
</p>

<img alt="rustyfiles: a file manager that never freezes, drawn as a rustyfiles window on a folder of 100,000 files, opened in 105 ms" src="docs/readme/cover.png" width="100%">

<p align="center">
  <b>A file manager that never waits on the disk.</b><br>
  Tabs, dual panes, archives that open like folders and a preview on <kbd>Space</kbd>.<br>
  Written from scratch in Rust — this build targets <b>Linux</b>.
</p>

<p align="center">
  <a href="https://github.com/arunixo/rustyfiles/releases/latest"><img alt="Latest version" src="https://img.shields.io/github/v/release/arunixo/rustyfiles?label=download&labelColor=232326&color=ff6a1a"></a>
  <img alt="Linux x86_64 and ARM64" src="https://img.shields.io/badge/Linux-x86_64_%7C_ARM64-3d3d44?labelColor=232326">
  <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-3d3d44?labelColor=232326"></a>
</p>

<p align="center">
  <a href="https://github.com/arunixo/rustyfiles/releases/latest/download/rustyfiles-1.3.1-amd64.deb"><img alt="Download the .deb" src="https://img.shields.io/badge/Download_.deb-FF6A1A?style=for-the-badge"></a>
  <a href="https://github.com/arunixo/rustyfiles/releases/latest/download/rustyfiles-1.3.1-linux-x86_64.tar.gz"><img alt="Download the tar.gz" src="https://img.shields.io/badge/Download_tar.gz-232326?style=for-the-badge"></a>
</p>

> This is a Linux-first fork of [gelenmedya/rustyfiles](https://github.com/gelenmedya/rustyfiles)
> (MIT). The upstream project ships Windows and macOS builds; this fork keeps the code, the
> stability work and the version line, and publishes **Linux** binaries instead. Features are
> unchanged — nothing here adds or removes capability, it only makes the same program installable
> on a Linux desktop.

---

## Install

### Ubuntu, Debian, Linux Mint, BackBox (.deb)

```bash
wget https://github.com/arunixo/rustyfiles/releases/download/v1.3.1/rustyfiles-1.3.1-amd64.deb
sudo dpkg -i rustyfiles-1.3.1-amd64.deb
```

If `dpkg` reports missing dependencies, let apt finish the job:

```bash
sudo apt-get install -f
```

Then start it from your application menu (**rustyfiles**) or a terminal:

```bash
rustyfiles
```

BackBox Linux is Ubuntu-based, so the same `.deb` works there. On an older release whose glibc is
below 2.35, use the tar.gz below or build from source — the `.deb` is built on Ubuntu 22.04
libraries for exactly this reason.

### Any other distribution (tar.gz)

```bash
wget https://github.com/arunixo/rustyfiles/releases/download/v1.3.1/rustyfiles-1.3.1-linux-x86_64.tar.gz
tar -xzf rustyfiles-1.3.1-linux-x86_64.tar.gz
cd rustyfiles-1.3.1-linux-x86_64
./rustyfiles
```

The archive holds the `rustyfiles` binary, its `directlook` preview helper, the licence and this
readme. Nothing is written outside your home folder: settings live in `~/.config/rustyfiles/`
(override with `RUSTYFILES_CONFIG_DIR`), and a copy run from anywhere needs no installation.

ARM64 machines take `rustyfiles-1.3.1-arm64.deb` or
`rustyfiles-1.3.1-linux-aarch64.tar.gz` from the same release page.

### Dependencies the binaries expect

The `.deb` declares them, so apt installs them for you. The tar.gz needs the same libraries from
your distribution: `libxkbcommon0`, `libxkbcommon-x11-0`, `libxcb-xkb1`, `libfontconfig1`,
`libfreetype6` and the Wayland client libraries (`libwayland-client0`, `libwayland-cursor0`,
`libwayland-egl1`). On Debian/Ubuntu:

```bash
sudo apt-get install libxkbcommon0 libxkbcommon-x11-0 libxcb-xkb1 libfontconfig1 libfreetype6 \
  libwayland-client0 libwayland-cursor0 libwayland-egl1
```

### Build from source

```bash
sudo apt-get install build-essential pkg-config libxcb1-dev libxkbcommon-dev \
  libxkbcommon-x11-dev libxkbregistry-dev libfreetype-dev libfontconfig1-dev libwayland-dev
git clone https://github.com/arunixo/rustyfiles.git
cd rustyfiles
cargo build --release --locked -p rf-app
./target/release/rustyfiles
```

Rust 1.85 or newer is required (the workspace uses the 2024 edition). `--locked` builds exactly
the versions in `Cargo.lock`, which is what the release binaries are built from.

### Uninstall

```bash
sudo apt-get remove rustyfiles        # .deb install
# tar.gz install: delete the folder you extracted
```

---

## How fast

A folder of 100,000 files opens in **101 ms** while rustyfiles runs in the background, and in
**237 ms** from a cold start. Opening folders, the name index, the preview and the archive reader
are the same code on Linux as everywhere else — the numbers below were measured by the upstream
project on its own benchmark machine, and the in-app test lets you check them on yours
(Settings › Speed test).

<details>
<summary><b>The measurements worth knowing</b></summary>

#### Opening a folder

| Folder | rustyfiles, in the background | rustyfiles, from scratch | Double Commander |
|---|--:|--:|--:|
| Empty folder | **52 ms** | 180 ms | 544 ms |
| 1,000 files | **52 ms** | 195 ms | 590 ms |
| 10,000 files | **55 ms** | 216 ms | 589 ms |
| 100,000 files | **101 ms** | 237 ms | 1,395 ms |
| Memory with 100,000 files listed | 52 MB | 63 MB | 140 MB |

#### Search by file name

The name index answers from memory: 3.6 million entries searched for a name in **0.38 s**. The
index stores each different name once — 4.8 million entries with 490 thousand different names
take 61 MB — and a folder watcher keeps it current while the program runs.

#### Preview with Space (DirectLook)

| File | Content ready, from the key press |
|---|--:|
| JPEG, 3840 × 2160 | 24–86 ms |
| Source code, syntax-highlighted | 23–44 ms |
| 7z archive (contents listed) | 19–31 ms |
| MP3 (tags, lyrics) | 27–32 ms |
| H.264 video, 1080p | first frame in 146–185 ms |

#### Archives

Reading RAR with [rarchive](https://github.com/gelenmedya/rarchive), the pure-Rust engine built
into rustyfiles: a 1.3 GB archive with a 32 MB dictionary is read in **0.28 s** against UnRAR's
2.79 s — ten times faster, on any platform.

</details>

## What it does

- **Browsing.** Tabs you can drag out into a window, saved sessions, dual pane, Details, grid,
  list, column and Photos views, grouping, a preview pane, colour tags, the Shelf, network
  shares, FTP and SFTP.
- **Files.** Undo and redo, bulk rename, folder sizes on demand, disk usage with a treemap,
  drag and drop with other apps.
- **Archives.** ZIP, 7z, RAR, tar and ISO open like folders; ZIP, 7z and tar can be edited
  inside.
- **Convert.** Right-click › Convert turns pictures, sound, video, documents, tables and
  archives into other formats, next to the originals. `rustyfiles convert <files> --to <format>`
  does the same from a terminal.
- **Search.** A name index of your drives, and quick search (<kbd>Alt</kbd>+<kbd>Space</kbd>)
  for apps, files and bookmarks.
- **49 languages**, following the system's.

<details>
<summary><b>Every feature in detail</b></summary>

**Browsing.** Tabs you can drag to reorder or pull out into a new window; a tab can be pinned and
given a name. Save a window's tabs, split panes included, as a named session and open it again
later. A new tab opens Home or the folder you are in (Settings › General). Dual pane. Details,
grid, list and column views, a Photos view that lays pictures out at their own shapes
(<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>6</kbd>), grouping, a preview pane, search, colour tags,
the Shelf, network shares, FTP and SFTP (a server's folders open in a tab). Details can be sorted
by several columns: <kbd>Shift</kbd>+click a second heading. Thumbnails are kept on disk, so a
folder opens faster the second time (Settings › Files). A Git status column. Folder sizes on
demand: click "Calculate size"; they are remembered across restarts. "Show disk usage" on a
folder or drive lists what takes the space, biggest first, next to a treemap you can click
through, and finds files with the same content so the extra copies can go, keeping one of each.

**Files.** Undo and redo for renames, copies, moves and deleting. Bulk rename. Duplicate, copy or
move to the other pane, and paste copied text or a picture as a new file. Compare the two panes'
folders (<kbd>Shift</kbd>+<kbd>F2</kbd>): what the other folder lacks, has newer, older or of
another size is marked, and "Select what's different" selects what to copy. The copy engine
handles name conflicts itself (replace, skip or keep both), pauses and resumes, can verify every
copy byte by byte and can cap its speed.

**Archives.** ZIP, 7z, RAR, the tar family and ISO open like folders, password-protected ZIP, 7z
and RAR included. Add, delete and rename inside ZIP, 7z and tar. Create ZIP, 7z and tar.zst on
every core. Reading is done by [rarchive](https://github.com/gelenmedya/rarchive), the pure-Rust
engine also [on crates.io](https://crates.io/crates/rarchive).

**Convert.** Right-click › Convert writes pictures (JPEG, PNG, WebP, AVIF, GIF, ICO, JPEG XL, SVG
and camera RAW in), sound (MP3, AAC, FLAC, WAV, AIFF, OGG, Opus in), video (MP4, an animated GIF,
a frame as a picture), documents (Markdown, HTML and text to PDF and DOCX, pictures into one PDF,
PDF pages to pictures), tables (CSV, TSV, XLSX, ODS, JSON, HTML, Markdown) and archives (into ZIP,
7z or tar.zst) as other formats, next to the originals. A middle click on a file opens a ring of
the formats it can become; <kbd>Shift</kbd>+click asks for the format's options.

**Commands in the address bar.** Press <kbd>Ctrl</kbd>+<kbd>L</kbd>, type a path, a command such
as `htop` or `code .`, and press <kbd>Enter</kbd>. The text is first taken as a place (a path or a
folder or file of that name in the open folder always wins); only when there is no such place is
the first word looked up as a program and started in the open folder. Nothing is started from a
completion. A switch under Settings › Files and folders › Behaviors turns it off.

**Organizing.** Rules for a folder: conditions on name, extension, kind, size and age, and one
action (move, move into a folder built from a template, rename). A run by hand shows every step
in a preview and moves nothing before Apply, and a run can be undone. Rules that run by
themselves are off by default.

**Search.** Quick search (<kbd>Alt</kbd>+<kbd>Space</kbd>) finds apps, files and folders and
browser bookmarks. What you open often comes first, and what you chose for the same letters
before is the first row.

**Languages.** 49 of them, following the system's display language (or pick one in Settings ›
General). Right-to-left names and text read right to left; the interface itself is not mirrored
yet. Each language is one JSON file in `crates/rf-app/locales/`.

</details>

<img alt="rustyfiles showing a folder of wallpapers in grid view, one of them selected and shown in the preview pane on the right" src="docs/readme/grid.png" width="100%">

## DirectLook

Select a file and press <kbd>Space</kbd>: video and audio with their own player, images, text and
code, the contents of archives, and a details card for everything else. Arrow keys move through
the folder while the preview follows.

## Keyboard

| Keys | Action |
|---|---|
| <kbd>Ctrl</kbd>+<kbd>T</kbd> / <kbd>Ctrl</kbd>+<kbd>W</kbd> / <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>T</kbd> | New tab, close tab, reopen closed tab |
| <kbd>Ctrl</kbd>+<kbd>L</kbd> or <kbd>Alt</kbd>+<kbd>D</kbd> | Address bar |
| <kbd>Ctrl</kbd>+<kbd>F</kbd> | Search (<kbd>Enter</kbd> searches subfolders too) |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> or <kbd>F1</kbd> | Command palette |
| <kbd>Ctrl</kbd>+<kbd>P</kbd> / <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>A</kbd> | Find a folder you visited, find a tab |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>1</kbd> … <kbd>6</kbd> | Details, grid, columns, cards, list, Photos |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>D</kbd>, <kbd>F6</kbd> | Dual pane, switch pane |
| <kbd>Shift</kbd>+<kbd>F5</kbd> / <kbd>Shift</kbd>+<kbd>F6</kbd> | Copy, move to the other pane |
| <kbd>Shift</kbd>+<kbd>F2</kbd> | Compare the two panes |
| <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>D</kbd> | Duplicate |
| <kbd>Alt</kbd>+<kbd>P</kbd>, <kbd>Ctrl</kbd>+<kbd>B</kbd> | Preview pane, sidebar |
| <kbd>Space</kbd> | DirectLook |
| <kbd>F2</kbd> | Rename (bulk rename with several items selected) |
| <kbd>Ctrl</kbd>+<kbd>Z</kbd> / <kbd>Ctrl</kbd>+<kbd>Y</kbd> | Undo, redo |
| <kbd>Ctrl</kbd>+<kbd>H</kbd> | Show hidden items |

Every shortcut can be changed in Settings › Actions: click a command, then press the new keys.

## Environment variables

| Variable | Effect |
|---|---|
| `RUSTYFILES_RENDERER` = `gpu`, `cpu` or `auto` | Force where the window is drawn |
| `RUSTYFILES_CONFIG_DIR` = folder | Keep settings in another folder (portable use) |
| `RUSTYFILES_MULTI_INSTANCE=1` | Allow several copies at once (tests) |
| `RUSTYFILES_FRAME_LOG=1` | Log frame times |
| `RUSTYFILES_LOOK_TRACE=1` | Log DirectLook's timings to stderr |
| `RUSTYFILES_MUTE=1` | DirectLook plays without sound (tests) |

Settings are stored in `~/.config/rustyfiles/settings.toml`, DirectLook's in `directlook.toml`
next to it.

## Under the hood

<details>
<summary><b>Project layout</b></summary>

| Crate | What it holds |
|---|---|
| `crates/rf-app` | The interface and its two programs: `rustyfiles` and `directlook` (`src/look/`) |
| `crates/rf-linux` | The Linux platform layer: file operations, inotify, thumbnails, devices |
| `crates/rf-win` | The Windows platform layer (kept so the shared code stays unchanged) |
| `crates/rf-core` | The model shared by every platform: locations, history, entries, formats |
| `crates/rf-archive` | Archive operations: browse, extract, create, edit |
| `crates/rf-nearby` | Ferry, device-to-device sending |
| `crates/rf-convert` | The converter's core: what turns into what, and the writing |
| `crates/rf-player` | DirectLook's video and audio player |
| `crates/rustdecoder` | The video engine: MP4/MOV and MKV/WebM; H.264, HEVC, VP9 and AV1 |

The interface is built with [GPUI](https://gpui.rs), the framework behind the Zed editor.

</details>

<details>
<summary><b>How it is made</b></summary>

rustyfiles is written with AI coding tools, and that is no secret. One developer decides what
gets built and how it should behave, tries each change on a real machine and turns down what
doesn't hold up. The AI writes much of the code; it doesn't decide what ships.

What keeps that honest:

- **Tests.** More than 4,000 automated tests run before every change is pushed.
- **Measurements.** The speed numbers come from a test built into the app (Settings › Speed
  test), so anyone can check them on their own machine.
- **Reports.** Bugs come from the people who use it. Each issue gets an answer, the fix is made
  in the open, and the person who reported it is asked to try it before it is closed.
- **The code.** All of it is here under the MIT license, to read and to judge.

Why Rust: a file manager has to stay fast with 100,000 files in a folder and must never lose
anyone's data. Rust gives speed without a garbage collector and rules out whole classes of
crashes before they ship.

</details>

## Status

This fork follows upstream's stability line: the code is unchanged, the version tracks upstream's
(`1.3.1`), and the work here is **version and stability only** — Linux binaries that install and
run, a release pipeline that produces them, and fixes for what breaks. Bug reports about the Linux
build are welcome.

## Contributors

More than a hundred people have sent code to rustyfiles. The ones who have done the most so far:
[oakawol](https://github.com/oakawol), [denfry](https://github.com/denfry),
[ElectroUndead](https://github.com/ElectroUndead), [pham-noah](https://github.com/pham-noah),
[MSedgeMC](https://github.com/MSedgeMC), [NKrN2](https://github.com/NKrN2),
[jokwa135](https://github.com/jokwa135), [ericplane](https://github.com/ericplane),
[EgeKayseri](https://github.com/EgeKayseri), [RightFS](https://github.com/RightFS),
[Ruchir317](https://github.com/Ruchir317), [JosueMeserom](https://github.com/JosueMeserom).

They found and reported security problems privately, so they could be fixed before anyone else
knew: [Ruchir317](https://github.com/Ruchir317), [ericplane](https://github.com/ericplane),
[nqt-mnm](https://github.com/nqt-mnm), [Liam-G](https://github.com/Liam-G),
[AlvistCruise](https://github.com/AlvistCruise), [pmrochen](https://github.com/pmrochen).

The full list is on
[GitHub](https://github.com/gelenmedya/rustyfiles/graphs/contributors).

## Thanks

rustyfiles stands on other people's work, and borrowed a lot of ideas along the way.

[Files](https://github.com/files-community/Files) showed what a modern file manager can be. Its
feature set was the checklist, its settings and layout shaped the app's.

[GPUI](https://gpui.rs), the UI framework of the [Zed](https://github.com/zed-industries/zed)
editor, draws every pixel of rustyfiles on the GPU and makes a window this fast possible. Thank
you to the Zed team for building it and sharing it, and to
[Longbridge](https://github.com/longbridge/gpui-kit) for gpui-kit, the components it builds on.

DirectLook follows the idea of macOS Quick Look, and [QuickLook](https://github.com/QL-Win/QuickLook)
by Paddy Xu, which brought it to Windows first. rarchive learned the RAR format from the UnRAR
source by Alexander Roshal.

Built with [zip](https://github.com/zip-rs/zip2),
[sevenz-rust2](https://github.com/hasenbanck/sevenz-rust), [tar](https://github.com/alexcrichton/tar-rs),
[notify](https://github.com/notify-rs/notify) and many more crates. The pictures use
[Bricolage Grotesque](https://github.com/ateliertriay/bricolage) by Atelier Triay,
[Instrument Sans](https://fonts.google.com/specimen/Instrument+Sans) and
[Doto](https://fonts.google.com/specimen/Doto). The built-in interface font Inal Sans is
[Cal Sans UI](https://github.com/calcom/sans-ui) by Mark Davis, renamed and hinted (SIL OFL 1.1, in
`crates/rf-app/assets/fonts`).

## License

MIT, see [LICENSE](LICENSE). Copyright (c) 2026 Özer Güzel (gelenmedya) and contributors — this
fork keeps the upstream copyright and licence unchanged. The GPUI fork keeps Zed's Apache-2.0
license in its own repository.

Privacy: rustyfiles has no telemetry. The connections it can make, and how to turn each off, are
listed in the [privacy policy](PRIVACY.md).
