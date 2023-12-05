This edit operation takes 2d geometry as input and generates a 2½ mesh from it. 
Similarly to the Centerline operation it takes 2d geometry connected in a loop and calculates the centerline/median axis. 
This information is then used for the mesh generation.

It accepts loose lines and vertices, but the will have to be encircled by a loop geometry.

![centerline_in](https://github.com/eadf/hallr/assets/655495/b31f46e8-2c52-4644-b21a-43372c485abf)

![voronoi_mesh_out](https://github.com/eadf/hallr/assets/655495/e7595d16-2fb3-4231-888d-28456934eda9)

Note that the operation uses all connected geometry, including the inside of 'a' in this example.

This can easily be fixed manually using the [Select-collinear-edges](https://github.com/eadf/hallr/wiki/Select-collinear-edges) operation:

![voronoi_mesh_cleanup](https://github.com/eadf/hallr/assets/655495/08ae5bf1-29a1-4cc5-8d4b-c8cfa857ab39)

Followed by a tri-to-quad and a limited dissolve:

![dissolve](https://github.com/eadf/hallr/assets/655495/093a767c-ccc2-4b79-8e83-f2d1d8a81cef)

The finer simplification and discretization values you use, the smoother the mesh will become.
