# T16 Audio Assets

This directory contains the T16 listening assets.

- `Sample_01.mp3` — anonymized chorus listening sample
- `Sample_02.mp3` — anonymized chorus listening sample
- `Sample_03.mp3` — anonymized chorus listening sample
- `T16_C_full_preview.mp3` — full C-version guide preview (assembled automatically from lossless binary chunks)

The anonymous sample filenames intentionally do not disclose the A/B/C creation-path mapping. Keep that mapping outside the blind-listening package until evaluation is complete.

These are GM SoundFont guide renders, not human vocals, final arrangement, or commercial masters.

## Reconstructing the full C preview

The original full preview is stored losslessly as ordered binary chunks under `chunks/` because the repository upload bridge has a per-blob request-size limit. GitHub Actions concatenates the chunks into `T16_C_full_preview.mp3` and verifies it against `SHA256SUMS.txt`.

To reconstruct locally:

```bash
cat assets/t16/audio/chunks/T16_C_full_preview.mp3.part-* > assets/t16/audio/T16_C_full_preview.mp3
sha256sum --check assets/t16/audio/SHA256SUMS.txt
```
