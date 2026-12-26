# Neural correlates of conflict between gestures and words: A domain-specific role for a temporal-parietal complex

This derivative BIDS-NIRS dataset holds relative haemoglobin concentration changes (HbO and HbR) from 31 healthy participants who performed a Gesture and a Color Stroop-type task. It was converted to SNIRF from the text exports of a public release. The text exports contain processed haemoglobin values. The SNIRF files contain no light intensity measurements.

## Source

- Dataset: J. Dr. Noah (2017). Neural correlates of conflict between gestures and words: A domain-specific role for a temporal-parietal complex. DANS Data Station Social Sciences and Humanities, version 2.1.
- URL: https://doi.org/10.17026/dans-x75-ksb6
- DOI: 10.17026/dans-x75-ksb6
- Licence stated by the source record: CC0-1.0. This copy is distributed under the same licence (see LICENSE).
- Paper: Noah JA, Dravida S, Zhang X, Yahil S, Hirsch J (2017). Neural correlates of conflict between gestures and words: A domain-specific role for a temporal-parietal complex. PLOS ONE. https://doi.org/10.1371/journal.pone.0173525

## Contents

- 31 participants, 62 recordings (one per task and participant), 6.41 h in total.
- Tasks: `task-Gesture` is the gesture task and `task-Color` is the colour-word task of the paper; the labels are the folder names of the release.
- Device: Shimadzu LABNIRS, 30 sources, 29 detectors, 98 source-detector pairs.
- Each recording has 196 channels (98 HbO and 98 HbR) sampled at 10.7527 Hz.

## File organization

```
dataset_description.json, participants.tsv, participants.json, README.md, CHANGES, LICENSE
sub-<label>/nirs/sub-<label>_task-<Color|Gesture>_nirs.snirf     recording
sub-<label>/nirs/sub-<label>_task-<Color|Gesture>_nirs.json      acquisition metadata
sub-<label>/nirs/sub-<label>_task-<Color|Gesture>_channels.tsv   channel table
sub-<label>/nirs/sub-<label>_optodes.tsv, _coordsystem.json      optode list, no coordinates
derivatives/neuralreport/                                        automated quality report
code/                                                            conversion and checking scripts and reports
```

Subject labels run from sub-p001 to sub-p031.

## Tasks

In the gesture task, participants watched videos of an actor making an affirmative or negative gesture while a voice said "yes" or "no", and pressed a key to indicate the meaning of the gesture. In the colour task, they pressed a key to indicate whether the colour of a word was red or green. Both tasks were answered with the right hand (paper, Materials and methods).

## Participants

The paper reports 31 participants in the analysis and two additional exclusions. The 62 exports give 31 recordings per task. They lack a common participant identifier, so the converter paired Color and Gesture recordings by acquisition day and proximity of start times. The two starts in each inferred pair were 7–30 minutes apart. The sequential labels describe those pairs. The pairing is an inference from timing and cannot independently establish identity. The participant table contains only participant_id.

## Scope of the conversion

All 62 text exports in DANS 2.1 contributed HbO and HbR time series. The source also lists 62 native OMM files, 62 protocol CSVs, 12 IMG/HDR pairs, four MAT files and one ZIP archive. None of those additional files are included here.

An earlier revision contained 60 OMM files whose names combined source codes with acquisition dates and times. Those files and all 12 previously unscreened IMG/HDR pairs were removed from the release tree. The 62 converted SNIRF recordings remain available here. The original files remain at DANS.

## Processing and conversion

- By the authors: "Raw optical density variations were translated into changes in relative chromophore concentrations using a modified Beer-Lambert equation" (paper). The release does not state whether other steps described in the paper were applied to the exported values.
- In this conversion: the values were written to SNIRF 1.1 without filtering, resampling, cropping or rescaling, and every output file was compared with its source export (all equal). Total haemoglobin (HbT) was left out because it equals HbO + HbR.
- Sampling rate: the paper states 27 ms per sample (about 37 Hz), while the released exports are sampled at 10.7527 Hz. The released values were kept.
- Unit: the release does not state the haemoglobin unit. channels.tsv gives mM.cm, the unit in the manufacturer's documentation for this family of systems (Shimadzu brochure C297-E089C). The unit check in code/qc/ flags this value as unconfirmed, so treat amplitudes with care.

## Events

DANS describes a trigger column. The conversion review reports zeros and a start flag in the inspected Mark columns, and zero events in the protocol files. The conversion recovered no trial onsets from the 62 recordings. There are no events.tsv files. Figure 1 of the paper describes the task design.

## Optode positions

The text exports supply no optode positions. The DANS description mentions coordinate files, but this conversion used only the text exports. Coordinates are n/a in optodes.tsv and NaN in the SNIRF files. Source-detector pairs are those listed in the export headers.

## Privacy

The SNIRF MeasurementDate and MeasurementTime fields contain `unknown`. The time axis measures seconds from recording start.

## Ethics

The paper states: "Participants provided written informed consent in accordance with guidelines approved by the Yale University Human Investigation Committee (HIC #1501015178), which specifically approved this study." (https://doi.org/10.1371/journal.pone.0173525).

## Citation

Please cite the source dataset and the paper listed under Source.
