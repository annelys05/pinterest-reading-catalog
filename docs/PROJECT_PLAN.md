# Project plan — Pinterest reading board → book catalog

*Repo: [`annelys05/pinterest-reading-catalog`](https://github.com/annelys05/pinterest-reading-catalog). Living document: update it whenever a decision changes.*

## Goal

Turn the Pinterest board [`ammy2000com/lectura`](https://www.pinterest.com/ammy2000com/lectura/) (~104 pins, Dec 2026) into a searchable, enriched book catalog that re-runs monthly or bi-monthly, with code, data and history on GitHub.

## Constraints

- **Free only.** Scraping instead of paid APIs; free APIs are fine, and their rate limits don't matter at this scale.
- **Local models.** No paid vision API.
- **Two machines:**
  - Personal Vivobook (i7-1255U, 16 GB, no dedicated GPU): Pinterest accessible. Runs scraping and the monthly pipeline (vision model on CPU).
  - Work Lenovo (i7-13700HX, 16 GB, RTX 5050 Laptop): Pinterest blocked. Heavy jobs only (bulk re-extraction, model comparison, fine-tuning).
  - **Nothing goes in the Altus OneDrive folder.** On the work laptop, clone to a plain local folder (e.g. `C:\dev\`) and delete it when done.
- **Spanish and English books in one catalog,** filterable by language.

## Where things run

| Offline (your laptop) | Online (GitHub) |
|---|---|
| Scraping Pinterest | Code (public repo) |
| Raw images and videos (`data/raw/`, gitignored) | Extracted and enriched text data (`catalog/*.json`) |
| Vision model extraction | Review queue (Issues) |
| | Enrichment, validation, site build (Actions) |
| | Catalog website (GitHub Pages) |

**Monthly flow:** `git pull` → `python run_pipeline.py` (sync + extract) → `git push` → Actions enrich, validate, open review issues, rebuild and deploy the site → you answer issues → Actions commit your decisions → the next `git pull` brings them back.

## Image policy

- **Raw Pinterest media is never committed** to the public repo. It's other people's content, and the videos would bloat git history.
- **Private repo `pinterest-reading-catalog-data`** holds raw media, so the work laptop can get it without Pinterest access.
- **Store for every pin:** the pin URL and the Pinterest image URL (`i.pinimg.com`). Issues and the site link to or embed these.
- **The catalog displays Open Library covers** (Covers API, by ISBN), with the source pin image as a fallback and a link back to the pin.

## Pipeline stages

Each stage is idempotent and hands off through files, so any machine can run it.

### 1. Sync (`ingest/`)
- List the board's current pin IDs and compare them with the database.
- **New pin:** download media once and process it.
- **Pin missing from the board:** soft delete (`removed_at`), hidden from the catalog. `--purge` deletes it completely.
- **Pin text changed** (hash differs): re-process the text only.
- **Books:** a book is removed only when no active pin references it.
- **Tool:** `pinterest-dl` (public board, no login).

### 2. Pin classification
- Each pin is one of: `book_single`, `book_collage` (2+ books), `book_list` (text list of titles), `video`, `not_a_book` (misplaced).
- **Misplaced pins:** preferably move them off the board on Pinterest (the next sync drops them); otherwise list them in `overrides.yaml` as `ignore`.
- **New `not_a_book` predictions** go to review, never auto-deleted.

### 3. Extraction (`extract/`)
- **Model:** local VLM (Qwen3-VL 4B on CPU / 8B on GPU via Ollama) with an enforced JSON schema.
- **One pin → many books.** Collages return a list, each book with a bounding box.
- **Per pin, store:**
  - `image_text`: verbatim transcription of ALL text in the image (blurbs, quotes, "if you liked X…"), not translated.
  - per book: `title`, `subtitle`, `author`, `series`, `cover_language`, `bbox`, `evidence`.
  - pin title, description, alt text, outbound link.
- **Video:** ffmpeg keyframes → VLM; Whisper for narration.
- Every extraction is tagged with `pipeline_version`; changing the model/prompt re-runs on cached media only.

### 4. Resolution and enrichment (`enrich/`)
- **Fuzzy match** (rapidfuzz), with a cache: Open Library → Google Books → Hardcover.
- **Work/edition model:**
  - Original language: Wikidata (P629 edition-of, P747 has-edition, P407 language). Fallback: language of the earliest Open Library edition, then review.
  - ES / EN availability: Open Library editions' languages.
- **Fields:** year, synopsis, genres/subjects, page count, ISBN, cover URL.
- **Duplicates:** the same book across pins is merged (ISBN or normalized title+author; optionally image embeddings).

### 5. Confidence ladder (free)
1. Pin text (title/description/link).
2. Local VLM.
3. Cross-check: pin text, VLM reading and API match agree → auto-accept.
4. Retry: crop, higher resolution, different prompt, more video frames, 8B model on GPU. Optional: a small local tool-using agent that searches Open Library / Wikidata / web for the hard cases.
5. Review queue (GitHub Issues), with a pluggable reviewer: you, or a `review_batch.md` export for a Claude chat.

### 6. Review (`review/`)
- **Format:** one GitHub Issue per uncertain book or pin, with the pin image (pinimg URL), the extracted fields and the top candidates.
- **Answering:** reply with a label or a choice; an Action writes the decision to `catalog/decisions.json`.
- **Decisions are reused:** they're never asked again and become eval/training data.

### 7. Catalog site (`web/`)
- **Format:** static HTML built from `catalog/*.json`, deployed to GitHub Pages.
- **Filters:**
  - language of the saved copy, original language, available in ES/EN
  - author, year, genre, personal categories, status (want / reading / read)
- **Full-text search** over titles, synopsis and `image_text`.

### 8. Evaluation (`eval/`)
- **Gold set** from Phase 0 (your corrected labels).
- **Metrics:** title/author accuracy, collage recall, match rate, review rate, compared across `pipeline_version`.

### 9. Fine-tuning (optional)
- LoRA on a small Qwen3-VL using reviewed examples, only if eval shows a real gap.

## Data model (SQLite + exported JSON)

- `pins`: pin_id, url, image_url, type, title, description, link, text_hash, first_seen, removed_at
- `extractions`: pin_id, pipeline_version, raw_json, image_text
- `works`: work_id, title, author, original_language, first_year, synopsis, subjects
- `editions`: edition_id, work_id, title, language, isbn, publisher, year, cover_url
- `pin_books`: pin_id, edition_id/work_id, bbox, confidence, status
- `decisions`: item, decision, source (you/claude/auto), date

## Repo layout

```
pinterest-reading-catalog/
├── ingest/ extract/ enrich/ review/ web/ eval/
├── catalog/          # committed: enriched JSON, decisions
├── gold/             # committed: Phase 0 labels (no images)
├── data/             # gitignored: raw media, sqlite, caches
├── docs/             # this plan, decisions log
├── .github/workflows/
├── config.yaml  .env.example  overrides.yaml
└── run_pipeline.py
```

## Roadmap

- [ ] **Phase 0:** board audit + gold set (Claude reviews the 104 pins in the browser, you correct them); flag misplaced pins
- [ ] **Phase 1:** repo scaffold + sync/ingest
- [ ] **Phase 2:** extraction (VLM + video) + eval harness
- [ ] **Phase 3:** enrichment + work/edition languages
- [ ] **Phase 4:** review queue via Issues + Actions
- [ ] **Phase 5:** catalog site + Pages
- [ ] **Phase 6:** monthly routine (Task Scheduler on the Vivobook)
- [ ] **Phase 7:** optional — agentic resolver, fine-tuning

## Decisions log

| Date | Decision |
|---|---|
| 2026-12-11 | Free tools only; scraping (pinterest-dl) over the paid/Business API |
| 2026-12-11 | Local VLM first; review queue instead of a paid fallback |
| 2026-12-11 | Sync with soft deletes; no re-download of old pins |
| 2026-12-11 | Public repo, no raw media committed; Open Library covers + pin links |
| 2026-12-11 | One catalog for ES/EN; work/edition model for originals and translations |
| 2026-12-11 | GitHub Issues as the review queue |
| 2026-12-11 | Repo `annelys05/pinterest-reading-catalog` (public, MIT); private `pinterest-reading-catalog-data` for raw media; work laptop clones to `C:\dev\` |

## Open questions

- Personal categories/taxonomy (defined during Phase 0)
- Create the private `pinterest-reading-catalog-data` repo (Phase 1)
