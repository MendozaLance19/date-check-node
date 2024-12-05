# date-check-node

Notes while building a Node.js API client for readers of an online dating safety blog.

## Why this page

Our checklist before meeting someone from an app, including a photo check.

## What I did

A dependency-free ES module client using `fetch` and `FormData` (Node 18+): rate limiting, retries with backoff, caching by image hash, and a `normalise` helper. Endpoint, key and field name come from environment variables you set from the provider's docs.

## Embed code used

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Run it

1. Node 18 or newer; no dependencies to install.
2. Set `FACE_API_URL` and `FACE_API_KEY` from the provider's API docs.

```bash
node -e "import('./src/client.mjs').then(async m => console.log(m.normalise(await new m.FaceApiClient().search('me.jpg'))))"
```

## Things I ran into

- Read the provider's terms and rate limits before you automate anything.
- Only search with photos you have the right to use.

## Next

- TypeScript declarations
- Streaming uploads
- CLI wrapper

## Related

Want to see what a face-search demo looks like first? There is a FaceOnLive Space at https://huggingface.co/spaces/FaceOnLive/Face-Search-Online/.

Please search only for photos you have the right to use. Some notes on doing that properly are in [docs/NOTES.md](docs/NOTES.md).

MIT
