VERDICT: PASS

# QA review: osf_n7zyx (osf:n7zyx), converter 4efc8a880f, Homer .nirs -> SNIRF path, no config

## Summary
`Data/fNIRS Data.zip` holds 61 Homer .nirs files at the zip root, one per child. All are from the same visit
(token `42S2` in every file name). There are 61 distinct participant codes, so 61 subjects = census 61 is right.

I re-read all 61 sources independently. Data, time and the full (onset, trial_type) event lists (1080 events,
CondNames blockStart_48mn_bv/ct/ex) match the output exactly. File stems carry recording dates and times. They were
fully replaced by p### labels, and no date reaches the tree.

No P0/P1. The follow-ups are about labels: the subject code, the task, and the visit not being stated.

## Findings

### P2-1 Plain participant codes were replaced by p###, which breaks the link to the release's per-child tables
- Evidence:
  - The stems look like `Ox<NNN>_42S2_<date> <time> <weekday> <date>`. The converter took the whole stem as the
    subject code (`auto:folder`; there are no folders, so the stem is used) and pseudonymised it to p001..p061
    because of the dates.
  - The code before the first `_` is a plain lab code (letters + digits). It matches `SAFE_LABEL` (`convert.py:45`).
  - The release keys its per-child tables by participant number: `Data/ECITT Longitudinal Data (10m, 16m, 42m).xlsx`
    column `P`, and `Data/ECITT Blocked (Session 2) - Valid Data (N=100).xlsx` column `Participant`. With p### these
    links are lost.
- Fix (config): `subject_regex` `^(Ox\d+)_` (inner path, zip root), giving sub-Ox170 etc. This was tested on all 61
  names: 61 distinct codes. It keeps dates out (the labeler checks the label only) and the gate token list still
  covers the date strings.

### P2-2 Task label `unknown` although the release names the task
- The release names the task ECITT (Early Childhood Inhibitory Touchscreen Task). It appears in the protocol document
  name, the stimulus folder `ECITT Stimuli/` and the behavioural tables. The stim names are blockStart_48mn_bv/ct/ex.
  The paper title says "Inhibitory control".
- Fix: config `task: "ecitt"`.

### P2-3 The visit/age of the recordings is not stated; the title suggests longitudinal fNIRS
- The title is "Inhibitory Control Development from Infancy to Early Childhood: A Longitudinal fNIRS Study". Every
  .nirs stem has `42S2`, which by the column naming of the release tables (`10S2_`, `16S2_`, `42S2_`) is the 42-month
  visit, session 2. The stim names say `48mn`.
- The 10- and 16-month fNIRS sessions are not in this release.
- The README quotes the paper ("100 children contributed fNIRS data"), and the release has 61 files. Without a
  statement, a user may expect three time points.
- Fix: `participants_note`: "All 61 recordings are from the 42-month visit, session 2 (file token 42S2; the release
  tables use the same prefix); fNIRS from the 10- and 16-month visits is not part of this release." Optionally
  `session_regex` `_(42S2)_` -> ses-42S2.

### P3-1 README says there is no per-subject table; the release has behavioural tables and a channel-region table
- `dataset_text.py` default: "The release has no per-subject demographic table". There are indeed no age/sex
  columns. But there are per-child ECITT scores (see P2-1) and `ChannelLabels.xlsx` (channel -> region at 3.5 years,
  10 months and 16 months).
- Fix: one sentence in `participants_note` naming these files (not copied).

### P3-2 2-D layout: the source unit `mm` is not carried to coordsystem (converter-wide)
- SD.SpatialUnit = `mm`, and SrcPos z = 0. coordsystem.json says "no unit is given". Calling it a layout, not
  anatomical, is correct. Same converter-wide point as in other Homer 2-D datasets.

## Checks performed
- Packet and gate (validator 0 errors, round trip 61/61, events 1080/1080, privacy 0 with 16 tokens).
- Census row, file inventory and zip listing.
- Independent re-read of all 61 .nirs files (scipy) against the SNIRF/TSV via subject_map:
  - dataTimeSeries and time are bitwise equal.
  - The sorted (onset - t0, CondName) list equals the events.tsv rows for every file.
  - `aux` (8 columns) is all zeros in every file.
- One file inspected in detail: Lambda 780/850, MeasList 92 rows, d values positive in raw-intensity range
  (dataType 1 correct). No procResult in that file; the README reader note says procResult is not converted where
  present.
- Privacy:
  - metaDataTags: SubjectID = p###, MeasurementDate/Time `unknown`. The stim names hold no identifiers.
  - Searched sidecars, TSVs and README for the date/month/code patterns from the stems: the only match is the README
    citation "Fiske et al., 2022".
  - forbidden_tokens has 16 word tokens. MAT header timestamps are not copied.
- Gate ability: round trip and events compare the reader with its own output. The independent scipy check above
  closes that gap.

## Not covered
- MNE load check (coordinator). Paper full text not read (the meaning of bv/ct/ex blocks, why 61 vs 100 children).
- Behavioural xlsx contents beyond headers and id formats (not needed for the fNIRS conversion).
