# US 2026 general election results: collected originals and converted CSV

Personal archive of unofficial results for the November 3, 2026 US general election, collected from state election offices' public results feeds. Layout of the CSV files follows https://github.com/pushbuild/us-2026-election-results (CC0). The `data/` files are converted by us from the official originals in `raw/`, not copied from that repository. Its CSV files are kept separately in `third_party_pushbuild/` for comparison only. `third_party_pushbuild/historical_e942083a_20261104/` holds the full 40-state PushBuild snapshot at a fixed commit (see below).

Latest capture: 2026-11-28 16:09 UTC (2026-11-29 01:09 KST). Counting continues after election night and states certify later, so these figures are unofficial and can change.

What was checked, and what was not: `provenance/occurrence_ledger.json` lists 25 captures from 2026-11-26 22:03 UTC to 2026-11-27 22:02 UTC. In those 25 captures the AZ, GA and PA files and the PushBuild copies had one SHA-256 each. CA had two versions (it changed at the 2026-11-27 20:01 UTC capture). Two later captures, 2026-11-28 15:08 UTC and 16:09 UTC, are listed in `provenance/source_time_hash*.csv`; the AZ, GA and PA hashes in them are the same, and CA is a third version. Captures between 2026-11-27 22:02 UTC and 2026-11-28 15:08 UTC are not in this repository and were not checked here. Earlier captures before 2026-11-26 22:03 UTC are also not included.

`provenance/sha256_to_repo_path.csv` maps each SHA-256 in the ledger to the file in this repository. The `object` and `extract` paths inside `occurrence_ledger.json` are paths in the original private archive, not links into this repository. Those object and extract files are not published here.

## Folders

| folder | content |
|---|---|
| `data/` | CSV converted from the official originals: `az.csv`, `ga.csv` (state and county rows), `ca.csv` (statewide only, 8 offices) |
| `raw/` | Original public-source files as collected. AZ and GA are gzip-compressed copies of the exact bytes (SHA-256 of the uncompressed file is in `provenance/`). CA files are a JSONL we assembled from 8 API responses, so they are not single HTTP bodies. PA is the state's supplemental board PDF. Tarrant County PDF is the county reconciliation report. |
| `third_party_pushbuild/` | CSV files from the PushBuild repository (AZ, GA, MI, NV, PA), kept only for comparison. These are third-party data, not our collection. NV has candidate names only and no votes. |
| `third_party_pushbuild/historical_e942083a_20261104/` | PushBuild snapshot at commit e942083a (committed 2026-11-04 17:18 UTC): 40 state CSVs, 129,414 rows, with its README, LICENSE, per-file SHA-256 and row counts. Third-party, unofficial. Re-downloaded from that fixed commit on 2026-11-28 16:52 UTC; a 2026-11-17 recovery of the same commit was recorded earlier but that original ZIP was not available. Not a 2026-11-04 direct observation. Compared with PushBuild HEAD 6bc40209 (2026-11-14), 31 of the 40 files have different rows or vote values and 9 differ only in `fetchedAt`/`sourceUpdatedAt` (`provenance/pushbuild_historical_vs_head_6bc40209.csv`). The historical copy is kept as it was and is not the current data. See `HISTORICAL_SNAPSHOT_NOTE.md` there. |
| `raw/historical/` | Earlier originals from our own collection, 2026-11-06 to 2026-11-26 (117 files: AZ and GA JSON gzip, CA combined JSONL, one PA PDF, one PushBuild commits API JSON). File names start with the collector's first-capture time (UTC). Files with identical bytes are stored once; later captures with the same bytes are listed in the `note` column of `provenance/historical_raw_index.csv`. |
| `derived_extracts/` | Text extractions derived from originals, kept apart from `raw/` and not a source of record: tar.gz bundles per source, plus `derived_extracts_manifest.csv` (3,623 unique extract files; capture time, extract SHA-256, linked raw SHA-256 when a ledger gave one, which extracts a delivery ledger ties to a raw object and which came as series files with no raw link; all are included as delivered, none re-parsed by us, and other times with identical content). See its README. |
| `raw/historical_user_provided/` | Michigan county results TXT handed over by the repository owner, with `MI_NOTE.md`. Kept as a historical copy; a later official version exists and is not stored here. See the note for what is and is not verified. |
| `provenance/` | `delivered_observation_ledger.csv` (3,443 capture observations from 2026-11-08 to 2026-11-28 with the original SHA-256 seen at each time and the file in this repository that holds those bytes), `historical_raw_index.csv` (one row per file in `raw/historical/`: source URL, capture time, original SHA-256 and size), `pushbuild_historical_vs_head_6bc40209.csv`, source URLs, capture times, SHA-256 hashes, which capture used which file (`occurrence_ledger.json`, with `sha256_to_repo_path.csv` to find the file in this repository), and the change log |
| `raw/historical_recovered/` | Source documents recovered on 2026-11-29 from preserved attachments, kept separate from the derived files. `tarrant_tx_2026/`: two historical Tarrant County reconciliation PDFs (a preliminary unofficial totals report signed 2026-11-04, and a placeholder posted before the final report; the placeholder has no result totals and neither is the current final reconciliation). `ca_individual_responses/`: 8 individual CA API responses, not one combined hourly original. `supporting_official/`: Fort Bend (preliminary), Pima (hand audit) and GA Report 25-09 (an August 2026 voter-list examination, not November vote totals). `user_provided/`: Michigan county turnout aggregate handed over by the repository owner, a historical copy and not a current verified state total. Recovery time is not the original collection time. |
| `derived_extracts/historical_recovered/` | Derived tables recovered on 2026-11-29 (`data/`, `henry_20261113/`, `series/`). They overlap earlier observations and must not be counted again as new events. Not a source of record. |
| `provenance/historical_recovered_20261129/` | README, `file_manifest.json` (file, size, SHA-256, original URL, kind and capture time for the 52 files above; internal attachment links were removed) and `link_restoration_20261129.csv` (links from earlier extracts to the original files' SHA-256; `bytes_in_repo` says whether the bytes are in this repository). |

## Coverage of the historical originals

- `raw/historical/` covers captures dated 2026-11-06 to 2026-11-26 (UTC, per the collector). Days with files: 11-06, 11-08 to 11-26 (11-08 holds only CA originals; the 11-08 and 11-09 AZ, GA, PA and PushBuild bytes were identical to files already listed). `provenance/historical_nov8_9_raw_occurrences.csv` lists 270 hourly raw references for 2026-11-08 to 11-09 and the file each one points to; it is a record of which bytes were seen when, with `new_object_in_this_recovery` marking files added by that recovery. 11-07 has no originals here, and the 11-06 to 11-08 span has gaps.
- The 2026-11-10 23:16 UTC capture has no original SHA ledger, so its files are listed with that limit and are not treated as verified against one.
- Some collected material exists only as extracts (no original file, `raw_in_repo` = `unknown` in the manifest). Those extracts are in `derived_extracts/` and are not tied to an original here.
- The 2026-11-06 baseline: the AZ, GA, PA and PushBuild-commits files are in `raw/historical/` and match the SHA-256 values the collector recorded for that capture. The run record for that capture lists six sources downloaded and checked, but the original files and individual SHA-256 values for the other sources were not found, so they are not published. The fixed-commit PushBuild snapshot (e942083a, same states and row counts) is a separate item and is not a copy of the 11-06 files.
- For 2026-11-27 to 2026-11-29 the delivered originals match files already in `raw/` and `provenance/` (same SHA-256), so no new files were added for that window; every capture time for it is listed in `provenance/delivered_observation_ledger.csv`. The planned 2026-11-28 09:02 KST capture was not made; adjacent captures are observations, not proof of continuous coverage.
- Time ranges between 2026-11-26 22:03 UTC and the first ledgered capture, and any captures not matched to a file, are not covered. This archive is not a complete record of all captures.
- Internal working files (logs, delivery manifests, recovery inventories, ID audits) are not published. Time-series and delta files are not published as such; their public extract content is in `derived_extracts/`.
- A 2026-11-17 recovery and a 2026-11-28 re-download are recorded as such and are not 2026-11-04 observations.

## Added on 2026-11-29 (historical recovery)

59 files were added under the `historical_recovered` folders listed above and in `SHA256SUMS.txt`. Nothing existing was changed. These additions do not claim to recover originals that the coverage notes above list as not found, and they do not explain the historical vote-count decreases. A link in `link_restoration_20261129.csv` to an original SHA-256 whose `bytes_in_repo` is `no` records which original was seen; it does not mean the original was recovered. Tarrant: the final reconciliation PDF is `raw/tarrant_final_20261128T150841Z.pdf`; the two files in `raw/historical_recovered/tarrant_tx_2026/` are earlier documents with their own status.

## Columns of `data/*.csv`

`state, level, county, contest, candidate, party, votes, pct, contestTotalVotes, precinctsReporting, precinctsTotal, source, sourceUrl, sourceUpdatedAt, fetchedAt`

## Conversion rules

- Values come from the source as given. Fields the source does not give are left empty: `pct` and `contestTotalVotes` for AZ and GA, `contestTotalVotes` for CA, precinct counts for AZ/GA statewide rows. Nothing was computed or filled in.
- AZ and GA: `level=state` rows come from the statewide results, `level=county` rows from each county's own results ("County" removed from the name). Precinct detail is in the original but not converted.
- CA: `pct` is the source's rounded percent. `sourceUpdatedAt` is the source's own text, in local time. Precincts come from the "x of y precincts reporting" text.
- `sourceUpdatedAt` for AZ and GA is the export file's own `createdAt`. `fetchedAt` is the capture time of the file used (UTC).
- NV has no results in our collection: the PushBuild NV file lists candidate names only.

## Collection method (수집 방법)

1. Source: each state's public results feed, fetched over HTTPS. AZ and GA: the Enhanced Voting ENR JSON export (URLs in `data/*.csv` and `provenance/source_time_hash.csv`). CA: the Secretary of State's results API, one call per statewide office (8 offices, URLs in `provenance/ca_combined_source_urls.txt`). PA: the Department of State supplemental board PDF. Tarrant County TX: the county's reconciliation report PDF.
2. Schedule: about once an hour, starting 2026-11-26 22:03 UTC. Some scheduled runs did not happen (see Limits), so there are gaps.
3. Storage: each fetched file is saved as received and its SHA-256 and size are recorded with the capture time (`provenance/source_time_hash*.csv`). A file that did not change between captures is stored once; `provenance/occurrence_ledger.json` shows which capture used which file. CA is the exception: our script joins 8 API responses into one JSONL file, so that file is not a single HTTP body.
4. Change detection: after each capture the vote counts were compared with the previous capture (`provenance/changes.csv`, `provenance/intervals.csv`). Only changes between the saved captures are visible.
5. Conversion: a script turns the original files into `data/*.csv` using the rules above, with no values added.
6. 수집 방법 요약: 각 주 선거관리기관의 공개 결과 파일을 약 1시간마다 내려받아 원본 그대로 저장하고 SHA-256과 수집 시각을 기록했습니다. 변환 CSV는 그 원본에서만 만들었고, 원본에 없는 값은 비워 두었습니다. PushBuild 파일은 비교용으로 따로 두었습니다.

## Limits

- Collection is hourly with gaps. The scheduled 2026-11-25 09:21 KST and 2026-11-28 09:02 KST captures are missing, and changes between captures are not all guaranteed to be detected.
- CA changed between captures. `raw/ca_official_combined_*.jsonl` has 3 distinct versions, the hash prefix is in the file name; times are in `provenance/source_time_hash*.csv`.
- `SHA256SUMS.txt` covers every file except itself and this README (264 files as of 2026-11-29; 285 files after the 2026-12-03 additions below). This is not complete coverage of our own collection: AZ, GA, CA, PA (document only) and Tarrant County TX. The 40-state historical PushBuild snapshot is third-party data, not our collection.
- Unofficial data. For official numbers use each state's results site.

## Added on 2026-12-03 (cumulative ledger and daily updates through 2026-11-30)

Only additions. No existing file was changed or deleted; `README.md` (this section, plus the file count above) and `SHA256SUMS.txt` (21 new lines) are the only edited files.

- `normalized_20261130/`: the published cumulative tables from the project site (https://us-2026-election-db.pages.dev/), copied as published on 2026-12-02. `election_changes_public.csv` and `changes.json` hold 2,195 normalized observation-change rows (increases only; CA official values), observation cutoff 2026-11-30 07:02:29 KST (20261129T220229Z); `meta.json` holds the counts and notes; `decreases.json` is a copy of the separate decrease ledger (81 observations, 76 unique keys), unchanged. Of the 2,195 rows, 183 were added on 2026-12-02: 48 rebuilt for 2026-11-25 from the evidence ZIP's CA JSONL by round, 16 taken from the 2026-11-26 page text (the 11-25 and 11-26 `changes.csv` files do not exist on the site), and 119 from the 11-27, 11-28 and 11-29 daily `changes.csv`. Per-key values were checked for continuity and duplicates. Rows are observed changes between captures, not verified vote counts, ballots or causes.
- `daily_updates_20261125_20261130/`: files published on the daily update pages (`/updates/2026-11-DD/`). For 11-27 to 11-30: `changes.csv`, `intervals.csv` (the capture-to-capture comparison list for each window, 192 source-intervals per day), `summary.json` and the daily report TXT. For 11-26 only `summary.json` exists. There are no files for 11-25 in this folder. The 11-30 `changes.csv` has only the header (0 changed rows). The 11-29 and 11-30 windows are 2026-11-28 07:02 KST to 2026-11-30 07:02:29 KST (25 observation times each).
- Not added: the daily evidence ZIPs (about 9.4 MB each) and the original capture files for 2026-11-29 and 2026-11-30. The "Latest capture" line above still describes the original files stored in `raw/`.
- The GitHub web editor added one trailing newline to `normalized_20261130/meta.json` and the five `summary.json` files while they were renamed, so those six files are one byte longer than the site copies. `SHA256SUMS.txt` lists the hashes of the files as stored here. The other 15 files are byte-identical to the site copies.
- The 11-27 to 11-29 daily changes overlap the earlier `provenance/changes.csv` and the hourly observations. Do not add them up as separate events.
