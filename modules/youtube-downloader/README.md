# YouTube / URL Downloader Module

First priority feature.

## Tech
- Backend: FastAPI + yt-dlp (Python library)
- Frontend: Next.js form (paste URL → select quality → download)
- Storage: Local / Cloudflare R2 / Terabox integration
- Queue: Redis + Celery for long downloads

## Features
- Paste YouTube or other yt-dlp supported URL
- Fetch metadata + available formats
- Download video/audio
- Save to film library
- Optional: Auto-split into 100MB chunks for Terabox

## Notes
YouTube bot detection is aggressive on cloud servers. Prefer cookies or self-hosted for reliability.
