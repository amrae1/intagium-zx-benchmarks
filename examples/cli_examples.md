# CLI Examples

These examples assume access to the private INTAGIUM-ZX binary.

## Pack

```bash
intagium-zx pack ./masks ./dataset.zxff "0,1,2,3"
```

## List

```bash
intagium-zx list ./dataset.zxff
```

## Decode one entry

```bash
intagium-zx decode ./dataset.zxff 17 ./decoded_0017.png
```

## Compare against PNG

```bash
intagium-zx compare ./masks ./dataset.zxff "0,1,2,3" 1000
```

## Benchmark reproducibility note

The public repo documents command structure and benchmark outputs.
The private engine binary is still required to execute these commands.

## Example class schemas

- VOC2012 raw:
  `"0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,255"`
- Oxford trimaps:
  `"1,2,3"`
