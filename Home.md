# Notes

## Applying transforms to points
The transforms that "hot-knife" applies to raw slabs in the course of alignment (annotated).
This is the inverse (rendering) transformation, but I'll order them here in the "forward" direction.

1. [Y-Z permutation](https://github.com/saalfeldlab/hot-knife/blob/274df132f65c96e212dc2b28c2741dab9faec84f/src/main/java/org/janelia/saalfeldlab/hotknife/ViewAlignedSlabSeries.java#L208)
2. [The interpolated "transition" transform](https://github.com/saalfeldlab/hot-knife/blob/274df132f65c96e212dc2b28c2741dab9faec84f/src/main/java/org/janelia/saalfeldlab/hotknife/ViewAlignedSlabSeries.java#L202-L211)
   * [The target interval is given by the n5 attributes and top/bot offsets passed as arguments](https://github.com/saalfeldlab/hot-knife/blob/274df132f65c96e212dc2b28c2741dab9faec84f/src/main/java/org/janelia/saalfeldlab/hotknife/ViewAlignedSlabSeries.java#L183-L185)
3. [An x-y-z offset](https://github.com/saalfeldlab/hot-knife/blob/274df132f65c96e212dc2b28c2741dab9faec84f/src/main/java/org/janelia/saalfeldlab/hotknife/ViewAlignedSlabSeries.java#L213)
   * [Because subsampling also offsets intervals to zero](https://github.com/imglib/imglib2/blob/master/src/main/java/net/imglib2/view/Views.java#L899-L900)
4. [A z-offset](https://github.com/saalfeldlab/hot-knife/blob/274df132f65c96e212dc2b28c2741dab9faec84f/src/main/java/org/janelia/saalfeldlab/hotknife/ViewAlignedSlabSeries.java#L234-L237)
   * [See the hard-coded list of z-offsets per slab here](https://github.com/saalfeldlab/flyem-alignment/blob/master/src/main/java/org/janelia/render/SynapseJsonXfmFlyemInc.java#L294-L315)
5. [A transform from Stephan's export to FlyEM's export](https://github.com/saalfeldlab/flyem-alignment/blob/master/src/main/java/org/janelia/render/SynapseJsonXfmFlyemInc.java#L147-L151)
   * [See also: Stuart's notes on this](https://github.com/janelia-flyem/hemibrain-dvid-ingestion-status/blob/master/hemibrain.md)

## Gary's prediction counts and spatial bounds
| Slab | Type | Count | min : max |
| ---- | -----| ----- | --------- |
| 22 | New | ( 1,266,213) | [58; 20; 16] : [25,801; 2,086; 22,943] |
| 23 | Old | ( 1,073,963)  | [46 1,121; 16] : [29,970; 3,715; 21,457] |
| 24 | New | ( 1,145,978) |  [47; 35; 35] : [33,024; 2,893; 24,001] |
| 25 | Old | ( 525,683)  |  [1,052; 1165; 17] : [32,971; 3,951; 21,884] |
| 26 | Old |  ( 982,435) | [3,443; 2166; 17] : [36,651; 4,981; 30,591] |
| 27 | Old | ( 1,235,391) | [3,515; 1635; 17] : [35,813; 4,327; 35,368]  |
| 28 | New |  ( 2,479,697) | [37; 35, 35] : [32,531; 2,597; 34,767] |
| 29 | New | ( 2,123,925) | [36; 35; 35] : [31,591; 2,669; 35,327] |
| 30 | New | ( 2,290,060) |  [142; 35; 35] : [31,682; 2,632; 38,615] |
| 31 | New |  ( 1,947,005) | [58; 35, 35] : [32,092; 2,683; 32,414] |
| 32 | New | ( 1,620,337) | [141; 35; 35] : [29,903; 2,672; 31,599] |
| 33 | New | ( 2,056,542) | [40,; 35; 35] : [31,728; 2,599; 28,418] |
| 34 | New | ( 2,428,178) | [174; 35; 35] : [31,967; 2,658; 29,126] |

## Stephan's slab offset parameters
```
-i '/slab-22/raw'
-t 20
-b 2086

-i '/slab-23/raw'
-t 4
-b 2620

-i '/slab-24/raw'
-t 20
-b 2909

-i '/slab-25/raw'
-t 2
-b 2813

-i '/slab-26/raw'
-t 4
-b 2840

-i '/slab-27/raw'
-t 0
-b 2714

-i '/slab-28/raw'
-t 20
-b 2613

-i '/slab-29/raw'
-t 20
-b 2685

-i '/slab-30/raw'
-t 20
-b 2648

-i '/slab-31/raw'
-t 20
-b 2699

-i '/slab-32/raw'
-t 20
-b 2688

-i '/slab-33/raw'
-t 20
-b 2615

-i '/slab-34/raw'
-t 20
-b 2674
```

## Example
![DVID image data with transformed synapses](https://github.com/saalfeldlab/flyem-alignment/wiki/figs/xfmedSlabs_w_hemiBrainDvid.png "DVID image data with transformed synapses")
