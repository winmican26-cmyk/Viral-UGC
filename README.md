# Viral Video UGC

Live: https://micany-viral-ugc.vercel.app/app/intel

One seamless flow: **search viral videos -> rate them -> rewrite the script -> remake a better video**.

## Pipeline
- GitHub `winmican26-cmyk/Viral-UGC` (main) -> Vercel project `micany-viral-ugc` (team `mikemediainstitute-bots-projects`) auto-deploy.
- `api/gateway.mjs` is a self-contained Vercel serverless pipeline. No Fly.io backend, no required env vars.
- `POST /api/accounts/discover {niche}` searches YouTube Shorts, rates 0-100 (views, recency, hook), returns brief + videos, with curated fallback (never a dead-end 502).
- `POST /api/accounts/remix {niche,brief,video}` returns rewritten script + storyboard remake plan.
- `GET /api/health` reports pipeline status.
- Existing workspace bundle is preserved via asset rewrites in `vercel.json` to the last known-good deployment; replace with a full source build when original frontend source is recovered.
