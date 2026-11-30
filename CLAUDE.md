# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

### Development Server
```bash
npm run dev
```
Starts Vite dev server at http://localhost:5173 with hot-reload. Requires CORS configuration in ChurchTools admin settings under "System Settings" > "Integrations" > "API" > "Cross-Origin Resource Sharing".

### Build for Production
```bash
npm run build
```
Compiles TypeScript and builds production bundle to `dist/`.

### Preview Production Build
```bash
npm run preview
```
Tests the production build locally before deployment.

### Package for ChurchTools Deployment
```bash
npm run deploy
```
Builds the extension and creates a versioned ZIP file in `releases/` directory. The ZIP filename includes project name, version from package.json, and git commit hash.

### Release via GitHub Actions
To publish a new release:
1. Update `version` in `package.json` and add an entry in `CHANGELOG.md`
2. Commit and push to `main`
3. Tag the commit and push the tag:
   ```bash
   git tag v<version>
   git push origin v<version>
   ```
The `.github/workflows/release.yml` workflow will automatically build the project, create the ZIP via `scripts/package.js`, and publish a GitHub Release with the ZIP attached. Release notes are extracted from the matching `CHANGELOG.md` section (falls back to auto-generated notes if not found).

## High-Level Architecture

### ChurchTools Extension System

This is a **ChurchTools extension** that runs in the ChurchTools web interface. The extension uses:
- `VITE_KEY` environment variable as the extension identifier
- Vite's base path configuration: `/ccm/${VITE_KEY}/` (see vite.config.ts)
- ChurchTools client library for API authentication and requests

### Authentication Flow

The extension handles authentication differently in dev vs production:
- **Development**: Automatically logs in using `VITE_USERNAME` and `VITE_PASSWORD` from .env (see main.ts:39-43)
- **Production**: Uses existing ChurchTools session (no credentials needed)
- Base URL is read from `window.settings.base_url` (production) or `VITE_BASE_URL` (development)

### Application Flow

1. **Initialization** (main.ts:initApp)
   - Parallel fetch: current user, calendars, and appointment tags
   - Renders UI with calendar/tag selection, time range, and export options

2. **Form Submission** (main.ts:handleFormSubmit)
   - Fetches appointments for selected calendars and date range
   - Applies filters: visibility (public/private/all) and tags
   - Saves current form settings to localStorage via `saveSettings()`
   - Generates PDF or Excel based on button clicked

3. **PDF Generation** (pdf/CalendarBuilder.ts)
   - Uses pdfmake library with custom grid layout
   - GridCalculator computes cell dimensions based on page size/orientation
   - CalendarEntry models appointments with multi-day support
   - Supports calendar colors with automatic contrast text
   - Optional legend showing calendar categories

4. **Excel Export** (xlsx/ExcelExporter.ts)
   - Uses ExcelJS to create spreadsheet with appointment details
   - Hyperlinks for URLs and images
   - Auto-filter and alternating row colors by month

### Settings Persistence

User form selections are persisted to `localStorage` under key `ct-pdfcalendar-settings` (see `UserSettings` interface in `types/calendar.types.ts`). This includes calendar/tag selections, time range (plus `customStartDate`/`customEndDate` as `YYYY-MM-DD` for the `custom` range), page size, orientation, visibility, and checkbox options.

- **Save**: `saveSettings()` is called after each form submission in `handleFormSubmit()`
- **Load**: `restoreSettings()` is called at the end of `renderApp()` after the DOM is built
- Restoring also updates "select all" checkbox states (checked/indeterminate) via `updateSelectAllState()`
- Storage errors (quota exceeded, corrupt data) are silently ignored

### Key-Value Store System

The extension includes a sophisticated KV storage wrapper (utils/kv-store.ts) for persisting data in ChurchTools. See key-value-store.md for comprehensive documentation.

**Storage hierarchy:**
```
Extension Module (identified by VITE_KEY)
└── Data Categories (organize related data, e.g., "settings", "cache")
    └── Data Values (JSON key-value pairs)
```

**Important KV Store Notes:**
- All data values are stored as JSON strings
- Use `getOrCreateModule()` in development (auto-creates module if missing)
- Use `getModule()` in production (module created during extension installation)
- All KV functions accept optional `moduleId` parameter (defaults to current extension)
- Category functions use "shorty" (short name) for lookups
- `createCustomDataValue()` returns the created value object with its ID

### Type System

ChurchTools API types are defined in:
- `utils/ct-types.d.ts` - Core ChurchTools types (Person, CustomModule, etc.)
- `types/calendar.types.ts` - Calendar-specific types (CTCalendar, CTAppointment, etc.)

The ChurchTools client returns data in two formats:
```typescript
// Wrapped response
{ data: CTCalendar[] }

// Direct response
CTCalendar[]
```

API wrappers handle both: `response.data ?? response` (see services/churchtools-api.ts)

### Date Handling

Date utilities (utils/date-utils.ts) provide:
- `calculateDateRange()` - Converts TimeRange enum to start/end dates and month list
- `formatMonthYear()` - German month/year formatting
- Calendar grid calculations (first day of week, weeks in month, etc.)

German locale constants: `DAY_NAMES_DE`, `MONTH_NAMES_DE`

**Timezones:** The ChurchTools API returns appointment dates as UTC/ISO strings
(`"2024-01-15T10:00:00Z"`). `new Date(...)` plus the local getters (`getHours()`,
`getDate()`, ...) yields the correct local wall-clock time everywhere — that is what
the PDF export renders. The one exception is the Excel export: ExcelJS serializes a
`Date` via `date.getTime()`, so it stores the *UTC* instant as the Excel serial
number, and Excel has no timezone concept to convert it back. `toExcelLocalDate()`
in `xlsx/ExcelExporter.ts` shifts by `getTimezoneOffset()` so the sheet shows local
time. Any new date cell in the Excel export must go through that helper.

### PDF Grid System

CalendarBuilder uses a sophisticated grid layout:
1. **Page dimensions** calculated by GridCalculator based on page size/orientation
2. **Week grid** computed with margins (top for title, bottom for legend)
3. **Cell placement** handles multi-day appointments with continuation markers
4. **Color system** uses ColorUtils for hex/RGB conversion and contrast calculation

Multi-day appointments span cells horizontally and show continuation indicators when spanning weeks.

### Font Measurement with pdfmake Metrics

Text width estimation (for adaptive font sizing and legend vertical centering) uses **pdfmake's own embedded Roboto font metrics** rather than browser Canvas measurement or character width guessing. This is critical because pdfmake bundles its own Roboto font (via `vfs_fonts.js`) whose metrics differ from the browser's Roboto.

**How it works:**
1. `initFontMetrics()` creates a minimal throwaway PDF via `pdfMake.createPdf()`, then calls `getStream()` to access the internal PDFKit document
2. The Roboto font object is extracted from `pdfDoc.fontCache['Roboto'].normal`
3. `measureTextWidthPt()` calls `font.widthOfString(text, fontSize)` which returns the exact width in PDF points
4. `estimateLineCount()` uses word-by-word wrapping with measured widths to predict line counts

**Where it's used:**
- `estimateRowContentHeights()` — determines how many lines each calendar entry occupies, driving adaptive font size selection and row height distribution
- `buildLegend()` — calculates line counts per legend cell for vertical centering margins

**Important:** `initFontMetrics()` must be called (and awaited) before any text measurement. It is called at the start of `generate()`. The fallback (when font metrics are unavailable) uses `text.length * fontSize * 0.6` as a conservative estimate.

### Safari Cookie Issue

Safari has stricter cookie handling than Chrome for cross-origin requests. Solutions:
1. Use Vite proxy to route API calls through local dev server
2. Run dev server with HTTPS using mkcert

## Important Patterns

### Parallel Data Loading
Fetch independent data concurrently:
```typescript
const [user, calendars, tags] = await Promise.all([
  churchtoolsClient.get('/whoami'),
  fetchCalendars(),
  fetchAppointmentTags(),
]);
```

### ChurchTools API Date Format
API expects dates as `YYYY-MM-DD`:
```typescript
function formatDateForApi(date: Date): string {
  return date.toISOString().split('T')[0];
}
```

### Appointment Filtering
Appointments are filtered in sequence:
1. Visibility filter (public/private/all)
2. Tag filter (if tags selected)
3. Sort by start date

### Form Data Extraction
Multi-select checkboxes use `FormData.getAll()`:
```typescript
const selectedCalendarIds = formData.getAll('calendars').map(Number);
```

### Environment Variables
All environment variables must be prefixed with `VITE_` to be accessible in the application (Vite requirement).

### Dependency Overrides
`package.json` `overrides` pins transitive dependencies to fix audit findings:
- `uuid` → ^11.1.1 (exceljs 4.4.0 still pins uuid 8)
- `archiver@^8.0.0` → `readdir-glob` ^4.0.0, which pulls in the patched minimatch 11 (archiver 8.0.0 still asks for readdir-glob 3)

Drop an override once the parent package depends on a fixed version itself. `scripts/package.js` uses
archiver 8's ESM API (`new ZipArchive(...)`); archiver 8 has no default export any more.

### Changelog
A CHANGELOG.md is keept current