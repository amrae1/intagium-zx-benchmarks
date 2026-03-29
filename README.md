# INTAGIUM-ZX Benchmarks

Public benchmark repository for **INTAGIUM-ZX**, a segmentation-mask storage and random-access engine that showed smaller bundles and faster random reads than PNG on tested raw benchmarks.

This repository is **benchmark-only**.
It does **not** include the private INTAGIUM-ZX engine source code.

## What INTAGIUM-ZX is not

- not a general image codec
- not an annotation platform
- not a segmentation model
- not a universal PNG replacement

## What is public here

- benchmark tables and summaries
- repeated-run benchmark CSV files where available
- methodology and interpretation notes
- dataset and class-schema notes
- CLI usage examples for the private binary workflow
- request-access guidance for private evaluation

## What is not public here

- the C++ engine implementation
- private build scripts
- private release artifacts
- internal optimization code

## Scope

INTAGIUM-ZX is not presented here as a general image codec or a universal PNG replacement.

The benchmarked scope is:

- semantic segmentation masks
- label maps
- trimaps
- single-channel mask-style data
- fixed class schemas at pack time

## Current benchmark summary

| Benchmark | Data type | Classes | Mode | Saving vs PNG | Read speed vs PNG | Status |
|---|---|---:|---|---:|---:|---|
| VOC2012 raw | Raw segmentation masks | 22 | 8-bit | 21.91% | 1.156x +/- 0.020 | Repeated, stable |
| Oxford-IIIT Pet raw trimaps | Raw trimaps | 3 | 2-bit | 32.80% | 1.637x +/- 0.384 | Repeated, noisier |
| CamVid grouped | Grouped real benchmark | 12 approx. | 4-bit | 33.56% | 2.601x | Single-run reference |
| Synthetic structured masks | Synthetic masks | 9 approx. | 4-bit | 44.12% | 2.671x | Exploratory reference |

## Key takeaway

- the strongest current public evidence is the repeated **VOC2012 raw** benchmark
- lower-class masks currently show stronger gains
- higher-class raw masks can still show real gains, but the margins are more moderate
- PNG mask storage remains the primary public baseline in this repository

## Short description

> INTAGIUM-ZX is a segmentation-mask storage and random-access engine that showed smaller bundles and faster random reads than PNG on tested raw benchmarks, with stronger gains on lower-class masks and more moderate but stable gains on higher-class raw masks.

## Reproducibility note

Repeated-run CSV files are included for:

- VOC2012 raw
- Oxford-IIIT Pet raw trimaps

See:

- [`data/voc2012_raw_repeated_runs.csv`](./data/voc2012_raw_repeated_runs.csv)
- [`data/oxford_pet_raw_repeated_runs.csv`](./data/oxford_pet_raw_repeated_runs.csv)
- [`docs/methodology.md`](./docs/methodology.md)

## Public/private split

- public GitHub repo: benchmark results, notes, and evaluation-request entry point
- private distribution: INTAGIUM-ZX binary, evaluation package, or private Docker image

See [`BINARY_ACCESS.md`](./BINARY_ACCESS.md).

## Contact / access

If you want to evaluate INTAGIUM-ZX on your own segmentation-mask or label-map data, use the contact details below to request private evaluation access.

- company: **INTAGIUM**
- product: **INTAGIUM-ZX**
- evaluation request: `amrae1@hotmail.com`
- website: `https://www.intagium.com`
- contact page: `https://www.intagium.com/contact`
