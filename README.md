# Falcon Training — Coach Walkthrough

Public static share page for the coach review walkthrough video.

## Share URLs (public repo)

- **Player page (jsDelivr):** https://cdn.jsdelivr.net/gh/Dr-Mazz/falcon-training-coach-walkthrough@main/index.html
- **Player page (raw.githack):** https://raw.githack.com/Dr-Mazz/falcon-training-coach-walkthrough/main/index.html
- **Repo:** https://github.com/Dr-Mazz/falcon-training-coach-walkthrough

The page loads `chapters.json` and assembles the MP4 from `video-chunks/` when a direct `.mp4` file is not present.

## Local preview

```bash
python3 -m http.server 8080 --bind 127.0.0.1
```
