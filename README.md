# US 2026 general election results: collected originals and converted CSV

Personal archive of unofficial results for the November 3, 2026 US general election, collected from state election offices' public results feeds. Layout of the CSV files follows https://github.com/pushbuild/us-2026-election-results (CC0). The `data/` files are converted by us from the official originals in `raw/`, not copied from that repository. Its CSV files are kept separately in `third_party_pushbuild/` for comparison only.

Latest capture: 2026-11-28 16:09 UTC (2026-11-29 01:09 KST). The AZ, GA, CA and PA originals were byte-identical in every capture from 2026-11-26 22:03 UTC through this one, except CA (see below). Counting continues after election night and states certify later, so these figures are unofficial and can change.

## Folders

| folder | content |
|---|---|
| `data/` | CSV converted from the official originals: `az.csv`, `ga.csv` (state and county rows), `ca.csv` (statewide only, 8 offices) |
| `raw/` | Original public-source files as collected. AZ and GA are gzip-compressed copies of the exact bytes (SHA-256 of the uncompressed file is in `provenance/`). CA files are a JSONL we assembled from 8 API responses, so they are not single HTTP bodies. PA is the state's supplemental board PDF. Tarrant County PDF is the county reconciliation report. |
| `third_party_pushbuild/` | CSV files from the PushBuild repository (AZ, GA, MI, NV, PA), kept only for comparison. These are third-party data, not our collection. NV has candidate names only and no votes. |
| `provenance/` | Source URLs, capture times, SHA-256 hashes, which capture used which file, and the hourly change log |

## Columns of `data/*.csv`

`state, level, county, contest, candidate, party, votes, pct, contestTotalVotes, precinctsReporting, precinctsTotal, source, sourceUrl, sourceUpdatedAt, fetchedAt`

## Conversion rules

- Values come from the source as given. Fields the source does not give are left empty: `pct` and `contestTotalVotes` for AZ and GA, `contestTotalVotes` for CA, precinct counts for AZ/GA statewide rows. Nothing was computed or filled in.
- AZ and GA: `level=state` rows come from the statewide results, `level=county` rows from each county's own results ("County" removed from the name). Precinct detail is in the original but not converted.
- CA: `pct` is the source's rounded percent. `sourceUpdatedAt` is the source's own text, in local time. Precincts come from the "x of y precincts reporting" text.
- `sourceUpdatedAt` for AZ and GA is the export file's own `createdAt`. `fetchedAt` is the capture time of the file used (UTC).
- NV has no results in our collection: the PushBuild NV file lists candidate names only.

## Limits

- Collection is hourly with gaps. The scheduled 2026-11-25 09:21 KST and 2026-11-28 09:02 KST captures are missing, and changes between captures are not all guaranteed to be detected.
- CA changed between captures. `raw/ca_official_combined_*.jsonl` has 3 distinct versions, the hash prefix is in the file name; times are in `provenance/source_time_hash*.csv`.
- This is not complete coverage: AZ, GA, CA, PA (document only) and Tarrant County TX. Other states are not included.
- Unofficial data. For official numbers use each state's results site.
