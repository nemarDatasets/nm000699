[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000699-blue)](https://doi.org/10.82901/nemar.nm000699)

# Inhibitory Control Development from Infancy to Early Childhood: A Longitudinal fNIRS Study


[![Paper DOI](https://img.shields.io/badge/Paper%20DOI-10.1016%2Fj.dcn.2025.101557-blue)](https://doi.org/10.1016/j.dcn.2025.101557)

Public fNIRS data release converted to BIDS-NIRS (BIDS 1.10, SNIRF). Please cite the original release.

## Original description (repository metadata, shortened)

Using functional near-infrared spectroscopy (fNIRS), our previous work has identified the functional neural correlates of response inhibition in a sample of 10-month-old infants (Fiske et al., 2022). We are in the process of reporting the results of our second study that used fNIRS to identify the neural correlates of response inhibition in early childhood.

## Source

- Repository: osf (osf:n7zyx)
- URL: https://osf.io/n7zyx
- Creators (repository metadata): Abigail Fiske; Alicia Mortimer; Liam H Collins-Jones; Carina de Klerk; Sylvia Ulieta Gattas; Henrik Dvergsdal; Gaia Scerif; Karla Holmboe
- Publication year: 2023
- Licence stated by the source: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/legalcode)
- Associated paper: doi:10.1016/j.dcn.2025.101557 (Inhibitory control development from infancy to early childhood: A longitudinal fNIRS study)

## Contents of this copy

- Recordings converted: 61 of 61 selected (nirs files in the release); subjects: 61; total duration: 6.212 h.
- Sessions: none (no BIDS session directories; one recording per subject); recordings: 61 SNIRF files; each recording has 92 channels and a 10 Hz sampling rate (5,612 channel rows total).
- fNIRS recording files found by the census, by format: {'nirs': 61}. Only the nirs files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'png': 152, 'mp3': 27, 'mp4': 8, 'm': 6, 'xlsx': 3, 'docx': 2, 'sps': 2, 'pdf': 1, 'jpg': 1, 'fig': 1}. They stay available from the source repository.
- Tasks: blocked Early Childhood Inhibitory Touchscreen Task (ECITT; BIDS label `task-unknown` retained for filename compatibility).
- Wavelengths (census, nm): 780; 850.
- Signal type (census): Hb concentration (Homer procResult/dc); raw CW intensity (Homer .nirs d).
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWAMPLITUDE': 5612}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 61 converted subjects. The release has no per-subject demographic table, so only participant_id is given.
- Paper text on participants (scope as stated in the paper, which may cover a subgroup or a larger sample than this release): "Following this, 121 children contributed blocked ECITT data, and 100 children contributed fNIRS data to this study."

## Conversion

- Homer .nirs files (MATLAB) were written to SNIRF 1.1: raw intensity `d` -> dataTimeSeries (dataType 1), `t` -> time, SD.MeasList -> measurementList, SD.Lambda -> wavelengths, SD.SrcPos/DetPos -> probe positions when non-zero, `s` onsets -> stim groups (CondNames when present). Durations are not stored in Homer `s`, so events.tsv duration is n/a.
- Subject labels are neutral codes.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 61 of 61 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Notes from the readers: Homer .nirs MATLAB v5; aux channels in the source (.nirs aux) are not converted; procResult (processed output) in the source is not converted.

## Optode positions

- The source files store a flat 2-D probe layout (z = 0 or 2-D arrays only). optodes.tsv gives x, y of that layout with z n/a; these are layout coordinates, not anatomical positions.
- Census position class: (c) 2D layout only.

## Events

- 1080 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- Condition labels found by the census: blockStart_48mn_bv; blockStart_48mn_ct; blockStart_48mn_ex.

## Directory layout

- `sub-*/nirs/`: 61 converted SNIRF recordings with one channels, events, optodes, coordinates, and NIRS sidecar set per subject.
- `dataset_description.json`: dataset name, BIDS version, license, authors, sources, and conversion metadata.
- `participants.tsv` and `participants.json`: one row with a neutral label for each of the 61 participants.
- `CHANGES`: version history for this dataset.
- `LICENSE`: the dataset license.
- `README`: this dataset overview and conversion summary.
- `derivatives/fnirs-montage/`: the checked fNIRS montage derivative.
- `derivatives/neuralreport/`: the neural report derivative.
- `code/`: conversion, processing, quality-control, review, and provenance text files.


## Source data, code and quality checks (version 1.0.18)

- code/processing/: one-command fNIRS processing (`python code/processing/fnirs_pipeline.py --config code/processing/config.py`), see code/processing/README.
- code/qc/: unit check OK; channel layout CONSISTENT, 2 outlier recordings.

## Paper and verification

- Paper: Abigail Fiske (first author) (2025). Inhibitory control development from infancy to early childhood: A longitudinal fNIRS study. Developmental Cognitive Neuroscience. https://doi.org/10.1016/j.dcn.2025.101557
- Data statement: OSF n7zyx project of the OEEF response-inhibition studies, holding the supplementary materials of this paper / deposit ReferencesAndLinks https://osf.io/n7zyx; N: 127 3½-year-olds recruited, 100 contributed fNIRS data, 61 valid fNIRS datasets at 3½ years / deposit 61 sub-* folders, 61 SNIRF files; task: Early Childhood Inhibitory Touchscreen Task (ECITT), blocked control/experimental / deposit TaskName unknown; device: Gowerlabs NTS, 780/850 nm, 32 optodes forming 46 channels over PFC and intraparietal sulcus / deposit atlas Gowerlabs NTS; 10 Hz; 16 sources, 16 detectors; authors: Abigail Fiske (first author), Holmboe lab, Oxford / deposit Authors: Fiske, Mortimer, Collins-Jones, de Klerk, Gattas, Dvergsdal, Scerif, Holmboe).
- Agrees (3): device.wavelengths_nm (780, 850); placement.n_channels (46); participants.n (61).
- Filled in from the paper (3): Manufacturer = Gowerlabs in *_nirs.json (61 files) (doi:10.1016/j.dcn.2025.101557, page 3, paragraph 14); ManufacturersModelName = NTS in *_nirs.json (61 files) (doi:10.1016/j.dcn.2025.101557, page 3, paragraph 14); EthicsApprovals = (University of Oxford Central University Research Ethics Committee: R57972/RE010) in dataset_description.json (doi:10.1016/j.dcn.2025.101557, page 3, paragraph 13).
- Stated by the paper, not in the BIDS metadata of this deposit (not written into data or participant files) (9): placement.sd_distance_mm (25); placement.regions (bilateral prefrontal cortex, bilateral intraparietal sulcus region (parietal cortex)); placement.holder (fNIRS cap); placement.anchors_10_20 (Fpz); placement.digitized (no); placement.digitizer (virtual registration (HomER2 spring relaxation, 12-month head model)); device.short_separation (yes); device.n_short (2); participants.population (children).
- Disagrees (0): nothing.
- Ethics (paper): "(University of Oxford Central University Research Ethics Committee: R57972/RE010)" (doi:10.1016/j.dcn.2025.101557, page 3, paragraph 13); consent: "Written informed consent was obtained from the caregivers of all participants before starting the study.".
