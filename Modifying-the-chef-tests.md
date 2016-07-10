## Changing chef input files
0. starting with a clean ```meshes``` directory
1. edit the ```.inp``` files as needed in ```meshes```
2. back this directory up to ```modified-inp```
3. run the test
4. if all tests pass then 
 0. ```rm -rf meshes``` 
 1. ```cp -r modified-inp meshes```
 2. ```tar czf pumi_test_meshes.tar.gz meshes```
 3. [upload the tarball](https://github.com/SCOREC/core/wiki/Uploading-Test-Meshes)
5. if mesh comparison tests fail
 0. copy the meshes directory to ```meshes_working```
 1. restore the 'modified-inp' meshes directory
 2. copy the new 'good' outputs to a clean tarball (no outputs)ehhh, that got broken...i'm going to put the sequence on our wiki