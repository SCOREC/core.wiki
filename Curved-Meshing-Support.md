# Curved Meshing Support

This wiki will describe the current status of curved meshing in APF, and the current and upcoming work.

## Status

Given a linear mesh and a geometry (Parasolid File, analytic geometry definition), boundary edges and triangles can be snapped to the geometry at node locations in parametric space. The current set of points used are from Chen and Babuska, 1995, and are better for interpolating than evenly spaced locations. For Bezier entities, interpolating point locations are converted to Bezier control points. On the interior, the mesh remains linear, thus only meshes with convex domains can be safely curved at this time.

## Curved Types.

Only simplices are supported at this time for 2D, 3D, and surface meshes.

The following curved entities are supported
* 2nd order Lagrange, all simplex types
* 2nd-6th order Bezier Curves
* 2nd-6th order Bezier Triangles
* 2nd-6th order Blended Bezier Triangles (Bezier curves with blending)
* 2nd-4th order Bezier Tetrahedra
* 2nd-6th order Blended Bezier Tetrahedra (Bezier curves and triangles with blending)
* 4th order G1 continuous triangles (Walton and Meek triangles)
* 4th order Full G1 tetrahedra (G1 on the model boundaries, Bezier Tetrahedra elsewhere)
* 4th order Blended G1 tetrahedra (G1 on the model boundaries, Blended Tetrahedra elsewhere)

## Nektar++

Nektar++ is currently modified to call APF for mesh queries. This is achieved using a Nektar++ input XML file with information about the APF mesh and Parasolid Geometry. All spatial location and Jacobian queries are made through APF, with information such as surface normals calculated from the Jacobian matrix. 

* Flow between two plates, domain is a cube.
* Poisson's Equation on a sphere.
* Hagen-Poiseuille Flow through a Cylinder

## Current Work

Current work is on implementing adaptive quality checks, using the convergence property of the Bezier control points to calculate the bounds Jacobian determinant, and thus determine validity of curved triangles and tetrahedra.

## To do list

The current to do list consists of porting mesh modification operations from FMDB to APF, See Kai's 2014 paper.

* Entity Reshaping
* Refinement
* Coarsening


