VERDICT: FIX

# QA review: dataverse_10_17026_dans_x75_ksb6 (snapshot f6c1e2a18b, reader shimadzu_txt)

## Summary
62 Shimadzu LABNIRS text exports (Hb, 10.75 Hz, 98 channels x oxy/deoxy/total) were copied exactly into SNIRF. But all
62 recordings went into one subject (sub-p001, task `unknown`, runs 1-62), while the release has two task folders
(Color, Gesture) with 31 recordings each = the paper's 31 subjects x 2 tasks. The task split is a config fix; the
subject pairing needs code because file names carry no subject ID (only study code + acquisition date/time). The
export header holds the real source-detector pairs, which were replaced by S<k>_D<k>.

## Findings

### P1-1 Subject/task assignment wrong: 31 participants x 2 tasks collapsed into one subject
- Evidence: conv/subject_map.tsv maps the folder name `csv` to p001; `subject rules {'auto:folder': 62}`. Census
  paths: `gesture_stroop/Color/csv/<code>_<date>_<time>.TXT` (31) and `gesture_stroop/Gesture/csv/…` (31). The prefix
  is a study code (one value for 56 files; three other codes with 2 files each), not a subject ID; the export header
  ID/Name fields hold the same study codes. Each Color file has a Gesture file from the same day within ~5-30 min
  (31 pairs; one pair crosses an hour boundary, so a date+hour regex gives 32 groups). Paper: 31 subjects.
- Fix: config `task_regex` `gesture_stroop/(Color|Gesture)/` (tested: 31 + 31). Subjects: NEEDS_CODE 1 (pair by
  nearest start time on the same date, or an explicit depositor-side path->label map), `subjects_expected` 31.
  Labels must stay p### (the raw grouping key contains acquisition dates).

### P1-2 README Conversion text false for this release
- "The tables carry no probe layout … not optode identities": each export has the pair line above the `ch-` header,
  e.g. `(1,1)(2,1)(2,2)(3,2)(4,1)(2,3)(5,2)…` (98 pairs). channels.tsv/nirs.json give S1_D1…S98_D98 and 98 sources,
  98 detectors. Fix: NEEDS_CODE 2 (same as Shimadzu reader fix elsewhere); until then reword.

### P2-1 Probe wavelengths taken from paper text
- SNIRF probe wavelengths [780, 805] nm come from the paper (reader note), data are Hb only. Paper is confirmed
  (repo/reverse/title), so acceptable if labelled "paper value"; the README notes do, the SNIRF cannot. LABNIRS
  normally uses three wavelengths; check the quoted sentence or drop wavelengths. Also processed channels have
  wavelengthIndex issues in this writer (see osf_93p5e review: index 0).

### P2-2 Authors string mangled
- dataset_description Authors ["J. Dr. Noah"] (DataCite creator verbatim, title inside the name). Fix (config):
  `authors` ["Noah, J."]; keep the DataCite string only in README "Creators (repository metadata)".

### P3-1 HTML entities in README
- "Original description" shows `&lt;p&gt;…&lt;/p&gt;`. Fix (code): unescape HTML and strip tags in dataset_text.py.

### P3-2 Not-converted content
- 62 `.csv` protocol/event files next to the exports (header: protocol name of a 15-15-15 x6 block design,
  `Records,0`, a full acquisition date — correctly left out), 62 .OMM binaries, SPM first-level results (img/hdr/mat),
  repository XML. Add a `not_converted_note`; mention that the protocol files record 0 markers, so events are absent
  in the release (README "no event markers" is then supported).

## Checks performed
- Packet, config, census record + row (DataCite creator, 6.41 h, 62 TXT), regex tests on all 62 TXT paths.
- Source exports: Mark/Task columns in 8 files (only 0 and a start flag "0Z"), pair line, header ID/Name kind
  (study codes, no per-subject ID), one .csv protocol file header.
- Pairing check of Color vs Gesture start times per date (31 pairs; 1 crosses an hour).
- dataset_description: CC0-1.0, links incl. confirmed paper, GeneratedBy, SourceDatasets OK.
- Privacy: dates/times only in source names and the left-out .csv/.OMM; BIDS labels p001; SNIRF dates 'unknown'
  (checked on the Shimadzu writer path); gate 0 findings.

## Not covered
- MNE load 0/62 (coordinator), SPM results, whether the three non-SSB codes are pilots (paper: 31 subjects, so they
  are counted as subjects here).

## NEEDS_CODE
1. convert.py: subject grouping for releases without subject IDs: config `subject_pair_by_time` (group files across
   task folders by same date and nearest start time, max gap e.g. 60 min) or `subject_map` {path regex: label};
   labels p###; source names with dates added to forbidden tokens.
2. readers_vendor.py read_shimadzu_txt: parse the `(t,r)` pair line into sourceIndex/detectorIndex.
3. dataset_text.py: HTML-unescape and strip tags in repository descriptions.

## PROPOSED_CONFIG
```json
{
  "reader": "shimadzu_txt",
  "table_note": "Shimadzu text exports; only files whose header ends in a Time(sec)/oxyHb table are signals.",
  "allow_failures": false,
  "task_regex": "gesture_stroop/(Color|Gesture)/",
  "subjects_expected": 31,
  "subjects_evidence": "31 Color + 31 Gesture exports, paired by acquisition day and start time; paper: 31 subjects",
  "authors": ["Noah, J."],
  "events_note": "The exports carry no event markers (Mark column 0 apart from a start flag) and the accompanying protocol files record 0 events.",
  "not_converted_note": "Not converted: Shimadzu .OMM binaries, the per-recording protocol files (.csv; 0 event records), SPM first-level results (img/hdr/mat) and repository XML."
}
```
