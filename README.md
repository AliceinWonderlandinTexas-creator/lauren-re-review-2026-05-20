# Lauren Review Real Estate Summary Package

This package turns `research_brief.md` into a spouse-review-friendly single-page real estate report.

## Files

- `index.html` - GitHub Pages entry point and mobile-share-friendly report.
- `report.html` - same standalone report content under an explicit report filename.
- `research_brief.md` - source brief and sole property fact source.

## Source Caveats

- Zillow links were user-provided, but Zillow blocked bot access.
- Facts in the report come from public MLS mirrors/search snippets named in `research_brief.md`.
- Underwriting is directional first-pass screening only, not final CAD underwriting.
- Source conflicts and assumptions are left visible in the HTML instead of being resolved or hidden.

## PDF Export Plan

1. Open `index.html` or `report.html` in Chrome, Edge, or Safari.
2. Click **Print / Save PDF** in the report header, or use the browser print dialog.
3. Use Letter paper, portrait orientation, and enable background graphics.
4. Save to PDF and review page breaks around the deal cards before sending.

The HTML includes print-specific CSS, so no separate PDF build step is required.

## GitHub Pages

Upload the folder contents to a GitHub repository and enable GitHub Pages for the branch/folder containing `index.html`. The report uses inline CSS and no external dependencies, so it should render directly from GitHub Pages.
