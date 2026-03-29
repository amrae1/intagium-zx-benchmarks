# Benchmark Summary

| Benchmark | Data type | Classes | Class schema | Mode | Saving vs PNG | Read speed vs PNG | Stability | Notes |
|---|---|---:|---|---|---:|---:|---|---|
| VOC2012 raw | Raw segmentation masks | 22 | `0,1,2,...,20,255` | 8-bit | 21.91% | 1.156x +/- 0.020 | Repeated, stable | Strongest current public benchmark |
| Oxford-IIIT Pet raw trimaps | Raw trimaps | 3 | `1,2,3` | 2-bit | 32.80% | 1.637x +/- 0.384 | Repeated, noisier | Strong low-class benchmark |
| CamVid grouped | Grouped real benchmark | 12 approx. | grouped labels | 4-bit | 33.56% | 2.601x | Single run | Useful reference, not fully raw |
| Synthetic structured masks | Synthetic masks | 9 approx. | synthetic structured schema | 4-bit | 44.12% | 2.671x | Exploratory | Best-case style reference only |
