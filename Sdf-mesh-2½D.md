This edit operation takes the output of the centerline operation and runs it through a sdf mesh generator:

![centerline_out](https://github.com/eadf/hallr/assets/655495/922b0ce5-f797-45c0-a706-959b80931032)

![sdf_mesh](https://github.com/eadf/hallr/assets/655495/697527ca-b429-4142-9adf-4a19c8db048b)

Each edge of the centerline output is replaced with a cone where the radius of the cone end points is the Z.abs() value.
The output will have the same 2d outline as the input 2d geometry sent in to centerline.