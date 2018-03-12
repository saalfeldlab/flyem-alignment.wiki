# Examples

## Slab 27
This slab seems to have the most singularities

### An example outside of neuropil
* In Gary's predictions ( 35261.0, 1747.0, 5933.0 )
* Equivalent point in raw data Saalfeld convention ( 35261.0, 112.0, 5933.0 )
* [It's approximate location in the dvid export](http://emdata3.int.janelia.org:8600/neuroglancer/#!{%27layers%27:{%27grayscale%27:{%27type%27:%27image%27_%27source%27:%27dvid://http://emdata3.int.janelia.org:8600/a89eb3af216a46cdba81204d8f954786/grayscale%27}}_%27navigation%27:{%27pose%27:{%27position%27:{%27voxelSize%27:[8_8_8]_%27voxelCoordinates%27:[20998.591796875_36608.65234375_6394.50830078125]}}_%27zoomFactor%27:5.926545765453689}_%27showSlices%27:false})

#### Specific points
First note the points below are permuted YZ relative to the above.
Second, the two source points below are displaced by 1 pixel in x, but are mapped to the same point.

* [35261.0, 5933.0, 112.0] -> [37764.3558499446, 9085.78999952591, 112.0]
* [35262.0, 5933.0, 112.0] -> [37764.3558499446, 9085.78999952591, 112.0]

[This code](https://github.com/saalfeldlab/flyem-alignment/commit/5163e4259d067f8655590d040f00fd908671ab7d#diff-ebcd05604633a39836d98eb3d64acd2a) produces the output:
```
p1 [35261.0, 5933.0, 112.0]   ->  [37764.3558499446, 9085.78999952591, 112.0]
p2 [35262.0, 5933.0, 112.0]   ->  [37764.3558499446, 9085.78999952591, 112.0]
 
 source points are separated by: [1.0, 0.0, 0.0]
 target points are separated by: [0.0, 0.0, 0.0]
```
when passed the arguments for slab27:
```
--n5Path '/nrs/flyem/data/tmp/Z0115-22.n5'
-j '/align-13'
-i '/slab-27/raw'
-c slab-27.top.face
-f slab-27.bot.face
-t 0
-b 2714
```