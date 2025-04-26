This edit operation takes connected 2d (XY) geometry (in world coordinates) and calculates the median-axis/centerline.

The centerline is offset in the Z axis based on the distance to the geometry:

![centerline_in](https://github.com/eadf/hallr/assets/655495/42aabc3e-feae-4edd-9af0-43e062570f9b)

![centerline_out](https://github.com/eadf/hallr/assets/655495/b7cb5549-b9ff-459e-8d97-d636ca069fdf)

This geometry is by itself not very useful, but it can be used as input for other operations like [Sdf-mesh2d](https://github.com/eadf/hallr/wiki/Sdf-mesh-2%C2%BDD)