This edit operation takes a number of 2d vertices and/or edges and creates a voronoi diagram out of them.

The geometry should be defined in the XY plane (world coordinates) and it should be surrounded by a closed loop edge. 

Anything outside the closed loop will be ignored.

Input:

![Voronoi input](https://github.com/user-attachments/assets/f06ae987-d2f3-40c6-ba56-876280c9040b)

Output:

![Voronoi output](https://github.com/user-attachments/assets/931f6e02-5782-4aeb-8b50-733c5fcff391)

You can use the [select end vertices](https://github.com/eadf/hallr/wiki/Select-end-vertices) operation to select and remove the secondary edges connecting the Voronoi diagram to the surrounding closed loop.