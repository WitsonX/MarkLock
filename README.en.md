# MarkLock

**Encrypted Markdown viewer & editor** · local-first · zero upload

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Windows%20%7C%20Linux-lightgrey)
[![Release](https://img.shields.io/github/v/release/WitsonX/MarkLock?label=release)](https://github.com/WitsonX/MarkLock/releases/latest)

[简体中文](README.md) · **English**

---

A Markdown tool that lives on your machine and reads plain `.md` like any editor — but **everything is ciphertext the moment it hits the disk**. Notes, finances, and plans you'd rather not hand to anyone can be locked into a single encrypted file and carried around; everyday notes stay ordinary `.md`.

All key material is derived and used inside Rust. **Keys never leave the device, never enter JavaScript, never get uploaded** — no account, no cloud, no network call anywhere in the encryption path.

## Why this one

- **A vault is one file** — the whole tree, filenames and folder names included, encrypts into a single `.mdlb`. Drop it in iCloud, Dropbox, or an external drive; anyone who opens it sees an opaque blob.
- **Images are ciphertext too** — pictures and files you paste or drop into an encrypted note hit the disk as encrypted containers, never plaintext. They are decrypted into the app cache only while unlocked, and a password change re-wraps them along with the text.
- **Changing the password doesn't re-encrypt** — the master password only wraps the data key, so switching it is instant even on a huge vault.
- **Locking means amnesia** — idle timeout, screen lock, or sleep zeroizes the keys in memory, and tabs from a locked vault relabel themselves to `vault file` so even filenames stop leaking.
- **Small** — the default Windows installer is 3.5MB, macOS ships a single small app. It uses the system WebView instead of bundling a browser.
- **A note always at hand** — Sticky Notes pins one `.md` / `.mdl` file to a screen corner or the tray: hover, write, save — and what you save is still encrypted.
- **Open source and auditable** — Apache-2.0, the crypto core is covered by unit tests. Read the source and verify every claim above.

## Download

Grab an installer from the [Latest Release](https://github.com/WitsonX/MarkLock/releases/latest) — pick the file matching your platform. From mainland China the [Gitee release page](https://gitee.com/Witson/MarkLock/releases) downloads faster and carries every installer except the offline build.

- The default Windows build is only 3.5MB (it downloads the WebView2 runtime while installing). If the machine has no WebView2 and can't reach Microsoft's CDN, use `*-setup-offline.exe` instead (about 209MB, no network needed). Windows 11 and updated Windows 10 already ship the runtime, so the default build is fine.
- The offline build is GitHub-only (Gitee caps attachments at 100MB per file). On a Gitee machine, install the official [WebView2 runtime](https://go.microsoft.com/fwlink/?linkid=2124701) first, then use the small build.
- **Linux**: shipped as `.deb` and `.AppImage` for both x64 and ARM64 — pick by `uname -m` (`x86_64` → x64, `aarch64` → ARM64; the wrong architecture fails with "Exec format error"). `chmod +x` the AppImage first, and on systems without FUSE install `libfuse2` or run it with `--appimage-extract`. It renders through the system's own webkit2gtk-4.1, so Ubuntu 22.04 / Debian 12 and newer work out of the box. PDF export is not offered on Linux, and the global hotkey only works in X11 sessions.
- **Portable builds**: want whatever is on `master` right now? Grab an unpacked build from the [canary release](https://github.com/WitsonX/MarkLock/releases/tag/canary) — a `.app` in a zip on macOS, a bare `MarkLock.exe` on Windows, a single-file `.AppImage` on Linux. Every push to `master` rebuilds it under the same file names, and the About card shows `Canary <commit>`. GitHub-only, and it tracks unreleased code — stick to the stable installer if you just want it to work.

> Installers carry an ad-hoc signature only — they aren't notarized by Apple, so the first-launch "Apple cannot check it" prompt is expected. One-time bypass: click **Done**, then in **System Settings → Privacy & Security → Security** click **Open Anyway** and confirm with your password — the same location won't ask again (on some builds right-click → **Open** works too). If macOS says the app is **"damaged"**, it's an older build without a resource seal — run `xattr -dr com.apple.quarantine /Applications/MarkLock.app`. Windows binaries are unsigned too: click **More info → Run anyway** on SmartScreen.

## Interface

**Unlock**

![unlock](doc/screenshots/unlock.png)

**Editor** (split preview + vault tree in the sidebar)

![editor](doc/screenshots/editor.png)

**Settings → Security & Encryption**

![settings](doc/screenshots/settings.png)

**Sticky Notes** (left: the note window in preview mode with its app launcher; right: Settings → Sticky Notes)

![sticky](doc/screenshots/sticky.png)

## Core concepts

| Concept | Description |
|---|---|
| Vault `.mdlb` | **MarkLock Bundle** — a single-file container holding an encrypted file tree. Filenames, directory structure, and contents are all ciphertext. One opaque blob you can sync anywhere. |
| File `.mdl` | **MarkDown Lock** — a single encrypted Markdown file, usable standalone (e.g. `investment-notes.mdl` on your Desktop). |
| Attachment folder `<name>.dat` | Images and attachments live beside the document, not inside the container: one encrypted container per attachment, each with its own data key, all locked by the same master password. Decrypted into the app cache while unlocked, wiped on lock or exit. |
| Master password | Lives only in your head. Derived into a KEK via Argon2id. Never written to disk, never transmitted. |
| DEK | Random data key, wrapped by the KEK and stored in the file header. Changing your master password only re-wraps the DEK — contents are never re-encrypted. |

## Features

### Encryption & vaults

- Create and open vaults, with password hints, a recent list, and failed-attempt throttling
- Arbitrarily nested folders inside a vault — create, rename, move, delete; unlock once and every file in it reuses the session
- Standalone `.mdl` files keep their own password, for the "just this one" case
- Plain `.md` opens and edits like normal, with right-click **Convert to encrypted file** (optionally deleting the plaintext); whole directories can be batch-encrypted
- Change master password, switch the cipher scheme (full re-encryption), export to plaintext (double-confirmed as destructive)
- Images and attachments (zip, pdf, anything else) pasted or dropped into an `.mdl` or a file inside a vault are stored as ciphertext in a sibling `<name>.dat` folder and share the vault's master password; changing that password re-wraps them too, and one unreadable attachment only skips itself instead of blanking every image

### Editing & browsing

- CodeMirror 6 source editing with Markdown highlighting, edit / split / preview modes, formatting toolbar
- Autosave with 800ms debounce, encrypted on write; can be turned off
- Full-text search (decryption happens in memory only), outline navigation, starring, export (HTML / single-file HTML / PDF)
- Exported HTML carries its attachments: images and other files are copied next to it under `<export-name>.dat/` and relinked relatively, so the file you hand someone shows everything; the success toast offers **Open file** and **Open folder**
- **Export HTML (single file)** inlines every image and attachment, so the artifact is one file with no folder alongside it
- **Export PDF** hands the same preview typography to the system WebView and renders it silently as A4 (macOS / Windows), following the active skin, with images, code blocks and tables kept whole across page breaks; there is no such entry point on Linux yet
- Clicking an attachment in the preview opens document types as a tab, while binaries (zip, images, pdf) raise a save dialog and copy out instead of failing text decoding
- **The preview view is editable**: type straight into the rendered result, tick task lists, fix a table — and the format toolbar (headings, bold, lists, code blocks, tables, links…) works there too. After a short pause it converts back to Markdown source, and undo is the system ⌘Z. Pressing Enter inside a task item continues it as another to-do (Enter on an empty one leaves the list). Rendering stays the same, but the source's literal style gets normalised (`===` headings become `#`, `__bold__` becomes `**bold**`). The eye / pencil button just left of Edit / Split / Preview in the title bar switches back to a read-only preview (the format toolbar hides entirely while read-only); Settings → Appearance has the same switch. In the editable state a link opens only on ⌘ / Ctrl+click — a plain click just places the caret, so leaving the page can never take edits that have not been written back yet
- **Edit code blocks right in the preview**: a language label sits in the top-right corner, and in the editable state clicking it swaps the fence language (with search); Tab / Shift+Tab indent and outdent by line, Enter drops a soft line break instead of splitting the block in two, and block-level inserts (table, rule) are refused inside a fence; when a code block / table / rule is the last block, clicking the blank area below it appends a line you can type into; a pasted image lands where you pasted instead of at the editor caret; existing links and images can be re-pointed by double-clicking them (or selecting and using the toolbar)
- **Outline folding**: the button on the section header cycles collapse-to-level-1 → collapse-to-level-2 → expand-all; the caret shares one slot with the H badge, so clicking anywhere left of the heading text toggles it
- **Reading-mode chrome fades away**: in Preview the toolbar and status bar float above the body, appearing when the pointer nears the top / bottom, staying translucent over the middle, and hiding once it leaves the body; Edit and Split keep both bars fixed, while the Save / Lock / view-switch group in the title bar fades the same way in every mode; Settings → Appearance or the workspace context menu turns the bars' fade off
- **Run code blocks straight in a terminal**: bash / shell / PowerShell blocks gain a Run button next to the language label. Clicking it first shows the exact command in a dialog (with "don't ask again"), then runs it locally — as a new tab inside a running iTerm2, otherwise in a new Terminal.app window (Terminal's scripting can't create tabs, and it never types into the tab you're already busy in); Windows adds a Windows Terminal tab when Terminal is already running, and otherwise opens a plain console window (Windows Terminal exits with its last window, so going through it every time would mean a multi-second cold start); a bash block without Git for Windows installed falls back to PowerShell (so `dir` / `rm` / `nginx` still work instead of a "bash not found" error); the first run asks for permission to control the terminal. The code is echoed back first in dimmed command-line form, the window lingers 3 seconds after the output so you can read it, then closes itself; a one-line completion status is echoed at the end (carrying the exit code on failure), so silent commands like `nginx -s reload` still show which snippet ran and whether it worked — a long-running service (a dev server, say) is left alone until it exits. It runs with your user permissions, so only run what you trust; Settings → Security → Running code turns the confirmation back on
- **⌘F in Preview mode searches the preview itself**: no more switching back to split view to borrow the editor's find panel. Every hit is highlighted in the rendered result, the current one is scrolled to the top third of the viewport, ⏎ / ⇧⏎ (or ⌘G / ⇧⌘G) cycle through them, the Aa and `.*` buttons toggle case sensitivity and regex, and Esc closes the bar; the corresponding macOS Edit-menu entry is now simply **Find**. A match built from the tail of one block plus the head of the next is excluded, and the highlight is transient chrome — neither the inline-edit writeback nor an export carries a `<mark>` into your source. The sticky note window has no find bar yet
- On macOS, files iCloud has kept "online only" are recalled and downloaded on read with a progress toast, so a few seconds of waiting no longer looks like "failed to read the file"
- VSCode-style sidebar — open files, open vaults, starred, recent, working directory; groups are reorderable and individually toggleable; switch documents by tabs or by list
- Open several files with the **same name** and each tab / sidebar entry grows a small directory suffix — only the colliding ones get it, and it lengthens from the nearest folder upward until they are distinguishable
- Browse the local filesystem tree in the working-directory view, with vaults shown as atomic nodes
- External-change watching reloads a file when another program rewrites it; if you have unsaved edits it only raises an amber badge instead of clobbering your work

### Sticky Notes

- Pin any `.md` / `.mdl` file as a sticky note, summoned by clicking the tray (menu-bar) icon — the same click again hides it instead of re-opening it, and any unsaved text is flushed to disk silently on the way out
- Or use a **hot corner**: hold the pointer in a chosen screen corner for a moment; optionally require a modifier key so brushing past the corner never triggers it
- Edit / split / preview in one small window, saved straight to ciphertext; if the vault is locked you can type the password right in the note
- Preview in the note is **editable too**: type straight into the rendered result, tick task lists, press Enter to continue the to-do list, and the change is parsed back into the Markdown source. The eye / pencil button sits just left of the Edit / Split / Preview segment and flips between read-only and editing; both appear only when the note is focused **and** the pointer is inside the body, semi-transparent until you hover them. The note deliberately carries no full format toolbar — the window is too narrow for it, and switching to Edit to type the markup is faster anyway
- **Open in main window** in the title bar: it flushes the note to disk first, summons the main window and opens that very file as a tab — plaintext `.md`, standalone `.mdl` and files inside a vault all work, and a locked vault takes you through unlocking first
- A row of local app shortcuts at the bottom doubles it as a launcher (icon-only or icon + label); each item can carry its own launch arguments (space-separated, quote anything containing a space); in Settings a grip at the head of each item drags to reorder, and that is exactly the order the note shows them in
- When a note can't be read (plaintext I/O failure, the file moved out of its vault) the window shows the reason plus **Retry**, instead of always routing you into an unlock form

### Security & polish

- Idle auto-lock (5 min default), lock on minimize / sleep / screen lock, key material zeroized on lock, clipboard cleared after 60s
- Files inside a locked vault show as `vault file` in tabs, favorites and recent entries — the real filename never leaks
- **Record recent files** can be turned off: switching it off immediately clears the recent list and stops recording (not recoverable); vault registrations and favorites are unaffected
- Skin system: on top of light / dark / follow-system there are six color skins (Nord, Nocturne, Catppuccin, Sepia, Solarized, Gruvbox), switchable from the status bar; a skin covers the UI, the source editor, the Markdown preview and exported HTML, and advanced users can build their own (per-token palette plus free-form CSS)
- On Windows the system title bar is gone and merges into the app toolbar; minimize / maximize / close sit flush against the window's top-right corner (the screen corner once maximized), while Linux keeps its native title bar
- English / Chinese UI, adjustable editor font size plus preview font and spacing
- Full keyboard shortcut set: save, tab navigation (`⌘1…8` jumps to the Nth tab), find & replace (in Preview mode find runs on the rendered page instead of switching back to the editor), global search, view-mode switching, `⌘⇧E` straight into the editable preview, formatting, lock-everything; on Windows / Linux every ⌘ in the hints renders as Ctrl
- **Tabs can be locked**: after choosing “Lock tab” in the context menu, `⌘W`, the ✕ in the tab bar and sidebar, “Close others”, “Close all” and “Close saved” all skip it (click the pin icon on the tab to unlock); use `⌘⇧W` to force-close. With the tray icon enabled, pressing `⌘W` twice within 3 seconds on a locked tab hides the window to the tray. Unsaved changes still go through the usual confirmation, and the lock survives a restart
- **Show / hide the main window** can be bound to a system-wide hotkey (Settings → Shortcuts → Global), so you can call it back even when it is hidden in the tray or fully covered by another app. Nothing is claimed by default — you record the combination yourself, and rebinding immediately releases the old one
- One click to make MarkLock the default handler for `.md` / `.mdl` / `.mdlb`
- Optional launch-at-login (can start silently in the background), close-to-tray
- Restore the previous session on start; silent update checks with a one-click link to the release page

## Technical docs

Curious why filenames themselves are invisible in the ciphertext, why a password change skips re-encryption, or want to run and modify the code? Start here:

- **[doc/TECHNICAL.en.md](doc/TECHNICAL.en.md)** — on-disk format and key hierarchy, Rust crypto modules, the Tauri command surface, how Sticky Notes and hot corners work, dev setup, packaging, and Windows / ARM64 build errors
- **[doc/ARCHITECTURE.en.md](doc/ARCHITECTURE.en.md)** — architecture design and the feature evolution timeline
- **[doc/ui-prototype/](doc/ui-prototype/)** — static high-fidelity prototypes, no dependencies, open `index.html` in a browser

The Chinese originals ([doc/TECHNICAL.md](doc/TECHNICAL.md), [doc/ARCHITECTURE.md](doc/ARCHITECTURE.md)) are maintained in parallel; they are the authoritative versions if the two ever disagree.

In one line: **Tauri 2 shell + Vue 3 (Options API) + Ant Design Vue + CodeMirror 6, with the crypto core in Rust (`aes-gcm`, `argon2`, `zeroize`)**. Tauri over Electron buys a tiny installer, the system WebView, and real Rust for the encryption.

## Quick start

```bash
npm ci              # install frontend dependencies
npm run dev:tauri   # frontend + Tauri shell together (needs Rust)
npm run dev:app     # macOS: build a debug app and launch it — tray / sticky notes work
cd src-tauri && cargo test --lib   # crypto core unit tests
```

Prerequisites (macOS needs Xcode Command Line Tools; Windows needs both Rust and the "Desktop development with C++" workload from VS Build Tools) and per-error troubleshooting are in [doc/TECHNICAL.en.md](doc/TECHNICAL.en.md#development-and-debugging).

## Roadmap

1.0 already covers both encrypted forms (vault and single file), the CodeMirror editor, full-text search, starring, outline, external-change watching, Sticky Notes, and packaged distribution.

1.1 extends "ciphertext on the disk" to images and attachments: nothing but ciphertext is left behind, text included.

Requests and feedback belong in [Issues](https://github.com/WitsonX/MarkLock/issues).

## Contributing

Issues and PRs are welcome. For larger changes, please open an issue first to align on direction.

- Dev environment and run commands: [doc/TECHNICAL.en.md](doc/TECHNICAL.en.md#development-and-debugging)
- Frontend components use the **Options API** exclusively (no `<script setup>`, no Composition API)
- Run `cargo test --lib` in `src-tauri/` before submitting to confirm no crypto regressions

## Support the project

MarkLock is free and open source. If it helps you:

- ⭐ Star this repo so more people find it
- 🐛 File issues for bugs and feature requests
- ☕ Buy the author a coffee

<!-- Uncomment after placing QR images under doc/donate/ — see doc/assets/README.md
| WeChat Pay | Alipay |
|---|---|
| ![wechat](doc/donate/wechat.png) | ![alipay](doc/donate/alipay.png) |
-->

## License

[Apache License 2.0](LICENSE)

## Acknowledgements

- [Tauri](https://tauri.app/) — lightweight, secure desktop shell
- [Vue](https://vuejs.org/) · [Ant Design Vue](https://antdv.com/) — frontend and components
- [CodeMirror](https://codemirror.net/) — Markdown editor
- [aes-gcm](https://github.com/RustCrypto/AEADs) · [argon2](https://github.com/RustCrypto/password-hashes) · [zeroize](https://github.com/RustCrypto/traits/tree/master/zeroize) — crypto primitives and memory zeroization
