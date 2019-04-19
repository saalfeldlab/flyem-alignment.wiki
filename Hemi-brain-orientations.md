This page describes the different orientations of the hemibrain dataset.

## Dvid 
The Dvid dataset will be the "standard" / "canonical" orientation of the dataset.

### Pixel
As described [here](https://github.com/janelia-flyem/hemibrain-dvid-ingestion-status/blob/master/hemibrain.md), the dataset is contained in the pixel interval with 

`min = [0, 0, 0]` and 

`max = [34427, 39725, 41394]`.

### Physical
The volume has pixel spacing `8 x 8 x 8`nm, and as a result, points from `DvidPixel` can be transformed to points in `DvidPhysical(um)` by applying:
```
0.008, 0.0, 0.0, 0.0
0.0, 0.008, 0.0, 0.0
0.0, 0.0, 0.008, 0.0
0.0, 0.0, 0.0, 1.0
```

## N5

The n5 export of the hemibrain here:

`/nrs/flyem/data/tmp/Z0115-22.export.n5/22-34`

can be transformed to Dvid pixel space using the affine transform below.
This transforms points from Dvid pixel space to N5 space:

```
0.0, 0.0, -1.0, 34427 
1.0, 0.0, 0.0, 0.0
0.0, 1.0, 0.0, 0.0
0.0, 0.0, 0.0, 1.0
```
