# Review packet: osf_n7zyx

- cid: osf:n7zyx | family: homer_nirs | census format: nirs | device: unknown | licence: CC-BY-4.0 | census hours 6.21 | census participants 61
- BIDS tree: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/work/osf_n7zyx/bids
- converter snapshot: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/4efc8a880f/scripts/fnirs_bids (commit 4efc8a880f)
- dataset config: none (template defaults)

## Gate report
```json
{
 "id": "osf_n7zyx",
 "validator": {
  "rc": 0,
  "errors": 0,
  "warnings": 1831,
  "codes": {
   "warning:SIDECAR_KEY_RECOMMENDED": 1281,
   "warning:JSON_KEY_RECOMMENDED": 550
  },
  "schema": "1.2.7",
  "validator": null
 },
 "roundtrip": {
  "n": 61,
  "ok": 61,
  "data_exact": 61,
  "n_times_ok": 61,
  "time_equal": 61,
  "mne_ok": 61
 },
 "events": {
  "expected": 1080,
  "tsv": 1080,
  "src_stim_rows": 1080,
  "duplicate_rows": 0,
  "placeholder_rows": 0,
  "from_source_events_tsv": 0
 },
 "warnings": [
  "task label unknown"
 ],
 "privacy": {
  "n_files": 372,
  "findings": 0,
  "kinds": {},
  "tokens_checked": 16
 },
 "files": 372,
 "bytes": 182132689,
 "subjects": 61,
 "hours": 6.212,
 "verdict": "GATE_OK",
 "reasons": []
}
```
## Conversion report summary
- selected format nirs; formats seen {'nirs': 61, 'duplicates_by_fingerprint': 0}; selected 61; ok 61; fail 0; subjects 61 (census measured 61); hours 6.212; subject rules {'auto:folder': 61}
- errors: 0
- first and last recordings (of 61):
  - {"bids": "sub-p001/nirs/sub-p001_task-unknown_nirs.snirf", "n_times_src": 3078, "n_times_out": 3078, "n_ch_src": 92, "data_exact": true, "time_equal": true, "events_src": 17, "events_tsv": 17, "events_from": "reader_stim", "fs": 10.0, "duration_s": 307.8, "pos_dim": 2, "mne_ok": true, "notes": ["Homer .nirs MATLAB v5", "aux channels in the source (.nirs aux) are not converted"], "types": {"NIRSCWAMPLITUDE": 92}}
  - {"bids": "sub-p002/nirs/sub-p002_task-unknown_nirs.snirf", "n_times_src": 4127, "n_times_out": 4127, "n_ch_src": 92, "data_exact": true, "time_equal": true, "events_src": 21, "events_tsv": 21, "events_from": "reader_stim", "fs": 10.0, "duration_s": 412.7, "pos_dim": 2, "mne_ok": true, "notes": ["Homer .nirs MATLAB v5", "aux channels in the source (.nirs aux) are not converted"], "types": {"NIRSCWAMPLITUDE": 92}}
  - {"bids": "sub-p003/nirs/sub-p003_task-unknown_nirs.snirf", "n_times_src": 2490, "n_times_out": 2490, "n_ch_src": 92, "data_exact": true, "time_equal": true, "events_src": 13, "events_tsv": 13, "events_from": "reader_stim", "fs": 10.0, "duration_s": 249.0, "pos_dim": 2, "mne_ok": true, "notes": ["Homer .nirs MATLAB v5", "aux channels in the source (.nirs aux) are not converted"], "types": {"NIRSCWAMPLITUDE": 92}}
  - {"bids": "sub-p060/nirs/sub-p060_task-unknown_nirs.snirf", "n_times_src": 5144, "n_times_out": 5144, "n_ch_src": 92, "data_exact": true, "time_equal": true, "events_src": 25, "events_tsv": 25, "events_from": "reader_stim", "fs": 10.0, "duration_s": 514.4, "pos_dim": 2, "mne_ok": true, "notes": ["Homer .nirs MATLAB v5", "aux channels in the source (.nirs aux) are not converted"], "types": {"NIRSCWAMPLITUDE": 92}}
  - {"bids": "sub-p061/nirs/sub-p061_task-unknown_nirs.snirf", "n_times_src": 4746, "n_times_out": 4746, "n_ch_src": 92, "data_exact": true, "time_equal": true, "events_src": 23, "events_tsv": 23, "events_from": "reader_stim", "fs": 10.0, "duration_s": 474.6, "pos_dim": 2, "mne_ok": true, "notes": ["Homer .nirs MATLAB v5", "aux channels in the source (.nirs aux) are not converted"], "types": {"NIRSCWAMPLITUDE": 92}}
- aggregates over recordings: {'data_exact': 61, 'time_equal': 61, 'mne_ok': 61, 'optodes_differ_from_first_run': 0, 'pos_dim_2': 61, 'events_from_reader_stim': 61}

## Tree (top level + first subject; tree total 372 files)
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
  "Name": "Inhibitory Control Development from Infancy to Early Childhood: A Longitudinal fNIRS Study",
  "BIDSVersion": "1.10.0",
  "DatasetType": "raw",
  "License": "CC-BY-4.0",
  "Authors": [
    "Abigail Fiske",
    "Alicia Mortimer",
    "Liam H Collins-Jones",
    "Carina de Klerk",
    "Sylvia Ulieta Gattas",
    "Henrik Dvergsdal",
    "Gaia Scerif",
    "Karla Holmboe"
  ],
  "ReferencesAndLinks": [
    "https://osf.io/n7zyx",
    "https://doi.org/10.1016/j.dcn.2025.101557"
  ],
  "GeneratedBy": [
    {
      "Name": "fnirs_bids converter (ieeg-discovery-agent, scripts/fnirs_bids)",
      "Version": "4efc8a880f",
      "CodeURL": "https://github.com/bruAristimunha/ieeg-discovery-agent/tree/fnirs-bids/scripts/fnirs_bids",
      "Description": "Conversion of the public release to BIDS-NIRS for a private NEMAR copy"
    }
  ],
  "SourceDatasets": [
    {
      "URL": "https://osf.io/n7zyx"
    }
  ],
  "HowToAcknowledge": "Please cite the original data release and the associated paper (doi:10.1016/j.dcn.2025.101557)."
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
sub-p032
sub-p033
sub-p034
sub-p035
sub-p036
sub-p037
sub-p038
sub-p039
sub-p040
sub-p041
sub-p042
sub-p043
sub-p044
sub-p045
sub-p046
sub-p047
sub-p048
sub-p049
sub-p050
sub-p051
sub-p052
sub-p053
sub-p054
sub-p055
sub-p056
sub-p057
sub-p058
sub-p059
sub-p060
sub-p061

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
# Inhibitory Control Development from Infancy to Early Childhood: A Longitudinal fNIRS Study

Private NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). It is not for publication by this deposit; please obtain and cite the original release.

## Original description (repository metadata, shortened)

Using functional near-infrared spectroscopy (fNIRS), our previous work has identified the functional neural correlates of response inhibition in a sample of 10-month-old infants (Fiske et al., 2022). We are in the process of reporting the results of our second study that used fNIRS to identify the [...]

## Source

- Repository: osf (osf:n7zyx)
- URL: https://osf.io/n7zyx
- Creators (repository metadata): Abigail Fiske; Alicia Mortimer; Liam H Collins-Jones; Carina de Klerk; Sylvia Ulieta Gattas; Henrik Dvergsdal; Gaia Scerif; Karla Holmboe
- Publication year: 2023
- Licence stated by the source: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/legalcode)
- Associated paper: doi:10.1016/j.dcn.2025.101557 (Inhibitory control development from infancy to early childhood: A longitudinal fNIRS study) [paper link (confirmed, reverse;title)]

## Contents of this copy

- Recordings converted: 61 of 61 selected (nirs files in the release); subjects: 61; total duration: 6.212 h.
- fNIRS recording files found by the census, by format: {'nirs': 61}. Only the nirs files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'png': 152, 'mp3': 27, 'mp4': 8, 'm': 6, 'xlsx': 3, 'docx': 2, 'sps': 2, 'pdf': 1, 'jpg': 1, 'fig': 1}. They stay available from the source repository.
- Tasks (BIDS task labels): unknown.
- Wavelengths (census, nm): 780; 850.
- Signal type (census): Hb concentration (Homer procResult/dc); raw CW intensity (Homer .nirs d).
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWAMPLITUDE': 5612}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 61 converted subjects. The release has no per-subject demographic table, so only participant_id is given.
- Paper text on participants (scope as stated in the paper, which may cover a subgroup or a larger sample than this release): "Following this, 121 children contributed blocked ECITT data, and 100 children contributed fNIRS data to this study."

## Conversion

- Homer .nirs files (MATLAB) were written to SNIRF 1.1: raw intensity `d` -> dataTimeSeries (dataType 1), `t` -> time, SD.MeasList -> measurementList, SD.Lambda -> wavelengths, SD.SrcPos/DetPos -> probe positions when non-zero, `s` onsets -> stim groups (CondNames when present). Durations are not stored in Homer `s`, so events.tsv duration is n/a.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 61 of 61 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.
- Notes from the readers: Homer .nirs MATLAB v5; aux channels in the source (.nirs aux) are not converted; procResult (processed output) in the source is not converted.

## Optode positions

- The source files store a flat 2-D probe layout (z = 0 or 2-D arrays only). optodes.tsv gives x, y of that layout with z n/a; these are layout coordinates, not anatomical positions.
- Census position class: (c) 2D layout only.

## Events

- 1080 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- Condition labels found by the census: blockStart_48mn_bv; blockStart_48mn_ct; blockStart_48mn_ex.


```
## sample sub-p001/nirs/sub-p001_task-unknown_nirs.json
```
{
  "TaskName": "unknown",
  "SamplingFrequency": 10.0,
  "NIRSChannelCount": 92,
  "NIRSSourceOptodeCount": 16,
  "NIRSDetectorOptodeCount": 16,
  "RecordingDuration": 307.8,
  "RecordingType": "continuous"
}

```
## sample sub-p001/nirs/sub-p001_task-unknown_channels.tsv
```
name	type	source	detector	wavelength_nominal	units	status
S1_D1 780	NIRSCWAMPLITUDE	S1	D1	780.0	n/a	good
S1_D2 780	NIRSCWAMPLITUDE	S1	D2	780.0	n/a	good
S1_D3 780	NIRSCWAMPLITUDE	S1	D3	780.0	n/a	good
S2_D1 780	NIRSCWAMPLITUDE	S2	D1	780.0	n/a	good
S2_D2 780	NIRSCWAMPLITUDE	S2	D2	780.0	n/a	good
S2_D3 780	NIRSCWAMPLITUDE	S2	D3	780.0	n/a	good
S3_D4 780	NIRSCWAMPLITUDE	S3	D4	780.0	n/a	good
S3_D5 780	NIRSCWAMPLITUDE	S3	D5	780.0	n/a	good
S3_D6 780	NIRSCWAMPLITUDE	S3	D6	780.0	n/a	good
S4_D4 780	NIRSCWAMPLITUDE	S4	D4	780.0	n/a	good
S4_D5 780	NIRSCWAMPLITUDE	S4	D5	780.0	n/a	good
S4_D6 780	NIRSCWAMPLITUDE	S4	D6	780.0	n/a	good
S5_D7 780	NIRSCWAMPLITUDE	S5	D7	780.0	n/a	good
S5_D8 780	NIRSCWAMPLITUDE	S5	D8	780.0	n/a	good
S5_D9 780	NIRSCWAMPLITUDE	S5	D9	780.0	n/a	good
S6_D7 780	NIRSCWAMPLITUDE	S6	D7	780.0	n/a	good
S6_D8 780	NIRSCWAMPLITUDE	S6	D8	780.0	n/a	good
S6_D9 780	NIRSCWAMPLITUDE	S6	D9	780.0	n/a	good
S6_D10 780	NIRSCWAMPLITUDE	S6	D10	780.0	n/a	good
S7_D12 780	NIRSCWAMPLITUDE	S7	D12	780.0	n/a	good
S7_D13 780	NIRSCWAMPLITUDE	S7	D13	780.0	n/a	good
S7_D14 780	NIRSCWAMPLITUDE	S7	D14	780.0	n/a	good
S8_D12 780	NIRSCWAMPLITUDE	S8	D12	780.0	n/a	good
S8_D13 780	NIRSCWAMPLITUDE	S8	D13	780.0	n/a	good
S8_D14 780	NIRSCWAMPLITUDE	S8	D14	780.0	n/a	good
S8_D15 780	NIRSCWAMPLITUDE	S8	D15	780.0	n/a	good
S9_D7 780	NIRSCWAMPLITUDE	S9	D7	780.0	n/a	good
S9_D10 780	NIRSCWAMPLITUDE	S9	D10	780.0	n/a	good
S9_D11 780	NIRSCWAMPLITUDE	S9	D11	780.0	n/a	good
S10_D9 780	NIRSCWAMPLITUDE	S10	D9	780.0	n/a	good
S11_D12 78
```
## sample sub-p001/nirs/sub-p001_task-unknown_events.tsv
```
onset	duration	trial_type	value
6.7	n/a	blockStart_48mn_bv	1.0
22.5	n/a	blockStart_48mn_ct	1.0
39.6	n/a	blockStart_48mn_bv	1.0
54.5	n/a	blockStart_48mn_ex	1.0
73.3	n/a	blockStart_48mn_bv	1.0
90.1	n/a	blockStart_48mn_ct	1.0
107.0	n/a	blockStart_48mn_bv	1.0
123.1	n/a	blockStart_48mn_ex	1.0
141.3	n/a	blockStart_48mn_bv	1.0
158.7	n/a	blockStart_48mn_ct	1.0
174.7	n/a	blockStart_48mn_bv	1.0
189.6	n/a	blockStart_48mn_ex	1.0
208.5	n/a	blockStart_48mn_bv	1.0
222.5	n/a	blockStart_48mn_ct	1.0
239.4	n/a	blockStart_48mn_bv	1.0
254.9	n/a	blockStart_48mn_ex	1.0
275.5	n/a	blockStart_48mn_bv	1.0

```
## sample sub-p001/nirs/sub-p001_optodes.tsv
```
name	type	x	y	z	template_x	template_y	template_z
S1	source	-50.0	0.0	n/a	n/a	n/a	n/a
S2	source	-42.7	17.7	n/a	n/a	n/a	n/a
S3	source	50.0	0.0	n/a	n/a	n/a	n/a
S4	source	42.7	17.7	n/a	n/a	n/a	n/a
S5	source	-58.7	77.9	n/a	n/a	n/a	n/a
S6	source	-46.1	92.4	n/a	n/a	n/a	n/a
S7	source	58.7	77.9	n/a	n/a	n/a	n/a
S8	source	46.1	92.4	n/a	n/a	n/a	n/a
S9	source	-47.3	111.5	n/a	n/a	n/a	n/a
S10	source	-27.7	87.5	n/a	n/a	n/a	n/a
S11	source	47.3	111.5	n/a	n/a	n/a	n/a
S12	source	27.7	87.5	n/a	n/a	n/a	n/a
S13	source	-4.0	75.5	n/a	n/a	n/a	n/a
S14	source	4.0	75.5	n/a	n/a	n/a	n/a
S15	source	0.0	95.4	n/a	n/a	n/a	n/a
S16	source	0.0	124.7	n/a	n/a	n/a	n/a
D1	detector	-67.7	17.7	n/a	n/a	n/a	n/a
D2	detector	-25.0	0.0	n/a	n/a	n/a	n/a
D3	detector	-17.7	17.7	n/a	n/a	n/a	n/a
D4	detector	67.7	17.7	n/a	n/a	n/a	n/a
D5	detector	25.0	0.0	n/a	n/a	n/a	n/a
D6	detector	17.7	17.7	n/a	n/a	n/a	n/a
D7	detector	-69.8	100.4	n/a	n/a	n/a	n/a
D8	detector	-40.3	61.1	n/a	n/a	n/a	n/a
D9	detector	-27.7	75.5	n/a	n/a	n/a	n/a
D10	detector	-23.7	103.4	n/a	n/a	n/a	n/a
D11	detector	-24.9	122.5	n/a	n/a	n/a	n/a
D12	detector	69.8	100.4	n/a	n/a	n/a	n/a
D13	detector	40.3	61.1	n/a	n/a	n/a	n/a
D14	detector	27.7	75.5	n/a	n/a	n/a	n/a
D15	detector	23.7	103.4	n/a	n/a	n/a	n/a
D16	detector	24.9	122.5	n/a	n/a	n/a	n/a

```
## sample sub-p001/nirs/sub-p001_coordsystem.json
```
{
  "NIRSCoordinateSystem": "Other",
  "NIRSCoordinateUnits": "n/a",
  "NIRSCoordinateSystemDescription": "Only a flat 2-D probe layout (x, y; z absent or 0) is stored in the source file; z is n/a. These are layout coordinates, not anatomical positions, so no unit is given."
}

```
