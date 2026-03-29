# Methodology

## Goal

Measure INTAGIUM-ZX against PNG on segmentation-mask style data.

## PNG baseline

- masks stored individually as PNG files in a folder

## INTAGIUM-ZX bundle workflow

- define a fixed class schema
- convert label values to compact internal indices
- choose 2-bit / 4-bit / 8-bit mode depending on class count
- pack masks into a single bundle
- compress payloads
- support random-access reads of individual entries

## Datasets and class schemas

- VOC2012 raw:
  - class schema: `0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,255`
- Oxford-IIIT Pet raw trimaps:
  - class schema: `1,2,3`

## Command structure

Typical private-binary compare command:

```bash
intagium-zx compare ./masks ./dataset.zxff "0,1,2,3" 1000
```

Dataset-specific examples:

```bash
intagium-zx compare ./voc2012_raw ./voc2012_raw.zxff "0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,255" 1000
intagium-zx compare ./oxford_pet_trimaps ./oxford_pet.zxff "1,2,3" 1000
```

## Metrics reported

- total PNG size
- total INTAGIUM-ZX bundle size
- saving percent versus PNG
- pack total time
- pack average time per frame
- average random-read latency for INTAGIUM-ZX
- average random-read latency for PNG
- speedup ratio: PNG read time divided by INTAGIUM-ZX read time

## Repeated-run policy

- repeated runs are preferred over single runs whenever possible
- the strongest current benchmark in this repository is VOC2012 raw repeated runs
- this repository currently includes 5 repeated runs for VOC2012 raw and 5 repeated runs for Oxford-IIIT Pet raw trimaps

## Runtime environment notes

This repository documents the command structure and repeated-run outputs, but it does not currently include a locked environment manifest for every published run.

At minimum, future benchmark reports should record:

- operating system and kernel
- CPU model
- compiler version
- OpenCV version
- zlib version
- storage medium
- read count and random seed

## Interpreting benchmark strength

A benchmark is stronger public evidence when:

- it is raw or close to raw
- the result repeats consistently
- the scope is stated honestly
