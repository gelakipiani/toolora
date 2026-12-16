# Toolora — product and technical architecture

## Product principles

1. Free to use, browser-first and privacy-conscious.
2. Fast loading, mobile responsive and accessible by keyboard.
3. Each tool should solve one clear task, explain inputs and units, validate errors and make results easy to copy or use.
4. Avoid accounts, backend services and paid dependencies unless a future feature genuinely requires them.
5. Build reusable foundations before adding more tools.

## Current release: 24 tools

| Category | Tools |
|---|---|
| Network (5) | IPv4 Subnet Calculator; IPv4 to Binary; IPv4 Validator; MAC Formatter; Common Port Lookup |
| Developer (6) | JSON Formatter; Base64; URL Encoder/Decoder; HTML Entity Encoder; UUID Generator; SHA Hash Generator |
| Unit Converters (4) | Length; Weight; Temperature; Data Storage |
| Image & File (2) | Image Compressor; Image Dimensions Checker |
| Text (3) | Word Counter; Text Case Converter; Remove Duplicate Lines |
| Calculators (2) | Bandwidth Calculator; Percentage Calculator |
| Date & Time (2) | Unix Timestamp Converter; Date Difference Calculator |

## Runtime architecture

- `index.html`: main landing page and shared tool modal.
- `styles.css`: design tokens, responsive layout, light/dark themes and shared components.
- `app.js`: tool catalogue, filtering, rendering, validation and tool handlers.
- `tools/<tool-id>/index.html`: indexable tool-specific landing page with metadata and a launch link to the interactive tool.
- `about.html`, `privacy.html`, `terms.html`, `contact.html`: supporting trust/legal pages.
- `robots.txt`: crawler rules. Add a sitemap directive after confirming the final public hostname.

Tools are declared in a catalogue in `app.js`. Each tool has an ID, name, category, description and either a field schema or a custom view. Shared rendering and event wiring reduce duplication. Browser-only work stays in the browser: Canvas for images, Web Crypto for hashes, Intl/Date for date display and JavaScript for calculations.

## Shared preferences

- Theme preference: `toolora-theme` in local storage.
- Unit preference: `toolora-units` in local storage (`metric` or `imperial`).
- The unit preference selects sensible defaults in length, weight and temperature converters. Users can still change individual units.
- Future preferences should be added to one shared settings module rather than scattered across tool handlers.

## Currency converter — planned, not included in this release

A currency converter should be a separate tool module using a reputable exchange-rate source, with:
- clear `rate date/time` and source attribution;
- explicit base/quote currencies and conversion precision;
- cached latest rates to reduce requests;
- a clear offline/error state and no fabricated fallback rate;
- no claim that an indicative rate is a bank/card settlement rate.

The API provider and request limits should be checked before implementation. Prefer a no-key/free option if its terms and reliability fit the project.

## SEO and content

Each tool has its own static landing page with a unique title, description, category, short explanation and launch link. The home page has a site description and category navigation. The site also includes About, Privacy, Terms and Contact pages.

Before public release, confirm the real Cloudflare hostname and then add:
- canonical URLs to every page;
- a complete absolute-URL `sitemap.xml` and sitemap directive in `robots.txt`;
- Open Graph/social metadata and favicon assets if desired;
- more substantial tool-specific instructions, examples, edge cases and FAQs;
- Search Console verification and analytics only after reviewing privacy/consent obligations.

The generated legal pages are starter drafts, not legal advice. Review them against actual hosting, logging, analytics, advertising and applicable law. AdSense approval is not guaranteed; apply only after the site has meaningful original value and meets current publisher policies.

## Quality gates before every release

- `node --check app.js` passes.
- All 24 cards render and filters/search return the correct subset.
- Each tool opens and closes by mouse and keyboard.
- Valid, invalid, empty, boundary and Unicode inputs are tested.
- Subnet boundaries `/0`, `/1`, `/30`, `/31`, `/32` are verified.
- Unit conversions are checked against known reference values.
- Image handling is checked with JPEG, PNG, WebP, large images and unsupported files.
- Layout is checked at mobile, tablet and desktop widths.
- No console errors, broken links or missing static assets.
- Confirm public URL, canonical metadata and sitemap before enabling indexing.
