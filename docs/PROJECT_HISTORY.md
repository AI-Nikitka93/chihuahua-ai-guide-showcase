### 2026-05-11 23:51:47 +03:00 — Public showcase demo video links
- Changed: Added final English and Russian demo video packages to the public showcase repository and linked the English video from `README.md` and the Russian video from `README.ru.md` so reviewers can play the MP4 files from GitHub.
- Files: README.md; README.ru.md; docs/videos/chihuahua-ai-guide-demo-en-final-v1.mp4; docs/videos/chihuahua-ai-guide-demo-en-final-v1.webm; docs/videos/chihuahua-ai-guide-demo-en-final-v1-contact-sheet.png; docs/videos/chihuahua-ai-guide-demo-en-final-v1-captions.srt; docs/videos/chihuahua-ai-guide-demo-en-final-v1-script.md; docs/videos/chihuahua-ai-guide-demo-en-final-v1-manifest.json; docs/videos/chihuahua-ai-guide-demo-ru-final-v1.mp4; docs/videos/chihuahua-ai-guide-demo-ru-final-v1.webm; docs/videos/chihuahua-ai-guide-demo-ru-final-v1-contact-sheet.png; docs/videos/chihuahua-ai-guide-demo-ru-final-v1-captions.srt; docs/videos/chihuahua-ai-guide-demo-ru-final-v1-script.md; docs/videos/chihuahua-ai-guide-demo-ru-final-v1-manifest.json; docs/videos/chihuahua-ai-guide-demo-bilingual-final-v1-manifest.json; docs/PROJECT_HISTORY.md.
- Verification: README relative-link check -> PASS; final EN/RU MP4 and contact-sheet files exist and are non-zero; pushed to `origin/main`; GitHub API confirmed `README.md` contains the EN video link, `README.ru.md` contains the RU video link, and both MP4 files exist remotely.
- Status: DONE.

### 2026-05-12 00:05:34 +03:00 — GitHub Pages video player pages
- Changed: Added public GitHub Pages video player pages because GitHub README links to MP4 blobs did not open a reliable player. Updated EN/RU README previews to open the player pages while keeping direct MP4/WebM fallback links. Added WebVTT caption copies for the HTML video tracks.
- Files: README.md; README.ru.md; docs/index.html; docs/watch-en.html; docs/watch-ru.html; docs/videos/chihuahua-ai-guide-demo-en-final-v1-captions.vtt; docs/videos/chihuahua-ai-guide-demo-ru-final-v1-captions.vtt; docs/PROJECT_HISTORY.md.
- Verification: pending.
- Status: PARTIAL.
