# IG Autopilot

Schedules and publishes your Instagram posts, and replies to comments and DMs in your voice using your own AI key. Official Instagram API only, for your own Business or Creator account.

## Setup
1. Switch your Instagram to a Creator or Business account.
2. Go to developers.facebook.com, create an app, add the Instagram product, choose "API setup with Instagram login", and add your account as a tester/role. For your own account you stay in development mode, so no app review is needed.
3. Generate an access token (long-lived, 60 days; this server refreshes it automatically) and copy your Instagram user ID and the App Secret.
4. Copy `.env.example` to `.env` and fill it in. Edit `brand.json` with your voice and keyword DMs.
5. Deploy this folder to any host with Node 20.6+ and HTTPS (Render, Railway, a VPS). Run `npm start`.
6. In the Meta app, set the webhook callback URL to `https://YOUR-HOST/webhook`, the verify token to your `WEBHOOK_VERIFY_TOKEN`, and subscribe to `comments` and `messages`.

## Schedule posts
Media must be at a public HTTPS URL when it posts.

    curl -X POST https://YOUR-HOST/api/queue \
      -H "Authorization: Bearer $ADMIN_TOKEN" -H "Content-Type: application/json" \
      -d '[{"type":"IMAGE","media":["https://example.com/a.jpg"],"caption":"Hello","when":"2026-12-10T18:30:00+05:30"}]'

Types: IMAGE, REELS, CAROUSEL (media = several URLs), STORIES. Add `"ai_generated": true` to apply Instagram's AI label.
`GET /api/queue` shows status. `GET /api/review` lists comments and DMs the AI skipped for you to answer yourself.

## Dashboard API (all need `Authorization: Bearer ADMIN_TOKEN`)
- `PUT /api/upload?name=photo.jpg` with the file as the body: stores it and returns a public link (needs `PUBLIC_URL` in `.env`). Allowed: jpg, png, mp4, mov.
- `GET /api/stats`: counts of posts by status, replies today, drafts waiting.
- `POST /api/queue/ID/retry`: retry a failed post.
- `GET /api/drafts`, `POST /api/drafts/ID/approve` (optional JSON body `{"reply":"edited text"}`), `POST /api/drafts/ID/reject`: used when `REPLY_MODE=review`.
- Add `"first_comment": "#tags here"` to a post to publish hashtags as the first comment.

## Safety defaults
- `DRY_RUN=true`: replies are only printed in the logs. Watch them for a few days, then set `DRY_RUN=false`.
- `REPLY_MODE=review` saves each AI reply as a draft for you to approve instead of sending it.
- Failed posts retry twice, 10 minutes apart, before being marked failed.
- Random 15 to 60 second delay before each reply, and a daily reply cap.
- Abusive, spam, refund, legal and health messages are skipped for you to handle.
- Instagram allows one private reply per commenter within 7 days, and DM follow-ups within 24 hours of their message.
