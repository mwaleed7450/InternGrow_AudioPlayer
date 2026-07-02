# 🎵 WAVE — Web Audio Streaming Player

A feature-rich audio player built as part of the **InternGrow Frontend Development Track**, with a real-time Canvas frequency visualizer and custom playlist support.

## Features

- ▶️ **Playback controls** — play, pause, next, previous
- 🔊 **Volume control** — smooth slider
- ⏱️ **Seek bar** — drag to jump to any point in the track, live time display
- 🏷️ **Track metadata** — title, artist, and track position shown live
- 🎨 **Canvas audio visualizer** — real-time frequency bars built with the Web Audio API, reacting live to the music
- 🎶 **Custom playlist** — click any track in the playlist to switch instantly

## Tech Stack

- HTML5 (`<audio>` element)
- CSS3 (custom properties, responsive layout)
- Vanilla JavaScript
- Web Audio API (`AudioContext`, `AnalyserNode`) for the visualizer

## How to Use

1. Open `index.html` in a browser
2. Press the play button to start playback
3. Use the seek bar, volume slider, and next/previous buttons to control playback
4. Click any track in the playlist to switch songs

## Adding Your Own Tracks

Edit the `playlist` array at the top of the `<script>` section in `index.html`:

\`\`\`js
const playlist = [
  { title: "My Song", artist: "My Name", src: "audio/track1.mp3" },
];
\`\`\`

- For **local files**, place your MP3s in an `audio/` folder in the repo and reference them with a relative path (e.g. `audio/track1.mp3`)
- For **hosted files**, just use the full URL

## About This Project

Built as **Task 4 (with Upgrade Feature)** of the InternGrow Frontend Development Track — Frontend Development domain.

---
📧 Internship contact: interngrow.official@gmail.com
