# Repository Scope

This repository exists to publish **benchmark evidence** for INTAGIUM-ZX.

It is intentionally limited.

## Included

- benchmark summaries
- repeated-run results
- methodology notes
- interpretation notes
- scope and positioning notes for the benchmarked workloads

## Excluded

- proprietary engine code
- full benchmark automation scripts from the private repo
- binary release files
- internal performance profiling code

## Positioning in this repository

This repository presents INTAGIUM-ZX as:

- a segmentation-mask and label-map storage engine
- benchmarked against PNG on the tested raw datasets documented here
- stronger on lower-class masks, with more moderate but still real gains on higher-class raw masks

This repository does not present INTAGIUM-ZX as:

- a universal image compression format
- a replacement for PNG in all workloads
- a proven win on all datasets
