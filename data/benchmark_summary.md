# Benchmark Summary

This page is the quick public summary of the benchmark set currently documented in this repository.

## Primary raw benchmarks

| Dataset | Classes | Mode | Saving vs PNG | Read speedup vs PNG | Notes |
|---|---:|---|---:|---:|---|
| VOC2012 raw | 22 | 8-bit | 21.91% | 1.156x +/- 0.020 | Repeated raw benchmark; strongest current public evidence |
| Oxford-IIIT Pet raw trimaps | 3 | 2-bit | 32.80% | 1.637x +/- 0.384 | Repeated raw benchmark; stronger gains but noisier than VOC |

## Secondary reference benchmarks

| Dataset | Classes | Mode | Saving vs PNG | Read speedup vs PNG | Notes |
|---|---:|---|---:|---:|---|
| CamVid grouped | 12 approx. | 4-bit | 33.56% | 2.601x | Single-run grouped benchmark; useful reference, not fully raw |
| Synthetic structured masks | 9 approx. | 4-bit | 44.12% | 2.671x | Exploratory best-case style reference |

## Notes

- Full class-schema details are listed in [`../docs/dataset_notes.md`](../docs/dataset_notes.md).
- Repeated-run CSV files are included for VOC2012 raw and Oxford-IIIT Pet raw trimaps.
- PNG mask storage is the primary public baseline in this repository.
