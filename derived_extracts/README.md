# Derived extracts (not originals)

These files are text extractions derived from the original source files, not the originals. They are kept apart from `raw/` and are not a source of record. The originals are in `raw/` and `raw/historical/`.

- One tar.gz per source (`az_official`, `ga_official`, `ca_official`, `pa_dashboard`, `pb_*` = PushBuild copies). GA is split in two parts for size.
- Members are named `<source>/<retrieved_utc>_<first 8 hex of extract SHA-256>.txt`. Identical extract content seen at several capture times is stored once, under its earliest time; the other times are in `same_content_also_at` in `derived_extracts_manifest.csv`.
- `extract_category`: "re-extracted per recovery ledger from a raw object" means the extract was produced from a raw file during a later recovery and linked to it by SHA-256. "delivered series/extract file" means the extract was handed over as a series or extract file without a raw link of its own; whether it was made at collection time is not verified here.
- `raw_sha256` and `raw_in_repo` show the linked original when a ledger gives one. `raw_in_repo` is `unknown` when no ledger gave a raw link for that extract (491 files); those are listed as they are, not tied to a raw file.
- Extract values are text lines taken from the source and have not been checked against an official result. NV extract lines with no values do not mean zero votes. CA files are combined from 8 API responses; the PA file is a document extract only.
- 3,218 unique extract files. This is not a complete set of all captures.
