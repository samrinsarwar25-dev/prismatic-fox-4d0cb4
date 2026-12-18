---
name: reference-media-pipeline
description: Working route for getting images/videos onto Instagram from the cloud session, plus known tool limits
type: reference
---

- Instagram posting: Composio `INSTAGRAM_POST_IG_USER_MEDIA` with `image_file`/`video_file`
  `{name, mimetype, s3key}`; get s3key via `upload_local_file()` in COMPOSIO_REMOTE_WORKBENCH.
  Carousel = item containers with `is_carousel_item: true`, then a `CAROUSEL` parent with
  `children` + caption, then `INSTAGRAM_POST_IG_USER_MEDIA_PUBLISH`.
- Local session ↔ workbench have no shared network. Local can reach GitHub; the repo
  samrinsarwar25-dev/prismatic-fox-4d0cb4 is public, so push files to a temp branch and the
  workbench fetches them from raw.githubusercontent.com. Branch deletion via gh API / git push
  is blocked by the proxy — the user must delete temp branches herself.
- Workbench → local: print base64 in ≤32 KB chunks with `_save_result_to_file`, decode locally.
- Free public-domain photos: Wikimedia Commons API (filter LicenseShortName = Public domain / CC0;
  "(Unsplash)" files are CC0). Rate-limits hard — sleep 8–10 s between calls.
- Limits seen 18 Dec 2026: Composio Instant wallet empty (Gemini image gen blocked);
  Hugging Face ZeroGPU quota exhausted; workbench has no ffmpeg — `pip install imageio-ffmpeg`
  works but 1080x1920 x264 renders get OOM-killed (try lower res/ultrafast or render elsewhere).
- Google Drive (Composio account googledrive_subway-godful) holds campaign files; the
  first-party Google Drive connector could not see a file created via Composio.
