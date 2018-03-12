# Notes

## Applying transforms to points
The transforms that "hot-knife" applies to raw slabs in the course of alignment (annotated).
This is the inverse (rendering) transformation, but I'll order them here in the "forward" direction.

1. [Y-Z permutation](https://github.com/saalfeldlab/hot-knife/blob/274df132f65c96e212dc2b28c2741dab9faec84f/src/main/java/org/janelia/saalfeldlab/hotknife/ViewAlignedSlabSeries.java#L208)
2. [The interpolated "transition" transform](https://github.com/saalfeldlab/hot-knife/blob/274df132f65c96e212dc2b28c2741dab9faec84f/src/main/java/org/janelia/saalfeldlab/hotknife/ViewAlignedSlabSeries.java#L202-L211)
   * [The target interval is given by the n5 attributes and top/bot offsets passed as arguments](https://github.com/saalfeldlab/hot-knife/blob/274df132f65c96e212dc2b28c2741dab9faec84f/src/main/java/org/janelia/saalfeldlab/hotknife/ViewAlignedSlabSeries.java#L183-L185)
3. [An offset](https://github.com/saalfeldlab/hot-knife/blob/274df132f65c96e212dc2b28c2741dab9faec84f/src/main/java/org/janelia/saalfeldlab/hotknife/ViewAlignedSlabSeries.java#L213)
   * [Because subsampling also offsets intervals to zero](https://github.com/imglib/imglib2/blob/master/src/main/java/net/imglib2/view/Views.java#L899-L900)
4. [A z-offset](https://github.com/saalfeldlab/hot-knife/blob/274df132f65c96e212dc2b28c2741dab9faec84f/src/main/java/org/janelia/saalfeldlab/hotknife/ViewAlignedSlabSeries.java#L234-L237)

## Gary's prediction counts and spatial bounds
| Slab | Type | Count | min : max |
| ---- | -----| ----- | --------- |
| 22 | New | ( 1266213) | [58, 20, 16] : [25801, 2086, 22943] |
| 23 | Old | ( 1073963)  | [46, 1121, 16] : [29970, 3715, 21457] |
| 24 | New | ( 1145978) |  [47, 35, 35] : [33024, 2893, 24001] |
| 25 | Old | ( 525683)  |  [1052, 1165, 17] : [32971, 3951, 21884] |
| 26 | Old |  ( 982435) | [3443, 2166, 17] : [36651, 4981, 30591] |
| 27 | Old | ( 1235391) | [3515, 1635, 17] : [35813, 4327, 35368]  |
| 28 | New |  ( 2479697) | [37, 35, 35] : [32531, 2597, 34767] |
| 29 | New | ( 2123925) | [36, 35, 35] : [31591, 2669, 35327] |
| 30 | New | ( 2290060) |  [142, 35, 35] : [31682, 2632, 38615] |
| 31 | New |  ( 1947005) | [58, 35, 35] : [32092, 2683, 32414] |
| 32 | New | ( 1620337) | [141, 35, 35] : [29903, 2672, 31599] |
| 33 | New | ( 2056542) | [40, 35, 35] : [31728, 2599, 28418] |
| 34 | New | ( 2428178) | [174, 35, 35] : [31967, 2658, 29126] |

## Example
![DVID image data with transformed synapses](https://github.com/saalfeldlab/flyem-alignment/wiki/figs/xfmedSlabs_w_hemiBrainDvid.png "DVID image data with transformed synapses")
