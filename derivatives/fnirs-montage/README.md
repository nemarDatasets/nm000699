# fNIRS fsaverage coordinate projection

This derivative provides optode and channel positions for the recordings in fsaverage MRI space. Raw files are unchanged.

## Position methodology

The recordings contain a two-dimensional probe layout. The layout was retained at physical scale (1 mm of layout corresponds to 1 mm of scalp arc) and divided into its three connected optode components. Each component was mapped to the fsaverage scalp with an exponential map. The source paper's Figure 10-5 identifies three anchor optodes: D2 at P1, D5 at P2, and S16 at Fpz. These optodes were placed at the corresponding 10-5 positions; the layout +y direction follows the meridian toward the nasion and +x points to the right of +y. The resulting positions were projected onto the fsaverage scalp.

These are heuristic template positions derived from the reported two-dimensional layout, not individual measurements or registrations. The coordinate system is fsaverage MRI surface RAS in millimetres.

## Files

- `montages.tsv`: one row per distinct montage, including the placement method, provenance tier, recording count, and duration.
- `montage_recordings.tsv`: the montage assigned to each recording.
- `montages/<montage_id>_channels.tsv`: channel metadata for each montage.
- `montages/<positions_id>_optodes.tsv`: fsaverage optode positions and nearest standard 10-05 labels.
- `sub-*/.../*_space-fsaverage_optodes.tsv` and `*_space-fsaverage_coordsystem.json`: per-recording fsaverage optode positions and coordinate metadata.

## Summary

- Montages written: 1 (T5 heuristic)
- Recordings: 61
- Recordings without usable positions: 0
- Hours covered: 6.21
