# Toolora

Toolora is a static, browser-first collection of 24 free online utilities. It has no backend, API keys, database, paid runtime dependency or build step.

## Included tools

- **Network (5):** IPv4 Subnet Calculator, IPv4 to Binary Converter, IPv4 Address Validator, MAC Address Formatter, Common Port Lookup
- **Developer (6):** JSON Formatter, Base64 Encoder / Decoder, URL Encoder / Decoder, HTML Entity Encoder, UUID Generator, SHA Hash Generator
- **Unit Converters (4):** Length, Weight, Temperature, Data Storage
- **Image & File (2):** Image Compressor, Image Dimensions Checker
- **Text (3):** Word Counter, Text Case Converter, Remove Duplicate Lines
- **Calculators (2):** Bandwidth Calculator, Percentage Calculator
- **Date & Time (2):** Unix Timestamp Converter, Date Difference Calculator

## Run locally

Open `index.html` in a modern browser. For local development, run `python -m http.server 8000` in this directory and open `http://localhost:8000`.

## Deploy free with Cloudflare Pages

- Connect the GitHub repository to Cloudflare Pages.
- Framework preset: `None`.
- Build command: leave empty.
- Build output directory: `/` (or `.` if required by the dashboard).
- Deploy.

## Architecture

- `index.html`, `styles.css`, `app.js`: shared site shell, design system and browser-side tool runtime.
- `tools/<tool-id>/index.html`: individual static SEO landing pages for each tool.
- `ARCHITECTURE.md`: product decisions, tool inventory, roadmap and release quality gates.
- `about.html`, `privacy.html`, `terms.html`, `contact.html`: supporting pages.
- Theme and metric/imperial preferences are saved in local storage.
- Most tools process inputs locally. Image tools use browser Canvas; hashing uses Web Crypto.

## Before final production launch

The final public Cloudflare URL has not been confirmed in this package. Add canonical URLs, an absolute-URL sitemap and the sitemap directive in `robots.txt` only after confirming that hostname. Privacy and Terms are starter drafts and must be reviewed against actual hosting, analytics, advertising and legal requirements. Tool-specific content should be expanded with examples and FAQs before investing heavily in SEO. Currency Converter is planned for a later release and is not part of these 24 tools.

## Important limitations

- The port reference is a small built-in list, not a complete IANA registry.
- IPv4 classification is an informational hint, not a routing/security decision.
- Image compression uses browser Canvas and may not preserve all metadata or transparency when exporting JPEG.
- SHA-1 is included for compatibility checks, not security-sensitive use.
- Tool outputs should be independently checked before critical use.
