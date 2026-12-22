# Recipe Export — Ingestion Schema

Contract for importing Francis's recipe book into another app. The export is
regenerated weekly (Mondays) from the live book; this document describes the
file as produced, verified against the Dec 21, 2026 export (334 records). The
record count grows as new saves are pulled in — do not hard-code it.

## File

- `recipes-data-dump.json` — a JSON array of recipe records, UTF-8.
- Companion files in the same folder: `recipes-data-dump.csv` (flat view,
  including an `equipment` column) and `recipe-book.html` (standalone
  searchable page, equipment shown and searchable). Ingest the JSON; the
  others are for humans/spreadsheets.
- The file is a full snapshot each time, not a delta. Re-importing it must be
  idempotent (see "Sync semantics").

## Record fields

Every record has exactly these 11 fields:

| Field | Type | Notes |
|---|---|---|
| `id` | string | Stable primary key (Instagram media id). Unique across the file. Never reuse or renumber. |
| `title` | string | Never empty. |
| `creator` | string | Instagram handle, e.g. `"@kyungsoofit"`. Never empty. |
| `url` | string \| null | Link to the original reel. Present on all 334 records in this export, but handle null defensively. |
| `badge` | string | One of `full`, `video`, `ref`, `skip` — see below. |
| `chips` | string[] | Short metadata tags, e.g. `["559 cal", "50g protein", "Makes 6"]`. Often empty (99 of 334). Free text; parse defensively or display as-is. |
| `ingredient_groups` | object[] | `[{ "group": string, "items": string[] }]`. Group headings preserved from the source (e.g. "Burger Sauce"). This is the authoritative ingredient structure. |
| `ingredients` | string[] | Derived: `ingredient_groups` flattened in order. Verified equal to the flattening on all 334 records. Use for search/indexing; display from groups. |
| `steps` | string[] | Cooking steps, each kept whole, in order, unnumbered. Authoritative for method display and any cook-mode feature. |
| `method` | string | Derived/display form: steps numbered (`"1. ...\n2. ..."`) when steps exist. When `steps` is empty, `method` may hold a short reference note instead (the `ref` records) or be empty (`skip`). Do not parse steps back out of `method`. |
| `equipment` | string[] | Controlled vocabulary of appliances + key tools the recipe uses, e.g. `["oven", "sheet pan"]`. Empty when none identified (76 of 334 in this export; 38 of those are `ref` records, the rest mostly no-cook or reference-style recipes). See "Equipment vocabulary" below. |

Ingredient and step strings are human text with quantities embedded
(`"200g extra lean ground beef (raw weight)"`, `"½ tbsp yellow mustard"`).
There is no structured quantity/unit split in the export; a scaler/converter
must parse the leading amount itself.

## Equipment vocabulary

`equipment` tags come only from a fixed controlled vocabulary of appliances
and key tools — never free text. 258 of the 334 records in this export carry
at least one tag; 76 are empty. The 25 vocabulary terms actually present in
this export, with record counts:

| Term | Records |
|---|---:|
| `stovetop` | 136 |
| `oven` | 119 |
| `blender` | 38 |
| `air fryer` | 30 |
| `sheet pan` | 27 |
| `grill` | 20 |
| `smoker` | 15 |
| `baking dish` | 13 |
| `food processor` | 12 |
| `cast iron skillet` | 8 |
| `muffin tin` | 8 |
| `Dutch oven` | 7 |
| `hand mixer` | 3 |
| `roasting pan` | 3 |
| `microwave` | 2 |
| `pressure cooker` | 2 |
| `deep fryer` | 1 |
| `loaf pan` | 1 |
| `rice cooker` | 1 |
| `slow cooker` | 1 |
| `sous vide` | 1 |
| `springform pan` | 1 |
| `stand mixer` | 1 |
| `stockpot` | 1 |
| `waffle maker` | 1 |

Counts are per record (a record can carry several terms), so they sum to
more than 258. Later exports may include further terms from the same
controlled vocabulary as new recipes are tagged; importers should accept
any string in `equipment` but can rely on tags never being free-form
phrases.

## Badge semantics

Counts below are from the Dec 21, 2026 export (334 records).

- `full` (157) — recipe extracted from the reel caption, full fidelity.
  Groups always present; 7 have no `steps` (method text only).
- `video` (126) — recipe extracted from the video itself (no usable caption).
  Groups and steps always present.
- `ref` (51) — reference/explainer content, not a cookable recipe. 49 have
  no steps; 37 have no ingredient groups; `method` holds a summary note.
  Show as reference material or filter out of cooking views.
- `skip` (0 in this export) — not a recipe. No groups, steps, or method.
  Safe to drop at import, or keep hidden; either way don't surface in
  cooking views.

## Sync semantics

- Upsert by `id`. A record already present should be updated in place —
  fields can improve between exports (e.g. a `ref` can gain detail).
- The snapshot contains no deletion markers. A record missing from a newer
  export was removed from the book (or unsaved); if the receiving app mirrors
  the book, treat absence as removal — but only after a successful full
  parse, never on a partial/failed fetch.
- Local state in the receiving app (favorites, notes, cooked history) should
  key off `id` and survive re-imports; the export carries none of it.
- Order of records is source order, not meaningful for display; sort in-app.

## Example record (abridged)

```json
{
  "id": "18398264680153497",
  "title": "Big Mac Wonton Taco",
  "creator": "@kyungsoofit",
  "url": "https://www.instagram.com/reel/DXsMSNVDtVj/",
  "badge": "full",
  "chips": ["559 cal", "50g protein", "Makes 6"],
  "ingredient_groups": [
    { "group": "Ingredients", "items": ["200g extra lean ground beef (raw weight)", "..."] },
    { "group": "Burger Sauce", "items": ["1 tbsp light or fat free mayonnaise", "..."] }
  ],
  "ingredients": ["200g extra lean ground beef (raw weight)", "..."],
  "steps": ["Into a bowl combine the 200g extra lean ground beef, ..."],
  "method": "1. Into a bowl combine the 200g extra lean ground beef, ...",
  "equipment": ["stovetop"]
}
```

## Getting the file into the other app

- **Manual / AI chat:** upload `recipes-data-dump.json` (plus this schema).
  The weekly job keeps the file current, so always grab the latest.
- **App being built, zero-touch pull:** host the JSON somewhere with token
  auth and fetch on a schedule. Recommended shape: a private GitHub repo the
  weekly job commits to; the app fetches the raw file with a fine-grained,
  read-only bearer token scoped to that repo. Stable address, version
  history, revocable.
- **Existing app with an import API/webhook:** push instead of pull — the
  weekly job sends the JSON to that endpoint using the app's API key.
  Nothing is hosted anywhere reachable.
- The Muse side cannot enforce auth: the book app can't be exposed with
  credentials, and Muse file links expire and open for anyone holding them.
  Any authenticated fetch therefore needs the file hosted outside Muse.
- Tokens are long random secrets kept in the receiving app's config, never in
  the export file, and rotatable if leaked. Read-only scope is enough.

## Acceptance checks for an importer

1. Parses the current export; record count matches the array length; all
   `id`s unique.
2. Re-importing the same file changes nothing (idempotent upsert).
3. `ref`/`skip` records don't appear in cooking views; null `url` doesn't
   crash rendering.
4. Grouped ingredients render with headings; steps render whole and in
   order (spot-check "Big Mac Wonton Taco" — 2 groups, numbered method).
5. A record removed from a later export disappears (or is tombstoned)
   without losing local favorites/notes keyed by `id`.
6. Every `equipment` tag comes only from the controlled vocabulary (see
   "Equipment vocabulary" — e.g. `stovetop`, `oven`, `air fryer`); no
   free-text equipment phrases appear, and an empty `equipment` list
   renders without error.
