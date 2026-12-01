# Cloudflare Fieldbook — Repository Contract

Offline-first reference book and runnable Cloudflare Workers examples (`Markdown` body, `catalog/`, `examples/`, anonymized historical `practice/`).

## Authority & Layout

- `docs/lifecycle.md`, `docs/publication.md`, `docs/reading-site.md`, `docs/glossary.md`, `docs/current-state.md` — editorial, build, and release specs.
- `LICENSE-STATUS.md` — explicit licensing status for prose, examples, and diagrams.
- `tools/` — `content.py`, `build_site.py`, `example_files.py`, `fieldbook.py` (`impact`, `impact-source`, `window`), `editions.py`, `render.py`, `figures.py`, `share_images.py`, `check.py`.
- `diagrams/src/` -> generated SVGs; `.build/editions/` (local output) vs `dist/` (frozen `r3` history).

## Hard Invariants

1. **No silent date drift:** Never auto-refresh `source_cutoff` or `catalog/observability-pricing.json` to the current build date.
2. **Explicit publication surface:** `tools/build_site.py` publishes via an explicit allowlist; `dist/` holds frozen historical editions (`r3`) managed only through `tools/editions.py`.
3. **PDF & visual integrity:** `tools/render.py` must embed proper CID CFF fonts (verify rendered PDFs with Poppler and native macOS preview when changing layout/fonts).
4. **Offline-by-default examples:** Examples must run and test offline without real accounts or live Cloudflare credentials.
5. **Sync before check:** Use `python3 tools/content.py sync` / `check` when updating shared tables or example references.

## Verification

```bash
python3 tools/fieldbook.py check
python3 tools/check.py
python3 tools/content.py check
.venv/bin/python -m unittest discover -s tests -v
node --test examples/health-worker/worker.test.mjs
node --test tests/*.test.cjs
```
