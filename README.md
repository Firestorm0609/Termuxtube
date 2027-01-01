# Termuxtube

A lightweight Termux helper for saving YouTube videos and movies with English subtitles straight to your Android device in a TV-friendly MP4 format.

## Highlights

- **Faster Downloads (`aria2`):** Splits downloads across 8 parallel connections to maximize speed on mobile data.
- **Universal TV Playback:** Combines H.264 video (`avc1`) and AAC audio (`m4a`) into `.mp4` so files play cleanly on Smart TVs and USB drives.
- **Built-in Subtitles:** Fetches English captions, converts them to `.srt`, and embeds them inside the video container.
- **Simple Quality Picker:** Lets you select `1080p`, `720p`, `480p`, or `MP3` audio from a numbered prompt.
- **Direct Storage:** Outputs completed files straight into your Android `Downloads` folder.

---

## Requirements

Install **Termux** via [F-Droid](https://f-droid.org) or [GitHub](https://github.com) *(avoid the outdated Google Play Store build)*.

---

## Quick Setup

Run these commands inside Termux:

### 1. Allow Storage Access
```bash
termux-setup-storage
```

### 2. Install Required Packages
```bash
pkg update && pkg upgrade -y
pkg install python ffmpeg aria2 curl -y
pip install -U yt-dlp
```

### 3. Add the `youtube` Command
```bash
curl -sL https://githubusercontent.com -o $PREFIX/bin/youtube && chmod +x $PREFIX/bin/youtube
```

---

## How to Use

Type the command below from any directory in Termux:

```bash
youtube
```

1. Enter a YouTube link or 11-character video ID.
2. Select an option from `1` to `4`.
3. Open your phone's **Downloads** folder to access the `.mp4` and `.srt` files.

---

## Updating

Refresh `yt-dlp` whenever YouTube changes its backend:

```bash
pip install -U yt-dlp
```

To update the `youtube` script itself, re-run Step 3 above.

---

## Notice

Intended for personal offline viewing of content you are authorized to save. Please respect copyright rules and platform terms.
