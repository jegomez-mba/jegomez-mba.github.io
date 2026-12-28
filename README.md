[lesson_remix_studio_readme.md](https://github.com/user-attachments/files/36947320/lesson_remix_studio_readme.md)
# Lesson Remix Studio

Lesson Remix Studio helps secondary educators upgrade lessons they already teach without rewriting their pacing guides or starting from scratch. Teachers begin by setting their grade, subject, and place—and optionally selecting from sample cards or uploading/pasting an existing document (parsed privately in the browser)—before picking one or more lenses (*Make it Local*, *Make it Student-Driven*, *Connect to Water & Climate*, and *Shift Power & Voice*) and an effort tier ranging from a quick micro-shift to a multi-day redesign. When remixed, the studio routes the lesson and preferences through a proxy service (with an automatic built-in fallback guide if offline or throttled) to produce a concrete, classroom-ready package: a before-the-bell prep checklist, a minute-by-minute timeline of exact swaps and verbatim prompts, a copy-pasteable slide block, reflection callouts on power and watersheds, and one-click copy or `.txt` export.

Under the hood, the front end runs as a self-contained single-file HTML/CSS/JS application with client-side parsers (`pdf.js`, `mammoth.js`, and `JSZip` + XML slide extraction) so `.pdf`, `.docx`, and `.pptx` files are read locally without server storage. Remix and sample-refresh requests are sent as JSON `POST` payloads with a structured response schema and timeout/retry guards to a Cloudflare Worker edge proxy, which handles CORS preflight headers, origin checks, payload caps, and secret injection before forwarding upstream; if the proxy times out, hits rate limits, or is unreachable, the client deterministically falls back to keyword/structure detection and template synthesis in memory.

## Privacy & Local File Handling

- Uploaded `.txt`, `.md`, `.csv`, `.pdf`, `.docx`, and `.pptx` files are parsed in the browser and are not uploaded to a file-storage server.
- API credentials are kept out of the front-end HTML and stored as secrets in the Cloudflare Worker.

## Setup Overview

1. **Deploy the proxy (`worker.js`):** Create a Cloudflare Worker, paste `worker.js`, and configure the required secret and optional `ALLOWED_ORIGIN` setting.
2. **Connect the front end (`index.html`):** Set `window.LESSON_REMIX_PROXY_URL` to your deployed Worker URL and host `index.html` on GitHub Pages.
3. **Embed (optional):** Embed the GitHub Pages URL in Google Sites using **Insert → Embed → By URL**.
