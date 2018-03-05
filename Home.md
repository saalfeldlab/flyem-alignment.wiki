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