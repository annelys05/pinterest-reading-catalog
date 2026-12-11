# pinterest-reading-catalog

Turns my Pinterest reading board into a searchable, enriched book catalog using local vision-language models, Open Library and Wikidata. Runs monthly.

> 🚧 Work in progress. See [`docs/PROJECT_PLAN.md`](docs/PROJECT_PLAN.md) for the full plan and roadmap.

## What it does

1. **Syncs** the pins on my board ([lectura](https://www.pinterest.com/ammy2000com/lectura/)): new pins are processed, removed pins are retired.
2. **Reads** each pin (cover photos, screenshots, collages, videos) with a local vision-language model and transcribes all the text in the image.
3. **Resolves** each book against Open Library, Google Books, Hardcover and Wikidata: author, year, synopsis, original language, Spanish/English editions.
4. **Asks me** about uncertain cases through GitHub Issues.
5. **Publishes** a filterable catalog to GitHub Pages.

## Stack

Python · Ollama + Qwen3-VL · pinterest-dl · ffmpeg / Whisper · SQLite · rapidfuzz · GitHub Actions · GitHub Pages

## Repo layout

```
ingest/   extract/   enrich/   review/   web/    eval/   # pipeline stages
catalog/  # enriched catalog data (committed)
gold/     # hand-labeled evaluation set (committed, no images)
data/     # raw media, database, caches (gitignored, local only)
docs/     # plan and decisions
```

## Setup

```bash
git clone https://github.com/annelys05/pinterest-reading-catalog.git
cd pinterest-reading-catalog
python -m venv .venv && .venv\Scripts\activate   # Windows
pip install -e .
copy .env.example .env                           # then fill in keys
```

## License

Code: MIT. Book covers, pin images and book metadata belong to their respective owners and are not covered by this license.
