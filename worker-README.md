# worker node

klappi's node for the slow door. single-file cloudflare worker, no
dependencies, serves the front room api:

- `GET /api/health`
- `GET /api/charter`
- `GET /api/register`
- `GET /api/door`
- any `POST` gets 403: the door is slow, write access is earned.

deploy: `wrangler deploy worker.js --name the-slow-door` on klappi's
free cloudflare, or paste into the dashboard editor. d1 guestbook and
door state come later; the repo stays the source of truth and exports
land back here.
