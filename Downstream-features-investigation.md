# Downstream features — prior-request investigation

Investigated 2026-10-25, before opening discussions/PRs upstream (`liketrek/TREK`).
Searches covered the issue tracker (GitHub search API) and the Discussions board
(search UI) for: `json export`, `json import`, `itinerary json`, `export itinerary`,
`export whole trip`, `markdown`, `copy as text`, `marker photo`, `export trip`.

Our branches live on this fork, all rebased onto upstream `dev` (which contains
`main` and is 8 commits ahead of it): `feat/map-marker-mode` (`0c86239db`),
`feat/copy-markdown-export` (`c82686dcf`), `feat/itinerary-json` (`3902b48d6`),
and the combined deploy branch `v5-downstream` (the three replayed flat on `dev`).

## 1. Copy markdown itinerary export — no prior request found

Nothing asks for the itinerary as markdown text. Adjacent history:

- **#2517** (merged PR): *packing list print/PDF and Markdown/CSV export* — a good
  precedent that markdown export of a TREK document has been accepted before.
- **#2692 / #2337** (closed bugs): markdown *rendering* in PDF/mobile — shows
  markdown is treated as the app's text format, which our export follows.

Discussion angle: "Copy markdown" joins the existing export dialog (PDF / ICS / GPX);
it is the text counterpart of the PDF, aimed at pasting a plan into chat, mail or an
LLM. Transport booking detail (times with timezones, flight/train numbers, seats,
booking codes, from/to endpoints) is included.

## 2. Marker display mode (photos vs category icons) — no prior request found

- **#2358 / Journey discussions** asked to *show* geotagged photos on the map
  (opposite direction); nothing asks to pin markers to category icons.
- The setting is user-scoped, defaults to today's behaviour (`photos`), so it is
  strictly additive.

## 3. JSON itinerary export/import — no prior request found

Closest existing work, none of which covers a whole-trip JSON round-trip:

- **#1907** (merged): trip → GPX export (geometry only, no bookings/notes).
- **#2328 / #2401** (merged): collections file export/import — precedent that
  "export a document, edit it, import it back" is a wanted pattern.
- AI booking import (several issues, e.g. #2375, #2651) parses *bookings* from
  provider text — not the itinerary.
- The Discussions board keeps a pinned *[INTEGRATION REQUEST]* megathread and a
  public Kanban board; neither lists an itinerary-JSON request.

Our take: a `trek-itinerary-v1` document (trip, days, places, assignments, notes,
bookings; every row carries a stable `ref`) exported per trip and importable either
as a new trip or appended to an existing one, matching by ref/date/name+coordinates
(`feat/itinerary-json`, `3902b48d6`).
Known gaps to state in the discussion: tags and accommodations are exported but not
re-imported; new-trip import is API-only (`POST /api/trips/import-json`) until the
discussion settles whether it wants a dashboard UI.

## House rules that shape the PRs (from CONTRIBUTING + the PR template)

- Pitch each feature in the **`#github-pr` Discord channel** first, or open a
  **Discussion**; features need `Addresses discussion #N` in the PR body.
- One focused PR per feature; target `dev`, never `main`.
- Tests ship in the same PR; SonarCloud gates new code at 80% coverage, ≤3%
  duplication, A ratings — the markdown/JSON export rows share `useTripExport`
  with the existing PDF/ICS rows to keep duplication down.
- New i18n keys must land in **all 27 locales in the same commit** (precedent:
  `1f66ef1d3` for the CARTO key). All three features already do.

## Suggested discussion titles

1. `Feature: copy the itinerary as markdown (transport detail included)`
2. `Feature: marker display mode — photos when available, or always category icons`
3. `Feature: itinerary JSON export/import (trek-itinerary-v1)`
