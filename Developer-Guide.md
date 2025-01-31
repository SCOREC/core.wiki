## Contributing 

Folks interested in contributing should check out the [Issues](https://github.com/SCOREC/core/issues) page.  There you should find some easy fixes for anyone with some C/C++ experience.  Before making changes take a look at the [style guide](https://github.com/SCOREC/core/blob/develop/STYLE.md).

Additional guidelines:
* Don't break the build
* If in doubt, make a branch
* Run the ctest suite - everything must pass
* Don't try to force push to `master` or `develop`; it is disabled

## Internal APIs

Developers should refer to [[this document|http://scorec.rpi.edu/~cwsmith/crean_intro.pdf]] discussing the APIs and their organization.

## How are the branches setup?

The software repository setup is as follows:

1. Each repository has exactly two branches: `master` and `develop`.
2. All developers can modify the `develop` branch at will, without
restriction.
3. No developer may directly modify the `master` branch.
4. Every day, an automated process will perform regression
tests on both branches, and post the results online [here][0].
5. Every day, an automated process will merge all changes
from the `develop` branch to the `master` branch if and only
if the resulting `master` regression tests pass.
7. A select group of Owners may modify `master` for the limited
purposes of repairing the automated system.

The above text was taken from the [Automation](https://github.com/SCOREC/core/wiki/Automation) page.

## How does the build-system work?

We use [CMake](https://cmake.org/).  First, read this page on the [CMake build-system](https://cmake.org/cmake/help/v3.0/manual/cmake-buildsystem.7.html#include-directories-and-usage-requirements).  Then, take a look at [bob.cmake](https://github.com/SCOREC/core/blob/develop/cmake/bob.cmake) and one of the [CMakeLists.txt](https://github.com/SCOREC/core/blob/master/mth/CMakeLists.txt) files in sub-directory.

## Simmetrix 

### How do we use Simmetrix SimModSuite?

We use SimModSuite mostly for the interface to geometric modeling kernels.  In some cases apf-sim is used and there is a much stronger dependency (mesh, fields, etc.).

### There is a new version of SimModSuite.  How can I build against it?

1) increase the max version # here:
https://github.com/SCOREC/core/blob/ea65d5fb9e9c7915da289c9106d7b9f7b8c26727/cmake/FindSimModSuite.cmake#L77
2) run make and ensure that there are no additional warnings/errors
3) run ctest to ensure nothing is broken
4) push the max version # change

[0]:http://my.cdash.org/index.php?project=SCOREC

## Building Developer Documentation

Using https://github.com/SCOREC/core/blob/master/Doxyfile_internal.in more documentation on both internal and external APIs will be generated. 

- Install Doxygen 
  - on SCOREC RHEL9 systems the following modules will provide it:
```
module use /opt/scorec/spack/rhel9/v0201_4/lmod/linux-rhel9-x86_64/Core/
module load gcc/12.3.0-iil3lno mpich/4.1.1-xpoyz4t
module load doxygen/1.9.6-5ppxahb
```
- Run CMake
- Build documentation: `cmake --build /path/to/build/dir --target docInternal` or `cd /path/to/build/dir; make docInternal`