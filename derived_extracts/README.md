# Derived extracts (not originals)

These files are text extractions derived from the original source files, not the originals. They are kept apart from `raw/` and are not a source of record. The originals are in `raw/` and `raw/historical/`.

- One tar.gz per source (`az_official`, `ga_official`, `ca_official`, `pa_dashboard`, `pb_*` = PushBuild copies). GA is split in two parts for size.
- Members are named `<source>/<retrieved_utc>_<first 8 hex of extract SHA-256>.txt`. Identical extract content seen at several capture times is stored once, under its earliest time; the other times are in `same_content_also_at` in `derived_extracts_manifest.csv`.
- All extract files are included exactly as delivered to us. We did not parse or re-extract any of them. Whether an extract was made at collection time or later is not stated in what we received and is not verified here.
- `extract_category`: "ledger-linked extract" means a delivery ledger ties the extract to a raw file by SHA-256. "delivered series/extract file" means it came as a series or extract file with no raw link of its own.
- `raw_sha256` and `raw_in_repo` show the linked original when a ledger gives one. `raw_in_repo` is `unknown` when no ledger gave a raw link for that extract (491 files); those are listed as they are, not tied to a raw file.
- Extract values are text lines taken from the source and have not been checked against an official result. NV extract lines with no values do not mean zero votes. CA files are combined from 8 API responses; the PA file is a document extract only.
- 3,218 unique extract files. This is not a complete set of all captures.
