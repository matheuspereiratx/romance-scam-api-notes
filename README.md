# romance-scam-api-notes (Python API client)

Notes while building a Python API client for people who have been approached by a stranger online.

## Why this page

Scammers borrow photos of real people. A quick reverse face search is one of the cheapest checks you can make.

## What I did

A thin `requests` client for a face-search or OSINT API: rate limiting, retries with backoff, caching by image hash, and a `normalise` helper. I do not hard-code endpoints or response fields; set them from the provider's API docs.

## Embed code used

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

## Run it

- [ ] `pip install -e .`
- [ ] Set `HOSTED_SEARCH_URL` and `HOSTED_API_KEY` from the provider's API docs.

```bash
python -c "from romance_scam_api_notes.client import HostedClient, normalise; print(normalise(HostedClient().search('me.jpg')))"
```

## Things I ran into

- Read the provider's terms and rate limits before you automate anything.
- Only search with photos you have the right to use.

## Next

- Async client
- Result export to CSV
- Typed response models

## Related

See also https://faceecho.com (hosted face search).

Please search only for photos you have the right to use. Some notes on doing that properly are in [docs/NOTES.md](docs/NOTES.md).

MIT
