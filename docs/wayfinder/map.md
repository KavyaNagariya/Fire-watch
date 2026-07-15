# Wayfinder Map: AI Session Memory & Context Injector Extension

## Destination

Design and specify a Firefox/Zen browser extension that stores chat sessions from ChatGPT, Claude, and Gemini in local browser storage (IndexedDB), injects local context files into prompts, and exports sessions as Markdown files.

## Notes

- **Platform:** Firefox (Zen Browser) WebExtensions (Manifest V3 preferred).
- **Tech Stack:** HTML/CSS/JS (Vanilla) for popup interface and content scripts.
- **Data Storage:** `IndexedDB` or `browser.storage.local` inside the browser.
- **Externalization:** Direct downloads of individual sessions as `.md` and database backup exports as `.json`.

## Decisions so far

*None yet.*

## Not yet specified

- Automated sync with a local directory (out of scope for MVP, but potential future enhancement).
- Context parsing for non-text file types (e.g. PDFs, images).
- Dynamic model selection tracking (detecting whether GPT-4o, Claude 3.5 Sonnet, or Gemini 1.5 Pro is active).

## Out of scope

- Real-time network payload interception (relying instead on on-demand DOM scraping).
- Multi-device cloud sync (keeping data strictly local for privacy).
