# Changelog

## 1.3.4 (2026-11-30)

### Security
- Updated archiver 7.0.1 → 8.0.0 (and @types/archiver 7 → 8) to fix moderate `glob` and `minimatch`
  vulnerabilities; archiver is only used by `scripts/package.js` to build the release ZIP, so the
  extension itself was not affected. The script now uses archiver 8's `ZipArchive` class
- Forced archiver 8's `readdir-glob` dependency to 4.0.0 via an npm `overrides` entry scoped to archiver 8,
  which pulls in the patched minimatch 11; `npm audit` now reports no vulnerabilities

## 1.3.3 (2026-11-30)

### Maintenance
- Updated pdfmake 0.3.11 → 0.3.15 (bundles pdfkit 0.21), @churchtools/churchtools-client 1.7.3 → 1.7.4,
  vite 7.3.6 → 7.3.8, @types/pdfmake 0.3.3 → 0.3.5 and @types/node 24.13.6 → 24.19.4 (minor/patch updates)

## 1.3.2 (2026-09-19)

### Maintenance
- Updated pdfmake 0.3.7 → 0.3.11, @churchtools/churchtools-client 1.6.0 → 1.7.3,
  @types/pdfmake 0.3.1 → 0.3.3 and @types/node 24.3.0 → 24.13.6 (minor updates)
- Release workflow builds with Node.js 24 instead of the end-of-life Node.js 20

## 1.3.1 (2026-09-19)

### Security
- Updated axios, postcss, tmp, vite, esbuild, form-data, nanoid and brace-expansion to fix
  high, moderate and low severity vulnerabilities
- Forced exceljs' `uuid` dependency to 11.1.1 via npm `overrides` (exceljs 4.4.0 still pins uuid 8);
  the browser build uses exceljs' prebuilt bundle and only `uuid.v4`, so it was not affected in practice

## 1.3.0 (2026-09-19)

### Features
- Added "Letztes Jahr" export option to export all 12 months of the previous year
- Added "Benutzerdefiniert" export option with Von/Bis date inputs for a user defined date range;
  the PDF contains one page per month touched by the range, but only appointments within the range.
  The chosen dates are remembered in the saved settings

## 1.2.1 (2026-08-28)

### Improvements
- Excel export: moved the "Tags" column between "Adresse" and "Bild"

## 1.2.0 (2026-08-27)

### Features
- Excel export has a new "Tags" column (after "Titel") listing all tags of an
  appointment, comma-separated
- New option "Tags anzeigen (nur PDF)" appends the tags of an entry in brackets
  to the calendar text, e.g. `10h Gottesdienst [Musik, Jugend]`. Off by default,
  so existing PDFs are unchanged.

## 1.1.2 (2026-08-27)

### Fixes
- Excel export wrote start/end times in UTC instead of local time (appointments
  appeared 1-2 hours early, sometimes on the previous day). Times now match the
  PDF export.

## 1.1.1 (2026-04-21)

### Security
- Updated axios, follow-redirects, lodash, minimatch, brace-expansion, pdfmake, picomatch, rollup, and vite to fix moderate and high severity vulnerabilities

## 1.1.0 (2026-04-21)

### Features
- Added "Nächstes Jahr" export option to export all 12 months of the next year

## 1.0.0 (2026-02-16)

### Security
- Updated axios to fix high severity DoS and prototype pollution vulnerabilities

## 0.10.0 (2026-02-16)

### Improvements
- Increased calendar entry and legend font size from 8pt to 10pt for better readability
- Increased top page margin to 15mm for more spacing above the calendar title
- Accurate text measurement using pdfmake's own Roboto font metrics instead of
  character width estimation — fixes legend vertical centering and improves
  adaptive font sizing for calendar entries

## 0.9.9 (2026-02-16)

### Improvements
- Simplified logo fetching to use the `/logo` redirect endpoint instead of DOM
  scraping and `/api/config` fallback

## 0.9.8 (2026-02-15)

### Fixes
- Logo fetch no longer requires admin rights — first tries extracting from the
  ChurchTools DOM (works for all authenticated users), then falls back to
  `/api/config` for admins

## 0.9.7 (2026-02-15)

### Features
- Display ChurchTools site logo on the left side of the PDF calendar title row
- Logo is fetched from `/api/config` (`site_logo` field) and embedded as base64
- Gracefully skipped when no logo is configured

## 0.9.6 (2026-02-15)

### Dependencies
- Upgraded pdfmake from 0.2.23 to 0.3.4 (promise-based API, smaller bundle)
- Upgraded @types/pdfmake from 0.2.x to 0.3.x

## 0.9.5 (2026-02-15)

### Improvements
- Vertically center timestamp with calendar title in header row
- Legend cells use equal widths with last cell filling remaining space

## 0.9.4 (2026-02-15)

### Improvements
- Reduced page margins for more calendar space (10mm → 5mm)
- Added app version to PDF metadata
- Inject version from package.json via Vite build-time define

## 0.9.3 (2026-02-15)

### Improvements
- Entry backgrounds now extend edge-to-edge (no white border around entries)
- Day numbers rendered behind entries with zero flow height for tighter layout
- Full weekday names (Montag, Dienstag...) on A4 and larger page sizes
- Black calendar grid borders for sharper appearance
- Vertically centered weekday names in header row
- Separator line shown below last entry in each cell

### Dependencies
- Updated @churchtools/churchtools-client to 1.6.0
- Updated typescript to 5.9.3
- Updated vite to 7.3.1

## 0.9.2 (2026-02-15)

### Improvements
- Calendar entry backgrounds now fill the full width of the cell
- Added light gray separator borders between entries within the same day cell
- Reduced overall calendar and legend grid border width for a cleaner look

## 0.9.0 (2026-02-11)

### Features
- PDF calendar generation with monthly grid layout and multi-day event support
- Excel export with appointment details, hyperlinks, and auto-filter
- Calendar and tag selection with "select all" checkboxes
- Time range selection: current/previous/next month or full year (12 pages)
- Page sizes: A2, A3, A4, A5 in landscape or portrait orientation
- Calendar colors with automatic contrast text and optional legend
- Visibility filter (public/private/all) based on appointment `isInternal` flag
- Form settings persistence via localStorage (restored on next visit)
- PDF metadata (title, author, keywords)
- Adaptive PDF font sizing to fit content within page grid

### Infrastructure
- Cross-platform deploy script using `archiver` (works on Windows and Linux)
- Vite-based build with TypeScript
- ChurchTools extension packaging with versioned ZIP output
