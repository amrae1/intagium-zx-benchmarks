# FAQ

## Is INTAGIUM-ZX a general image codec?
No. The current benchmarked scope is segmentation masks and label maps.

## Is the engine public in this repository?
No. This repository is benchmark-only.

## How do I request private access?
Use the contact path listed in `BINARY_ACCESS.md` to request a private evaluation binary or package.

## Why are some results much higher than others?
Because the engine benefits more on lower-class structured masks than on higher-class raw masks.

## What is the strongest public benchmark here?
VOC2012 raw repeated runs.

## Why is Oxford Pet stronger than VOC?
Oxford trimaps use only 3 classes, which is highly favorable for the engine.

## Why is CamVid not the main claim?
Because the strongest benchmark evidence in this repository comes from raw repeated benchmarks, while CamVid here was grouped.
