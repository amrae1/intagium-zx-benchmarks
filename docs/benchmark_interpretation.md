# Benchmark Interpretation

## Why results vary by dataset

The main driver is class count and mask structure.

### Lower class counts

INTAGIUM-ZX tends to benefit more when masks use fewer distinct class IDs.

Examples:
- trimaps
- low-class semantic masks

### Higher class counts

Benefits can remain real, but they are often more moderate.

Examples:
- raw semantic segmentation masks with many classes

## What this means in practice

- 2-bit mode tends to show stronger gains
- 4-bit mode can still show strong gains
- 8-bit mode can still win, but usually with more moderate margins

## Summary statement

> INTAGIUM-ZX is a segmentation-mask storage and random-access engine that showed smaller bundles and faster random reads than PNG on tested raw benchmarks, with stronger gains on lower-class masks and more moderate but stable gains on higher-class raw masks.

## Reading the current benchmark set

- VOC2012 raw is the strongest current public benchmark because it is both raw and repeated.
- Oxford-IIIT Pet raw trimaps show stronger gains, but the smaller class count makes that dataset especially favorable.
- CamVid grouped and synthetic structured masks are useful references, but they should be read as secondary evidence rather than the main benchmark result in this repository.

## Scope reminder

These results apply to the tested segmentation-mask and label-map workloads documented in this repository.
They should not be interpreted as evidence that INTAGIUM-ZX is better than PNG for all images or all computer-vision data formats.

Archive or container tools such as ZIP, `tar.gz`, or 7z can be useful secondary comparison points, but PNG remains the primary public baseline in this repository because the benchmarked question is about common mask-file storage.
