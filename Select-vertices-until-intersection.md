This edit operation continues to select vertices that is only connected in a line. 
It takes as input geometry and some selected vertices and it selects all connected vertices until a 3(or higher) connection is detected.
It does not select the intersection vertex.

![select_vertices_until_intersection_in](https://github.com/eadf/hallr/assets/655495/21070ab3-3b93-4543-9b66-d43ee9d6aec1)

![select_vertices_until_intersection_out](https://github.com/eadf/hallr/assets/655495/8ffa5462-f4ec-4130-ae88-4905e17d3cdd)

The intention is to be able to select overlapping geometry for deletion:

![select_vertices_until_intersection_out_2](https://github.com/eadf/hallr/assets/655495/0c298fed-ad70-4c3c-812d-49450202203f)
