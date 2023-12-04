This edit operation takes a number of 2d vertices and/or edges and creates a voronoi diagram out of them.
The geometry should be defined in the XY plane and it should be surrounded by a closed loop edge. Anything outside the closed loop will be ignored.

Input:

![Voronoi input](https://github.com/eadf/hallr/assets/655495/1effddcf-2ac5-402a-bb8f-d2c4b932a1c1)

Output:

![Voronoi output](https://github.com/eadf/hallr/assets/655495/025776b2-caed-456b-9070-e4006bfbecbd)

You can use the [select end vertices](https://github.com/eadf/hallr/wiki/Select-end-vertices) operation to select and remove the secondary edges connecting the Voronoi diagram to the surrounding closed loop.