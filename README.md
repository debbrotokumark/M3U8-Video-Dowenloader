# ⬇️ M3U8 Batch Video Downloader

> **Auto best quality · Batch mode · No installation needed**

A powerful, browser-based M3U8 video downloader that runs entirely in your browser — no server, no backend, no install. Just paste your HLS stream URLs and download.

🔗 **Live Demo → [debbrotokumark.github.io/M3U8-Video-Dowenloader](https://debbrotokumark.github.io/M3U8-Video-Dowenloader/)**

---

## ✨ Features

- **🎯 Auto Best Quality** — Automatically parses master playlists and picks the highest bandwidth stream
- **📋 Batch Queue** — Add multiple M3U8 URLs and download them one after another hands-free
- **🔁 Retry Logic** — Failed segments are retried up to 3 times with exponential backoff
- **⚡ Smart Parsing** — Handles both master playlists (`#EXT-X-STREAM-INF`) and direct segment playlists
- **📦 Auto Merge** — All `.ts` / `.m4s` segments are merged into a single `.mp4` file in-browser
- **💾 Instant Download** — Merged video triggers a browser download automatically
- **🏷️ Quick Input** — Paste a combined `URL-title=Name` string for rapid queue building
- **🖱️ Drag & Drop** — Drop `.m3u8` files directly onto the page
- **📊 Live Progress** — Real-time segment counter, progress bar, and queue status
- **🚫 Zero Dependencies** — Pure HTML + Vanilla JS, no npm, no build step

---

## 🚀 How to Use

### Method 1 — Manual Input

1. Paste your `.m3u8` URL into the **M3U8 URL** field
2. Optionally enter a **video name** (defaults to auto-generated)
3. Click **➕ Add to Queue**
4. Repeat for more videos
5. Click **▶ Start Batch** to begin downloading

### Method 2 — Quick Link+Title Input

Paste a combined string in the **Link + Title** field and press `Enter`:

```
https://example.com/playlist.m3u8-title=My Video Name
```

The URL and title are automatically split and added to the queue.

### Method 3 — Drag & Drop

Drag a local `.m3u8` file directly onto the page — it gets queued automatically.

---

## 🖥️ Interface Overview

```
┌──────────────────────────────────────────┐
│  ⬇️ m3u8 batch downloader    v3          │
│  ──────────────────────────────────────  │
│  🏷️ Link + Title (auto split)            │
│  🎬 Video Name (optional)                │
│  🔗 M3U8 URL                             │
│                                          │
│  [➕ Add to Queue]  [▶ Start Batch]      │
│                                          │
│  📋 Download Queue                       │
│  ├── 1. lecture_01.mp4   [×]             │
│  ├── 2. lecture_02.mp4   [×]             │
│  └── 3. lecture_03.mp4   [×]             │
│                                          │
│  📹 Processing: lecture_01.mp4           │
│  📦 Segments: 48 / 120  [████░░░░] 40%  │
│  ✅ Completed: 1  📊 Queue: 2  ⏱️ 3     │
└──────────────────────────────────────────┘
```

---

## ⚙️ Technical Details

| Feature | Detail |
|---|---|
| Playlist support | HLS master playlist + segment playlist |
| Quality selection | Highest `BANDWIDTH` variant auto-selected |
| Segment formats | `.ts`, `.m4s`, `.mp4`, `.m4v` |
| Timeout per segment | 10 seconds (with 3 retries) |
| Manifest timeout | 30 seconds |
| Merge method | `Blob` concatenation in-browser |
| Output format | `.mp4` |
| Backoff strategy | Exponential (1s, 2s, 3s) |

---

## ⚠️ Limitations

- **CORS** — The target server must allow cross-origin requests. If the server blocks CORS, the browser cannot fetch the segments. Use a CORS proxy or browser extension if needed.
- **Encryption** — AES-128 encrypted HLS streams (`#EXT-X-KEY`) are **not** decrypted automatically.
- **Large files** — Very long videos with thousands of segments may consume significant RAM during the in-browser merge step.
- **DRM** — Widevine / FairPlay protected streams are not supported.

---

## 🛠️ Self-Hosting / Local Use

No build process needed — it's a single HTML file.

```bash
git clone https://github.com/debbrotokumark/M3U8-Video-Dowenloader.git
cd M3U8-Video-Dowenloader

# Open directly in browser
open index.html

# Or serve locally
npx serve .
```

---

## 📁 Project Structure

```
M3U8-Video-Dowenloader/
├── index.html   # Entire app — HTML + CSS + JS in one file
├── logo.png     # Favicon / logo
└── README.md
```

---

## 🤝 Contributing

Pull requests are welcome! Some ideas for improvements:

- [ ] AES-128 segment decryption support
- [ ] Manual quality selector (don't just auto-pick)
- [ ] Concurrent segment downloads for speed
- [ ] Export queue as JSON / import queue from JSON
- [ ] Subtitle/caption track support

---

## 📄 License

MIT — free to use, modify, and distribute.

---

<div align="center">
  Made with ❤️ · <a href="https://debbrotokumark.github.io/M3U8-Video-Dowenloader/">Try it live</a>
</div>
