# Data Notes

## VOC2012 raw

- Raw masks were used.
- The original palette PNG masks were converted to plain single-channel raw ID PNGs.
- This conversion did not regroup or relabel classes.
- It only converted storage representation so the engine could read raw IDs directly.

## Oxford-IIIT Pet raw trimaps

- Raw trimap IDs were used.
- macOS metadata sidecar files beginning with `._` were excluded.
- Class IDs observed in the trimaps were: `1,2,3`.

## CamVid grouped

- This benchmark used grouped class IDs.
- It is included as a useful real benchmark reference, but it is not the same thing as a raw untouched benchmark.

## Synthetic structured masks

- This is included only as a best-case / exploratory reference.
- It should be read as exploratory evidence rather than the main benchmark result.
