# US 2026 general election results: collected originals and converted CSV

Personal archive of unofficial results for the November 3, 2026 US general election, collected from state election offices' public results feeds. Layout of the CSV files follows https://github.com/pushbuild/us-2026-election-results (CC0). The `data/` files are converted by us from the official originals in `raw/`, not copied from that repository. Its CSV files are kept separately in `third_party_pushbuild/` for comparison only.

Latest capture: 2026-11-28 16:09 UTC (2026-11-29 01:09 KST). Counting continues after election night and states certify later, so these figures are unofficial and can change.

What was checked, and what was not: `provenance/occurrence_ledger.json` lists 25 captures from 2026-11-26 22:03 UTC to 2026-11-27 22:02 UTC. In those 25 captures the AZ, GA and PA files and the PushBuild copies had one SHA-256 each. CA had two versions (it changed at the 2026-11-27 20:01 UTC capture). Two later captures, 2026-11-28 15:08 UTC and 16:09 UTC, are listed in `provenance/source_time_hash*.csv`; the AZ, GA and PA hashes in them are the same, and CA is a third version. Captures between 2026-11-27 22:02 UTC and 2026-11-28 15:08 UTC are not in this repository and were not checked here. Earlier captures before 2026-11-26 22:03 UTC are also not included.

`provenance/sha256_to_repo_path.csv` maps each SHA-256 in the ledger to the file in this repository. The `object` and `extract` paths inside `occurrence_ledger.json` are paths in the original private archive, not links into this repository. Those object and extract files are not published here.

## Folders

| folder | content |
|---|---|
| `data/` | CSV converted from the official originals: `az.csv`, `ga.csv` (state and county rows), `ca.csv` (statewide only, 8 offices) |
| `raw/` | Original public-source files as collected. AZ and GA are gzip-compressed copies of the exact bytes (SHA-256 of the uncompressed file is in `provenance/`). CA files are a JSONL we assembled from 8 API responses, so they are not single HTTP bodies. PA is the state's supplemental board PDF. Tarrant County PDF is the county reconciliation report. |
| `third_party_pushbuild/` | CSV files from the PushBuild repository (AZ, GA, MI, NV, PA), kept only for comparison. These are third-party data, not our collection. NV has candidate names only and no votes. |
| `provenance/` | Source URLs, capture times, SHA-256 hashes, which capture used which file (`occurrence_ledger.json`, with `sha256_to_repo_path.csv` to find the file in this repository), and the change log |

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
- This is not complete coverage: AZ, GA, CA, PA (document only) and Tarrant County TX. Other states are not included.
- Unofficial data. For official numbers use each state's results site.
