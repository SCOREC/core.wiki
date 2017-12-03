# List of utilities
In our tool-set under the test folder, there are a few utilities for the visualization and measurement of anisotropic meshes. These are
* `measureAnisoStats`
* `visualizeAnisoSizes`

# How to use
These utilities require an input `.smb` mesh which has two nodal fields. 
1. Field of type `apf::VECTOR` which holds the principal scales/sizes at each node (vertex for linear meshes) 2. Field of type `apf::MATRIC` which holds the principal directions at each node (vertex for linear meshes)
The name of these fields must be passed to the executable `measureAnisoStats` and `visualizeAnisoSizes`, as will be explained next.

## `measureAnisoStats`

## `visualizeAnisoSizes`