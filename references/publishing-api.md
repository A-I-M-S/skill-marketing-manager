# Publishing API Guides

## Instagram — Meta Graph API

**Use for:** Publishing reels, photos, stories, and managing comments via API.

### Setup Steps

1. Create a **Meta App** at https://developers.facebook.com/
   - App type: Business
2. Add **Instagram Graph API** product to the app
3. Configure **Instagram Business Account** — link your IG account as a professional account
4. Request permissions:
   - `instagram_basic` — profile access
   - `instagram_content_publish` — publish content
   - `instagram_manage_comments` — manage comments
   - `pages_read_engagement` — if using Facebook Page linked to IG
5. Generate **User Access Token** via OAuth flow
6. Store token securely in `credentials/instagram-api.json` or OpenClaw credentials store

### Publishing a Reel (cURL example)

```bash
# 1. Get Instagram User ID
curl -F "access_token=YOUR_TOKEN" \
  "https://graph.facebook.com/v19.0/me/accounts"

# 2. Create container (upload video)
curl -X POST "https://graph.facebook.com/v19.0/{ig-user-id}/media" \
  -F "video_url=https://your-server.com/video.mp4" \
  -F "caption=Your caption here #instagram #reels" \
  -F "access_token=YOUR_TOKEN"

# 3. Publish (check status first)
curl -X POST "https://graph.facebook.com/v19.0/{ig-user-id}/media_publish" \
  -F "creation_id={container-id}" \
  -F "access_token=YOUR_TOKEN"
```

### Limitations

- Video must be hosted on a public URL for Instagram to fetch
- Caption limit: 2,200 characters
- Hashtags in comments don't count toward reach
- API review by Meta can take 24–48 hours for new apps

### Fallback

If API fails or is unavailable, switch to **Browser MCP** on the 24/7 standby PC. See browser-automation skill.

---

## TikTok — TikTok Business API

**Use for:** Publishing videos, managing comments, fetching analytics via TikTok Business API.

### Setup Steps

1. Apply for **TikTok Developer Account** at https://developers.tiktok.com/
2. Create an app — select "Content Posting" as the capability
3. Request permissions:
   - `video.upload` — upload videos
   - `video.publish` — publish content
   - `comment.read` / `comment.write` — manage comments
   - `analytics` — access metrics
4. Complete **Business Verification** (required before going live)
5. Generate **Access Token** via OAuth 2.0 flow
6. Store token in `credentials/tiktok-api.json` or OpenClaw credentials store

### Publishing a Video (cURL example)

```bash
# 1. Upload video chunk
curl -X POST "https://open.tiktokapis.com/v2/video/upload/" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -F "file=@video.mp4" \
  -F "title=Your video caption" \
  -F "privacy_level=SELF_ONLY" \
  -F "disable_comment=0" \
  -F "disable_duet=0" \
  -F "disable_stitch=0"

# 2. Publish
curl -X POST "https://open.tiktokapis.com/v2/video/publish/" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -F "video_id=YOUR_VIDEO_ID"
```

### Limitations

- Requires Business Verification (can take 3–7 business days)
- Video file size limit: 2GB (Pro accounts higher)
- Title: max 150 characters
- Not all regions/countries supported — check TikTok API docs

### Fallback

If API fails or is unavailable, switch to **Browser MCP** on the 24/7 standby PC. See browser-automation skill.

---

## Browser MCP Fallback Setup

If both APIs are unavailable or cost-prohibitive, fall back to Browser MCP:

1. **Dedicated PC** runs 24/7 with OpenClaw browser MCP server active
2. **Login** to Instagram Creator Studio (https://studio.instagram.com/) and TikTok Business Center (https://business.tiktok.com/) on that device
3. Agent uses `browser` tool with that node to:
   - Navigate to creator dashboard
   - Upload and publish content
   - Read comments/messages
4. All publish actions are logged with the method used:
   ```
   [2026-05-12] Published Instagram reel via Browser MCP (API unavailable)
   [2026-05-12] Published TikTok video via Meta Graph API
   ```

### When to Escalate

If Browser MCP also fails → Alert owner on Telegram:
> "Publishing failed on both API and Browser MCP. Manual intervention needed. Platform: Instagram | URL: https://studio.instagram.com/content/publishing"

---

## Credentials Storage

Store all API credentials in `~/.openclaw/credentials/` with proper permissions:

```bash
chmod 600 ~/.openclaw/credentials/instagram-api.json
chmod 600 ~/.openclaw/credentials/tiktok-api.json
```

Never log raw API keys/tokens in memory files or reports.