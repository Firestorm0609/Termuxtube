# Termuxtube

Download YouTube videos and movies with English subtitles directly to your Android phone using Termux—formatted for universal playback on TVs and USB flash drives.

## Features

- **TV-Ready Output:** Forces H.264 (`avc1`) video and AAC (`m4a`) audio merged into `.mp4` so files play smoothly on Smart TVs, LED TVs, and USB flash drives.
- **Automatic Subtitles:** Downloads English subtitles (manual or auto-generated), converts them to `.srt`, and embeds them into the video.
- **Interactive Quality Menu:** Choose between `1080p`, `720p`, `480p`, or `MP3` audio-only.
- **Direct Downloads Folder Access:** Saves everything straight to your Android `Downloads` folder.

---

## Prerequisites

Make sure you have **Termux** installed from [F-Droid](https://f-droid.org) or [GitHub](https://github.com) *(the Google Play Store version is outdated and unsupported)*.

---

## Installation

Open Termux and run the following commands step by step:

### 1. Grant Storage Permission
```bash
termux-setup-storage
```
*(Tap **Allow** when Android asks for file access.)*

### 2. Install Dependencies
```bash
pkg update && pkg upgrade -y
pkg install python ffmpeg -y
pip install -U yt-dlp
```

### 3. Install the `youtube` Command
```bash
curl -sL https://githubusercontent.com -o \(PREFIX/bin/youtube && chmod +x\)PREFIX/bin/youtube
```

## Usage

From anywhere in Termux, simply run:

```bash
youtube
```

1. Paste a YouTube URL (or just the 11-character Video ID).
2. Pick your preferred quality (`1`–`4`).
3. Find the finished `.mp4` and `.srt` files in your phone's **Downloads** folder.

---

## Updating `yt-dlp`

If a download ever fails due to a YouTube update, refresh `yt-dlp` with:

```bash
pip install -U yt-dlp
```

---

## Disclaimer

This tool is intended for personal, offline use with content you have permission to download. Respect copyright laws and YouTube's Terms of Service.
