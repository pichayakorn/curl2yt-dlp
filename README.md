<div align="center">

# cURL to yt-dlp Converter

A fast, lightweight, and purely client-side web utility that converts browser `cURL` network requests into ready-to-run [`yt-dlp`](https://github.com/yt-dlp/yt-dlp) commands.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

</div>

---

## 💡 Why This Tool?

When downloading video or audio streams (such as `.m3u8`, `.mpd`, or direct media chunks) protected behind session headers, custom referrers, or anti-bot protections, standard `yt-dlp <URL>` calls often fail with `403 Forbidden` or `401 Unauthorized`.

To bypass this, you typically copy the network request from your browser's Developer Tools as a `cURL` command. However, manually converting dozens of `-H 'Header: Value'` lines, extracting the User-Agent, handling cookies, and formatting them for `yt-dlp` is tedious and error-prone.

**curl2yt-dlp** automates this conversion instantly right inside your browser with zero dependencies.

---

## ✨ Features

- **Instant Parsing**: Paste anywhere on the page, or use **Paste from clipboard**, and the command is ready. Press `Enter` right after pasting to copy it.
- **Paste Checks**: Accepts a cURL command or a plain link. Anything else, such as a PowerShell or yt-dlp command, gets a short explanation and never replaces the command already on the page.
- **Themes**: 22 color themes from [Omarchy](https://omarchy.org/). Press `T`, browse with the arrow keys, and press `Enter`. Your choice is remembered. Tick **Random daily** in the picker for a different theme each day, or press **Shuffle** to skip one.
- **Fits Every Screen**: Two columns on a full desktop, one on half a screen, and a fixed copy button on phones.
- **Pasted cURL Summary**: Shows the file, host, and how many headers were kept instead of the full cURL. Click **Edit** to see or change it.
- **Smart Title Extraction**: Scans the `Referer` URL and media path for video titles or media codes and provides a 1-click chip to populate the output filename.
- **Generic Stream Detection**: Tells you when a playlist name (`master.m3u8`, `index.m3u8`, `manifest.mpd`) would become the filename, highlights the **Filename** box, and puts your cursor there. `Enter` still copies the command.
- **Filename Sanitizer & Quick Tags**: Automatically strips filesystem-illegal characters and duplicate extensions, with quick buttons for `+ Date` and `+ Resolution`.
- **Fast Concurrent Downloads**: Includes a `-N 8` (`--concurrent-fragments 8`) option to download HLS/DASH fragments in parallel, boosting download speeds by up to 5x–10x.
- **Header Translation & Bloat Sanitization**: Maps essential headers (`-H`) into `--add-header`, while stripping browser clutter (`sec-ch-*`, `sec-fetch-*`, `priority`, `accept-encoding`).
- **Segment Chunk Warning**: Detects if you accidentally copied an individual stream chunk (`.ts` / `.m4s`) instead of the master manifest (`.m3u8` / `.mpd`).
- **No Broken Videos**: Every command uses `--abort-on-unavailable-fragments`, so yt-dlp stops when a piece can't be downloaded instead of skipping it. The page also checks up to 12 pieces when you paste and warns you if any are missing or empty. If it can't check some of them from your device, it says so.
- **Tidy Failed Downloads**: Unfinished files go in an `unfinished` folder (`-P temp:unfinished`), so a failed download never clutters your videos. Run the same command again to continue, or delete the folder.
- **Separate Audio**: Some playlists keep the sound in a separate file without saying so, and yt-dlp then saves a silent video. The page detects this and gives you a command that downloads both and joins them with `ffmpeg`.
- **Disguised Video**: Some sites hide each piece of video behind a tiny BMP, GIF or WebP picture, so `ffmpeg` mistakes the download for an image. The page detects this and adds `-f mpegts` where it is needed, when the site allows the check.
- **Remux to MP4**: `--remux-video mp4` toggle (enabled by default) to ensure video and audio streams are packaged cleanly into a standard MP4 file.
- **User-Agent Extraction**: Identifies `user-agent` and isolates it into `--user-agent '<UA>'`.
- **Browser Impersonation**: Optional `--impersonate chrome` toggle (off by default) for servers that return `403 Forbidden` based on TLS fingerprinting. Replaces `--user-agent` and requires `curl_cffi` (`pip install "yt-dlp[default,curl-cffi]"`).
- **Quality Selection**: Downloads the best quality by default, or pick a lower limit (`-S 'res:720'`). When you paste a cURL command, the page reads the HLS playlist to list its real resolutions, length, and estimated sizes (**Check again** retries if it fails). For a single-quality link, it shows that quality's resolution when it can be found. If the site blocks browser access, you get a ready-to-run `yt-dlp -F` command instead.
- **Optional Cookies**: Choose whether to include or exclude browser cookies (`-b` / `cookie:`) with a simple checkbox toggle.
- **1-Click Reset**: **Clear** (or press `Esc`) resets everything, ready for the next video.
- **1-Click Copy**: Copy the generated terminal command with one click.
- **100% Client-Side & Private**: Runs entirely in the browser. Your cURL command, headers, and cookies are never sent anywhere. The only requests made with your data are the quality and missing-piece checks, which run when you paste. They fetch the playlist and the start of a few video pieces directly from the servers that host them, without your copied headers or cookies.

---

## 🚀 How to Use

1. **Copy cURL from Browser**:
   - Open Developer Tools in your browser (`F12` or `Cmd + Option + I`).
   - Go to the **Network** tab.
   - Filter for media requests (e.g., `.m3u8`, playlist, or video manifest).
   - Right-click the request &rarr; **Copy** &rarr; **Copy as cURL** (bash).

2. **Convert**:
   - Paste the copied cURL command anywhere on the page.
   - *(Optional)* Check **Include Cookies** if authentication cookies are required.
   - *(Optional)* Choose a **Quality**. The options for this video load automatically when the site allows it.
   - *(Optional)* Provide a custom filename in the **Filename** field.

3. **Run**:
   - Click **Copy command**, or press `Enter` right after pasting.
   - Paste and run the command in your terminal:
     ```bash
     yt-dlp -P temp:unfinished --abort-on-unavailable-fragments --add-header '...' --user-agent '...' -o '%(title)s.%(ext)s' 'https://...'
     ```

---

## 🛠️ Running Locally

Because this is a standalone static webpage, you don't need to build or install any dependencies.

### Option 1: Direct File Open
Simply double-click [`index.html`](index.html) or open it in any web browser.

### Option 2: Local HTTP Server
Run a quick local web server using Python or Node.js:

```bash
# Using Python 3
python3 -m http.server 8080

# Or using npx
npx serve .
```
Then navigate to `http://localhost:8080`.

> **Note:** Some video servers only accept requests from `https://` pages, so the quality check may fail for them on `http://localhost` or a local file, but work on a copy hosted over HTTPS. Everything else works locally.

---

## ⚙️ Tech Stack

- **HTML5 & Vanilla JavaScript** (ES6+)
- **Plain CSS**, with no build step or CDN
- **[JetBrains Mono](https://www.jetbrains.com/lp/mono/)**, self-hosted under the [SIL Open Font License](fonts/OFL.txt)

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
