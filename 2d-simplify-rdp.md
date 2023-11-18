This edit operation simplifies the 2d geometry using the rdp algorithm:

As input it uses some edge connected vertices and a numeric distance. 

![2d_simplify_in](https://github.com/eadf/hallr/assets/655495/5492d857-d148-4530-830c-3669cae7cc4a)

Output

![2d_simplify_out](https://github.com/eadf/hallr/assets/655495/1312cd16-baea-4977-99f8-1922c6d5f5c2)

If the geometry has vertexes connected to more than two edges, those vertexes will always remain after simplification:

![simplify_in](https://github.com/eadf/hallr/assets/655495/8c16848e-c659-48f3-bedd-dbed74f79287)

![simplify_out](https://github.com/eadf/hallr/assets/655495/c66dfc8a-434d-4190-b369-f3784253c42f)
