# Bille Bus driver guide

Training videos shown in the Bille Bus driver app (Menu → Driver Guide).
All names, runs and vehicles in the videos are demo data.

- `guide.json` — the list the app reads. To publish a new part, add its mp4 and jpg to `videos/` and fill in its `url`, `thumbnail` and `seconds` (`title_so` / `subtitle_so` are the Somali texts). The app shows the pop-up once more to every driver when a new part gets a `url`.
- `videos/` — 720p mp4 files (keep each under ~50 MB) and thumbnails.
