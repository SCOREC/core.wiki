## Changing chef input files
0. starting with a clean ```meshes``` directory
1. edit the ```.inp``` files as needed in ```meshes```
2. backup the modified directory 
 * ```cp -r meshes modified-inp```
3. run the tests 
 * ```ctest``` 
4. if all tests pass then 
 0. delete the dirty directory 
   * ```rm -rf meshes``` 
 1. restore the clean directory 
   * ```cp -r modified-inp meshes```
 2. create the tarball 
   * ```tar czf pumi_test_meshes.tar.gz meshes```
 3. [upload the tarball](https://github.com/SCOREC/core/wiki/Uploading-Test-Meshes)
5. if a mesh comparison test fails
 0. check if the newly generated mesh is correct
 1. backup the dirty directory 
   * ```cp -r meshes meshes_dirty```
 2. restore the clean directory 
   * ```cp -r modified-inp meshes```
 3. copy the newly generated mesh from ```meshes_dirty/phasta/path/to/test/*out_mesh``` to ```meshes/phasta/path/to/test/good_mesh```
 4. backup the clean directory
   * ```cp -r meshes modified-inp-and-mesh```
 5. goto 4