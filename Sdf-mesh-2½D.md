This edit operation involves taking the output of the centerline operation and passing it through an SDF mesh generator.

Input:

![centerline_out](https://github.com/eadf/hallr/assets/655495/922b0ce5-f797-45c0-a706-959b80931032)

Output:

![sdf_mesh](https://github.com/eadf/hallr/assets/655495/697527ca-b429-4142-9adf-4a19c8db048b)

Each edge of the centerline output is replaced with a SDF cone, where the radius of the cone endpoints is the absolute value of Z (Z.abs()).

There are two possible sdf backends to select, [fast-surface-nets](https://crates.io/crates/fast-surface-nets) or [saft](https://crates.io/crates/saft)

The resulting mesh will maintain the same 2D outline as the centerline input geometry.

It's advisable to de-duplicate the vertices to ensure the mesh is watertight.