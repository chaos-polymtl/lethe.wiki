The conformal decomposition CGAl project aims at developing generic conformal decomposition methods in 2D and 3D by combining cgal with dealii. The goal is to cut elements through which an interface pass into sub triangles and to carry out the residual and matrix integration over these sub-triangles. 

Steps of the procedures are numbered as such. Classes indicate functions that must be written or generated before and are used in a step. Right now, procedures are written in the context of a 2D scheme, but eventually a 3D version will be written jointly.

# Step 1 - Identify the intersection points:

 Using the value of the distance function at the nodes of a quadrilateral, construct two new points that lie at on the edges of the elements using linear interpolation. These points are numbered subsequently to the original node of the quadrilateral, thus 4 and 5. Each node should bear a label saying if it is inside the solid geometry (solid), outside of the solid geometry (fluid) or on the position of the interface (interface)

# Step 2 - Construct the simplexes for the integration

 Using the CGAL library, construct the connectivity table of the triangles that decompose the domain. Label the triangles depending whether they are inside the solid geometry (solid) or outside (fluid)

## Class 1 - Construction of the triangles
 
 
 With the location of the points of the triangles and the connectivity tables, constructs:
 
 ### Function 1.1 -  Construction of triangles

 A list of the three points of the triangles numbered from 0 to 2 in the right numbering (counter-clockwise)

 ### Function 1.2 - Construction of the quadrature rule

 Given the three points of the triangle, construct the location of the quadrature points and their weights

 ### Function 1.3 - Evaluation of the shape function
 
 Evaluate the shape functions at the location of the quadrature points

 ### Function 1.4 - Evaluation of the shape function gradients

 Evaluate the gradient of the shape functions at the location of the quadrature points

 ### Function 1.5 - Interpolation of a variable in a triangle
 
 ### Function 1.6 - Gradient of a variable

 

 
