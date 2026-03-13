# Mood Music Recommender

A small, single-page web app that recommends music by mood, with bilingual (EN/中文) UI, YouTube playback, and Top 10 lists for Chinese and English songs.

## Features
- Mood-based song recommendations with rotating visuals
- Bilingual UI toggle (English / 中文)
- Top 10 Chinese and Top 10 English song lists
- Random pick then loop for Top 10 Chinese (shuffle once, play through, stop)
- Pause/continue support for the random loop

## Getting Started
Open `index.html` directly in your browser, or run a local server for best results.

### Local Server (recommended)
```bash
python3 -m http.server 5500
```
Then visit `http://localhost:5500`.

## Tech
- HTML, CSS, and vanilla JavaScript
- YouTube IFrame API for playback control

## Notes
- Some videos may be region-restricted or unavailable on YouTube. If a track fails to play, replace its `watchUrl`/`embedUrl` in `script.js`.

## License
MIT (or replace with your preferred license)
