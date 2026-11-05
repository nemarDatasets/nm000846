# Review packet: dataverse_10_17026_dans_x75_ksb6

- cid: dataverse:10.17026/dans-x75-ksb6 | family: table | census format: generic:omm; generic:txt | device: Shimadzu | licence: CC0-1.0 | census hours 6.41 | census participants unknown
- BIDS tree: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/work/dataverse_10_17026_dans_x75_ksb6/bids
- converter snapshot: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/db69ab7eac/scripts/fnirs_bids (commit db69ab7eac)
- dataset config: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/db69ab7eac/scripts/fnirs_bids/configs/dataverse_10_17026_dans_x75_ksb6.json

## Gate report
```json
{
 "id": "dataverse_10_17026_dans_x75_ksb6",
 "validator": {
  "rc": 0,
  "errors": 0,
  "warnings": 1521,
  "codes": {
   "warning:SIDECAR_KEY_RECOMMENDED": 1178,
   "warning:JSON_KEY_RECOMMENDED": 280,
   "warning:EVENTS_TSV_MISSING": 62,
   "warning:TOO_FEW_AUTHORS": 1
  },
  "schema": "1.2.7",
  "validator": null
 },
 "roundtrip": {
  "n": 62,
  "ok": 62,
  "data_exact": 62,
  "n_times_ok": 62,
  "time_equal": 62,
  "mne_ok": 62
 },
 "events": {
  "expected": 0,
  "tsv": 0,
  "src_stim_rows": 0,
  "duplicate_rows": 0,
  "placeholder_rows": 0,
  "from_source_events_tsv": 0,
  "onsets_beyond_recording": 0,
  "onset_unparsable": 0
 },
 "warnings": [],
 "privacy": {
  "n_files": 254,
  "findings": 0,
  "kinds": {},
  "tokens_checked": 2
 },
 "files": 254,
 "bytes": 428709292,
 "subjects": 31,
 "hours": 6.409,
 "verdict": "GATE_OK",
 "reasons": []
}
```
## Conversion report summary
- selected format table; formats seen {'table': 62, 'duplicates_by_fingerprint': 0}; selected 62; ok 62; fail 0; subjects 31 (census measured unknown); hours 6.409; subject rules {'pair_by_time': 62}
- errors: 0
- first and last recordings (of 62):
  - {"bids": "sub-p005/nirs/sub-p005_task-Color_nirs.snirf", "n_times_src": 4002, "n_times_out": 4002, "n_ch_src": 196, "data_exact": true, "time_equal": true, "events_src": 0, "events_tsv": 0, "events_from": "reader_stim", "fs": 10.7527, "duration_s": 372.186, "pos_dim": 0, "mne_ok": true, "notes": ["source/detector pairs from the export header pair list (98 pairs)", "Shimadzu text export (Hb values as exported; unit not stated in the file); Mark column codes -> events", "HbT channels that equal HbO+HbR of the same source-detector pair (relative difference <= 1e-4) are not converted, because mne.io.read_raw_snirf reads processed SNIRF only as optical density or HbO/HbR (dataset config exclude_hbt)", "hemoglobin values are in mM.cm (concentration x path length) as released (from the documented export convention of the software, not the dataset (Shimadzu brochure C297-E089C, Near-Infrared Opt
  - {"bids": "sub-p002/nirs/sub-p002_task-Color_nirs.snirf", "n_times_src": 4002, "n_times_out": 4002, "n_ch_src": 196, "data_exact": true, "time_equal": true, "events_src": 0, "events_tsv": 0, "events_from": "reader_stim", "fs": 10.7527, "duration_s": 372.186, "pos_dim": 0, "mne_ok": true, "notes": ["source/detector pairs from the export header pair list (98 pairs)", "Shimadzu text export (Hb values as exported; unit not stated in the file); Mark column codes -> events", "HbT channels that equal HbO+HbR of the same source-detector pair (relative difference <= 1e-4) are not converted, because mne.io.read_raw_snirf reads processed SNIRF only as optical density or HbO/HbR (dataset config exclude_hbt)", "hemoglobin values are in mM.cm (concentration x path length) as released (from the documented export convention of the software, not the dataset (Shimadzu brochure C297-E089C, Near-Infrared Opt
  - {"bids": "sub-p001/nirs/sub-p001_task-Color_nirs.snirf", "n_times_src": 4001, "n_times_out": 4001, "n_ch_src": 196, "data_exact": true, "time_equal": true, "events_src": 0, "events_tsv": 0, "events_from": "reader_stim", "fs": 10.7527, "duration_s": 372.093, "pos_dim": 0, "mne_ok": true, "notes": ["source/detector pairs from the export header pair list (98 pairs)", "Shimadzu text export (Hb values as exported; unit not stated in the file); Mark column codes -> events", "HbT channels that equal HbO+HbR of the same source-detector pair (relative difference <= 1e-4) are not converted, because mne.io.read_raw_snirf reads processed SNIRF only as optical density or HbO/HbR (dataset config exclude_hbt)", "hemoglobin values are in mM.cm (concentration x path length) as released (from the documented export convention of the software, not the dataset (Shimadzu brochure C297-E089C, Near-Infrared Opt
  - {"bids": "sub-p030/nirs/sub-p030_task-Gesture_nirs.snirf", "n_times_src": 4002, "n_times_out": 4002, "n_ch_src": 196, "data_exact": true, "time_equal": true, "events_src": 0, "events_tsv": 0, "events_from": "reader_stim", "fs": 10.7527, "duration_s": 372.186, "pos_dim": 0, "mne_ok": true, "notes": ["source/detector pairs from the export header pair list (98 pairs)", "Shimadzu text export (Hb values as exported; unit not stated in the file); Mark column codes -> events", "HbT channels that equal HbO+HbR of the same source-detector pair (relative difference <= 1e-4) are not converted, because mne.io.read_raw_snirf reads processed SNIRF only as optical density or HbO/HbR (dataset config exclude_hbt)", "hemoglobin values are in mM.cm (concentration x path length) as released (from the documented export convention of the software, not the dataset (Shimadzu brochure C297-E089C, Near-Infrared O
  - {"bids": "sub-p031/nirs/sub-p031_task-Gesture_nirs.snirf", "n_times_src": 4000, "n_times_out": 4000, "n_ch_src": 196, "data_exact": true, "time_equal": true, "events_src": 0, "events_tsv": 0, "events_from": "reader_stim", "fs": 10.7527, "duration_s": 372.0, "pos_dim": 0, "mne_ok": true, "notes": ["source/detector pairs from the export header pair list (98 pairs)", "Shimadzu text export (Hb values as exported; unit not stated in the file); Mark column codes -> events", "HbT channels that equal HbO+HbR of the same source-detector pair (relative difference <= 1e-4) are not converted, because mne.io.read_raw_snirf reads processed SNIRF only as optical density or HbO/HbR (dataset config exclude_hbt)", "hemoglobin values are in mM.cm (concentration x path length) as released (from the documented export convention of the software, not the dataset (Shimadzu brochure C297-E089C, Near-Infrared Opt
- aggregates over recordings: {'data_exact': 62, 'time_equal': 62, 'mne_ok': 62, 'optodes_differ_from_first_run': 0, 'pos_dim_0': 62, 'events_from_reader_stim': 62}

## Tree (top level + first subject; tree total 254 files)
- README
- code
- dataset_description.json
- participants.json
- participants.tsv
- sub-p001
- sub-p002
- sub-p003
- sub-p004
- sub-p005
- sub-p006
- sub-p007
- sub-p008
- sub-p009
- sub-p010
- sub-p011
- sub-p012
- sub-p013
- sub-p014
- sub-p015
- sub-p016
- sub-p017
- sub-p018
- sub-p019
- sub-p020

## dataset_description.json
```
{
  "Name": "fNIRS during conflicting gestures and words in healthy adults (Noah et al. 2017)",
  "BIDSVersion": "1.10.0",
  "DatasetType": "raw",
  "License": "CC0-1.0",
  "Authors": [
    "Noah, J."
  ],
  "ReferencesAndLinks": [
    "https://doi.org/10.17026/dans-x75-ksb6",
    "https://doi.org/10.1371/journal.pone.0173525"
  ],
  "GeneratedBy": [
    {
      "Name": "fnirs_bids converter (ieeg-discovery-agent, scripts/fnirs_bids)",
      "Version": "db69ab7eac",
      "CodeURL": "https://github.com/bruAristimunha/ieeg-discovery-agent/tree/fnirs-bids/scripts/fnirs_bids",
      "Description": "Conversion of the public release to BIDS-NIRS for a private NEMAR copy"
    }
  ],
  "SourceDatasets": [
    {
      "DOI": "doi:10.17026/dans-x75-ksb6",
      "URL": "https://doi.org/10.17026/DANS-X75-KSB6"
    }
  ],
  "HowToAcknowledge": "Please cite the original data release and the associated paper (doi:10.1371/journal.pone.0173525)."
}

```
## participants.tsv
```
participant_id
sub-p001
sub-p002
sub-p003
sub-p004
sub-p005
sub-p006
sub-p007
sub-p008
sub-p009
sub-p010
sub-p011
sub-p012
sub-p013
sub-p014
sub-p015
sub-p016
sub-p017
sub-p018
sub-p019
sub-p020
sub-p021
sub-p022
sub-p023
sub-p024
sub-p025
sub-p026
sub-p027
sub-p028
sub-p029
sub-p030
sub-p031

```
## participants.json
```
{
  "participant_id": {
    "Description": "BIDS subject label (source code kept when it is a plain code; otherwise replaced by p### to avoid identifying names)"
  }
}

```
## README
```
# Neural correlates of conflict between gestures and words: A domain-specific role for a temporal-parietal complex (fNIRS)

Private NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). It is not for publication by this deposit; please obtain and cite the original release.

## Original description (repository metadata, shortened)

&lt;p&gt;Raw and First Level Analyzed data from Shimadzu fNRIS from this project.&lt;/p&gt;&lt;p&gt;The interpretation of social cues is a fundamental function of human social behavior, and resolution of inconsistencies between spoken and gestural cues plays an important role in successful [...]

## Source

- Repository: dataverse (dataverse:10.17026/dans-x75-ksb6)
- Dataset DOI: https://doi.org/10.17026/dans-x75-ksb6
- URL: https://doi.org/10.17026/DANS-X75-KSB6
- Authors (from the source dataset description; the repository account list differs): Noah, J.
- Publication year: 2017
- Licence stated by the source: CC0-1.0 (https://creativecommons.org/publicdomain/zero/1.0/legalcode)
- Associated paper: doi:10.1371/journal.pone.0173525 (Neural correlates of conflict between gestures and words: A domain-specific role for a temporal-parietal complex) [paper link (confirmed, reverse;title)]

## Contents of this copy

- Recordings converted: 62 of 62 selected (table files in the release); subjects: 31; total duration: 6.409 h.
- fNIRS recording files found by the census, by format: {'table': 62}. Only the table files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'omm': 62, 'csv': 62, 'img': 12, 'hdr': 12, 'xml': 4, 'mat': 4}. They stay available from the source repository.
- Not converted: Shimadzu .OMM binaries, the per-recording protocol files (.csv; 0 event records), SPM first-level results (img/hdr/mat) and repository XML.
- Tasks (BIDS task labels): Color, Gesture.
- Device (census): Shimadzu.
- Signal type (census): Hb concentration (table names/headers); vendor binary (Shimadzu .omm).
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWHBO': 6076, 'NIRSCWHBR': 6076}. channels.tsv units are n/a unless the SNIRF file states a dataUnit or the Data provenance section below gives the unit.

## Participants

- participants.tsv lists the 31 converted subjects. Only participant_id is given as a column; see the notes below for what the release states about the participants.
- The release names files by study code and acquisition time only. Each participant = one Color and one Gesture export of the same day, matched by start time (7-30 min apart; sessions on the same day are >= 60 min apart). Labels p001.. follow recording order.

## Conversion

- Shimadzu LABNIRS/FOIRE text exports were written to SNIRF 1.1. Hemoglobin columns became processed channels (SNIRF dataType 99999 with dataTypeLabel HbO/HbR; BIDS types NIRSCWHBO/NIRSCWHBR; the HbT columns were left out, see the notes); values are unchanged. Source/detector indices are the probe pairs listed in the export header; no positions are stored (optodes n/a).
- Shimadzu text exports; only files whose header ends in a Time(sec)/oxyHb table are signals.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal; for channels left out by the dataset config, see the notes, the comparison is with the source without them), and by counting events independently in the source.
- 62 of 62 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.
- Notes from the readers: HbT channels that equal HbO+HbR of the same source-detector pair (relative difference <= 1e-4) are not converted, because mne.io.read_raw_snirf reads processed SNIRF only as optical density or HbO/HbR (dataset config exclude_hbt); Shimadzu text export (Hb values as exported; unit not stated in the file); Mark column codes -> events; hemoglobin values are in mM.cm (concentration x path length) as released (from the documented export convention of the software, not the dataset (Shimadzu brochure C297-E089C, Near-Infrared Optical Brain-Function Imaging Systems (2023), p.4 and p.13: https://www.shimadzu.com/an/sites/shimadzu.com.an/files)); SNIRF dataUnit left out because SNIRF/MNE have no such unit; channels.tsv units states it; probe wavelengths [780.0, 805.0, 830.0] nm (hemoglobin-only source file) from paper (confirmed link, PLoS ONE 2017, doi:10.1371/journal.pone.0173525, Europe PMC fullTextXML PMC5344449, Materials and methods > Functional Near-Infrared Spectroscopy (fNIRS) signal acquisition): "As is standard for Shimadzu NIRS devices, each emitter fiber connects to laser diodes at three wavelengths (780nm, 805nm, 830nm)." (replaces the census value '780; 805', which dropped 830); source/detector pairs from the export header pair list (98 pairs).

## Data provenance

Acquisition facts that the recording files do not state, with where each value comes from. Confidence: stated (the release), paper (associated paper), device-spec (manufacturer specification of the named model), software-convention (documented export convention of the software that wrote the files), derived-from-data (a test on the data).

| Fact | Value | Source | Quote | Confidence |
|---|---|---|---|---|
| Hemoglobin unit | mM*cm | Shimadzu brochure C297-E089C, Near-Infrared Optical Brain-Function Imaging Systems (2023), p.4 and p.13: https://www.shimadzu.com/an/sites/shimadzu.com.an/fi... | "Since the exact path traversed by the light through the body (optical path length) cannot be determined, it is not possible to calculate the Hb concentration as an absolute value. Therefore, the change in Hb (change in Hb concentration multiplied by the path length) is determined instead." Fig. axis: "Hb concentration fluctuations (mM cm)" | software-convention |

- Flag: Hemoglobin unit not stated by the release or its paper; the value comes from the device specification, a software convention or a test on the data (see Confidence), not from the dataset.
- Hemoglobin values are in mM.cm (concentration change x optical path length), as released. SNIRF has no dataUnit for this, so the SNIRF files carry none and mne.io.read_raw_snirf reads the values unscaled; channels.tsv states mM.cm. To get a concentration change, divide by the path length (source-detector distance x DPF): Shimadzu LABNIRS/FOIRE/LIGHTNIRS Hb output = concentration change x optical path length in mM*cm (manufacturer documentation); divide by the path length (sour
```
## sample sub-p001/nirs/sub-p001_task-Color_nirs.json
```
{
  "TaskName": "Color",
  "SamplingFrequency": 10.7527,
  "NIRSChannelCount": 196,
  "NIRSSourceOptodeCount": 30,
  "NIRSDetectorOptodeCount": 29,
  "RecordingDuration": 372.093,
  "RecordingType": "continuous",
  "Manufacturer": "Shimadzu",
  "SourceWavelengths_nm": [
    780,
    805,
    830
  ],
  "SourceWavelengthsDescription": "probe wavelengths from paper (confirmed link, PLoS ONE 2017, doi:10.1371/journal.pone.0173525, Europe PMC fullTextXML PMC5344449, Materials and methods > Functional Near-Infrared Spectroscopy (fNIRS) signal acquisition): \"As is standard for Shimadzu NIRS devices, each emitter fiber connects to laser diodes at three wavelengths (780nm, 805nm, 830nm).\" (replaces the census value '780; 805', which dropped 830)",
  "FactsProvenance": {
    "hb_unit": {
      "Value": "mM*cm",
      "Confidence": "software-convention",
      "Source": "Shimadzu brochure C297-E089C, Near-Infrared Optical Brain-Function Imaging Systems (2023), p.4 and p.13: https://www.shimadzu.com/an/sites/shimadzu.com.an/files/pim/pim_document_file/brochures/22410/c297-e089.pdf",
      "Quote": "\"Since the exact path traversed by the light through the body (optical path length) cannot be determined, it is not possible to calculate the Hb concentration as an absolute value. Therefore, the change in Hb (change in Hb concentration multiplied by the path length) is determined instead.\" Fig. axis: \"Hb concentration fluctuations (mM cm)\"",
      "Note": "Shimadzu LABNIRS/FOIRE/LIGHTN
```
## sample sub-p001/nirs/sub-p001_task-Color_channels.tsv
```
name	type	source	detector	wavelength_nominal	units	status
S1_D1 hbo	NIRSCWHBO	S1	D1	n/a	mM.cm	good
S1_D1 hbr	NIRSCWHBR	S1	D1	n/a	mM.cm	good
S2_D1 hbo	NIRSCWHBO	S2	D1	n/a	mM.cm	good
S2_D1 hbr	NIRSCWHBR	S2	D1	n/a	mM.cm	good
S2_D2 hbo	NIRSCWHBO	S2	D2	n/a	mM.cm	good
S2_D2 hbr	NIRSCWHBR	S2	D2	n/a	mM.cm	good
S3_D2 hbo	NIRSCWHBO	S3	D2	n/a	mM.cm	good
S3_D2 hbr	NIRSCWHBR	S3	D2	n/a	mM.cm	good
S4_D1 hbo	NIRSCWHBO	S4	D1	n/a	mM.cm	good
S4_D1 hbr	NIRSCWHBR	S4	D1	n/a	mM.cm	good
S2_D3 hbo	NIRSCWHBO	S2	D3	n/a	mM.cm	good
S2_D3 hbr	NIRSCWHBR	S2	D3	n/a	mM.cm	good
S5_D2 hbo	NIRSCWHBO	S5	D2	n/a	mM.cm	good
S5_D2 hbr	NIRSCWHBR	S5	D2	n/a	mM.cm	good
S4_D3 hbo	NIRSCWHBO	S4	D3	n/a	mM.cm	good
S4_D3 hbr	NIRSCWHBR	S4	D3	n/a	mM.cm	good
S5_D3 hbo	NIRSCWHBO	S5	D3	n/a	mM.cm	good
S5_D3 hbr	NIRSCWHBR	S5	D3	n/a	mM.cm	good
S4_D5 hbo	NIRSCWHBO	S4	D5	n/a	mM.cm	good
S4_D5 hbr	NIRSCWHBR	S4	D5	n/a	mM.cm	good
S7_D3 hbo	NIRSCWHBO	S7	D3	n/a	mM.cm	good
S7_D3 hbr	NIRSCWHBR	S7	D3	n/a	mM.cm	good
S5_D6 hbo	NIRSCWHBO	S5	D6	n/a	mM.cm	good
S5_D6 hbr	NIRSCWHBR	S5	D6	n/a	mM.cm	good
S6_D4 hbo	NIRSCWHBO	S6	D4	n/a	mM.cm	good
S6_D4 hbr	NIRSCWHBR	S6	D4	n/a	mM.cm	good
S6_D5 hbo	NIRSCWHBO	S6	D5	n/a	mM.cm	good
S6_D5 hbr	NIRSCWHBR	S6	D5	n/a	mM.cm	good
S7_D5 hbo	NIRSCWHBO	S7	D5	n/a	mM.cm	good
S7_D5 hbr	NIRSCWHBR	S7	D5	n/a	mM.cm	good
S7_D6 hbo	NIRSCWHBO	S7	D6	n/a	mM.cm	good
S7_D6 hbr	NIRSCWHBR	S7	D6	n/a	mM.cm	good
S8_D6 hbo	NIRSCWHBO	S8	D6	n/a	mM.cm	good
S8_D6 hbr	NIRSCWHBR	S8	D6	n/a	mM.cm	good
S8_D7 hbo	NIRSCWHBO	S8	D7	n/a	mM.cm	good
S8_D7 h
```
## sample sub-p001/nirs/sub-p001_task-Color_events.tsv
```

```
## sample sub-p001/nirs/sub-p001_optodes.tsv
```
name	type	x	y	z	template_x	template_y	template_z
S1	source	n/a	n/a	n/a	n/a	n/a	n/a
S2	source	n/a	n/a	n/a	n/a	n/a	n/a
S3	source	n/a	n/a	n/a	n/a	n/a	n/a
S4	source	n/a	n/a	n/a	n/a	n/a	n/a
S5	source	n/a	n/a	n/a	n/a	n/a	n/a
S6	source	n/a	n/a	n/a	n/a	n/a	n/a
S7	source	n/a	n/a	n/a	n/a	n/a	n/a
S8	source	n/a	n/a	n/a	n/a	n/a	n/a
S9	source	n/a	n/a	n/a	n/a	n/a	n/a
S10	source	n/a	n/a	n/a	n/a	n/a	n/a
S11	source	n/a	n/a	n/a	n/a	n/a	n/a
S12	source	n/a	n/a	n/a	n/a	n/a	n/a
S13	source	n/a	n/a	n/a	n/a	n/a	n/a
S14	source	n/a	n/a	n/a	n/a	n/a	n/a
S15	source	n/a	n/a	n/a	n/a	n/a	n/a
S16	source	n/a	n/a	n/a	n/a	n/a	n/a
S17	source	n/a	n/a	n/a	n/a	n/a	n/a
S18	source	n/a	n/a	n/a	n/a	n/a	n/a
S19	source	n/a	n/a	n/a	n/a	n/a	n/a
S20	source	n/a	n/a	n/a	n/a	n/a	n/a
S21	source	n/a	n/a	n/a	n/a	n/a	n/a
S22	source	n/a	n/a	n/a	n/a	n/a	n/a
S23	source	n/a	n/a	n/a	n/a	n/a	n/a
S24	source	n/a	n/a	n/a	n/a	n/a	n/a
S25	source	n/a	n/a	n/a	n/a	n/a	n/a
S26	source	n/a	n/a	n/a	n/a	n/a	n/a
S27	source	n/a	n/a	n/a	n/a	n/a	n/a
S28	source	n/a	n/a	n/a	n/a	n/a	n/a
S29	source	n/a	n/a	n/a	n/a	n/a	n/a
S30	source	n/a	n/a	n/a	n/a	n/a	n/a
D1	detector	n/a	n/a	n/a	n/a	n/a	n/a
D2	detector	n/a	n/a	n/a	n/a	n/a	n/a
D3	detector	n/a	n/a	n/a	n/a	n/a	n/a
D4	detector	n/a	n/a	n/a	n/a	n/a	n/a
D5	detector	n/a	n/a	n/a	n/a	n/a	n/a
D6	detector	n/a	n/a	n/a	n/a	n/a	n/a
D7	detector	n/a	n/a	n/a	n/a	n/a	n/a
D8	detector	n/a	n/a	n/a	n/a	n/a	n/a
D9	detector	n/a	n/a	n/a	n/a	n/a	n/a
D10	detector	n/a	n/a	n/a	n/a	n/a	n/a
D11	detector	n/a	n/a	n/a	n/a	n/a	n/a
D12	detector
```
## sample sub-p001/nirs/sub-p001_coordsystem.json
```
{
  "NIRSCoordinateSystem": "Other",
  "NIRSCoordinateUnits": "n/a",
  "NIRSCoordinateSystemDescription": "The source file stores no optode positions; optodes.tsv coordinates are n/a."
}

```
