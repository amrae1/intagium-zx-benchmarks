# Dataset Notes

## VOC2012 raw

Why this benchmark matters:
- raw benchmark
- repeated measurements
- moderate class count beyond the easiest cases
- stable result quality

Class schema used:
- `0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,255`

This is currently the strongest public benchmark in this repository because it is both raw and repeated.

## Oxford-IIIT Pet raw trimaps

Why this benchmark matters:
- raw benchmark
- very low class count
- good illustration of where INTAGIUM-ZX can shine more strongly

Class schema used:
- `1,2,3`

Caution:
- the repeated results were noisier than VOC
- best used as a secondary supporting benchmark

## CamVid grouped

Why it is included:
- real benchmark family
- useful reference for grouped mask workflows

Caution:
- grouped labels are not the same as raw untouched labels
- this should be read as secondary evidence rather than the main benchmark result in this repository
