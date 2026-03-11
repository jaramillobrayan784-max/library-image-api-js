# Library Research Guide: Node.js API client

Notes while building a Node.js API client for library patrons doing research.

## Why this page

A research-guide page for patrons, with image tools alongside the usual databases.

## What I did

A dependency-free ES module client using `fetch` and `FormData` (Node 18+): rate limiting, retries with backoff, caching by image hash, and a `normalise` helper. Endpoint, key and field name come from environment variables you set from the provider's docs.

## Embed code used

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Run it

- [ ] Node 18 or newer; no dependencies to install.
- [ ] Set `FACE_API_URL` and `FACE_API_KEY` from the provider's API docs.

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

Related: FaceSeek's API resources page, https://www.faceseek.online/resources#api.

Be kind with it: your own photos, or someone's with their say-so. More in [docs/NOTES.md](docs/NOTES.md).

MIT
