# Toolora — starter website

A responsive static website with 8 browser-based utilities. No backend, API keys, database, paid library, or build step is required.

## Included tools
- IPv4 Subnet Calculator
- Bandwidth / Transfer Time Calculator
- JSON Formatter and Minifier
- Base64 Encoder / Decoder
- Word Counter
- Unix Timestamp Converter
- Percentage Calculator
- Image Compressor (browser Canvas; file stays on the device)

## Run locally
Open `index.html` in a modern browser. For local development, a static server is recommended, e.g. `python -m http.server 8000`.

## Deploy free with Cloudflare Pages
1. Create a GitHub account and a public repository named `toolora`.
2. Upload the files in this folder to the repository root.
3. In Cloudflare, open Workers & Pages → Create → Pages → Connect to Git.
4. Select the `toolora` repository.
5. Framework preset: `None`; Build command: leave empty; Build output directory: `/` (or `.` if required by the UI).
6. Deploy. Cloudflare will provide a `*.pages.dev` address.

## Before AdSense
Add and review Privacy Policy, About, Contact, Terms, and useful original content for every tool. Verify analytics and consent requirements for the audiences you serve. Apply to AdSense only when the site offers sufficient original value and meets Google's current publisher policies. Approval is not guaranteed.

## Important
The Google Fonts import is an optional external request. The site itself and tools work without it; a system font fallback is available. All tools process inputs locally in the browser except the optional font request.
