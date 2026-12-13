# About — LQA Additional Course Content Source

## What it is

A public GitHub repository that acts as the single content source for the
**LQA Additional Course**. It holds the book pages, a human-readable structure
map, and machine-readable JSON indexes that apps consume to show teachers what
to teach next.

## What it contains

- `base-data/<chapter>/page-N.md` → canonical page content, authored in
  Markdown. Strict chapter names (**Islamic Alphabets**, **Kalimas and Manners**)
  and strict page titles — never rename or reorder them.
- `txt/level-1-base-structure.txt` → the whole course as an outline: chapter,
  page, and each point written as `[Topic] short description`.
- `json/level-1/<chapter>/base.json` → the machine index. **This is what apps
  should fetch.**

## The JSON contract

- Each file = one chapter:

```json
{
  "level": 1,
  "chapter": "Kalimas and Manners",
  "type": "base",
  "ageless": true,
  "pageCount": 38,
  "pages": [ ... ]
}
```

- `pages[]` is in **learning order** with sequential page numbers
  (`1..pageCount`). Order is meaningful — preserve it.
- Each page: `{ page, title, points: [ { topic, description } ] }`
  - `topic` = one word (planning label, e.g. `Tawaf`, `Repentance`)
  - `description` = 2–6 words (what the point covers)
- `"base"` means **ageless**. Age-based variants will later appear as sibling
  files (e.g. `age-5-7.json`) — `base.json` itself stays stable, so always
  fetch `base.json` as the index.

## How apps access it (raw URLs, CORS `*`, plain JSON)

```
https://raw.githubusercontent.com/SaleemHafiz/lqa-additional-course-data/main/json/level-1/<slug>/base.json
```

Chapter name → slug: lowercase, spaces → hyphens
(`Islamic Alphabets` → `islamic-alphabets`, `Kalimas and Manners` → `kalimas-and-manners`).

## Rules for consumers

1. **JSON only** — apps must not parse or fetch the Markdown.
2. Fetch one chapter's `base.json` **once** and cache it; many students may
   share a chapter.
3. Given a student's position (level + chapter + page), find that page in
   `pages[]` and present **from there onward** — page number, title, points.
4. Treat missing chapters/pages as "not published yet", not as errors.
5. The repo grows (2 more Level-1 chapters, other levels, age data) — read
   `pageCount` and `pages[]` from the data, **never hardcode totals**.
