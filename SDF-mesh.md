This edit operation converts each input edge to a SDF capsule of predefined radius.

Input:

![sdf_mesh_input](https://github.com/eadf/hallr/assets/655495/251b45d8-8405-4581-b2a9-803933ed3be4)

Output

![sdf_mesh_output](https://github.com/eadf/hallr/assets/655495/94f49e69-9ca6-4698-8d3e-8a3f3f2c2670)

There are two possible sdf backends to select, [fast-surface-nets](https://crates.io/crates/fast-surface-nets) or [saft](https://crates.io/crates/saft)

There is a variant of this operation (metavolume from edges) that instead returns blender meta-volumes, and those seem to always be manifold when converted to mesh.