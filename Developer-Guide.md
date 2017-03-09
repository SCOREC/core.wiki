## Contributing 

Folks interested in contributing should check out the [Issues](https://github.com/SCOREC/core/issues) page.  There you should find some easy fixes for anyone with some C/C++ experience.  Before making changes take a look at the [style guide](https://github.com/SCOREC/core/blob/develop/STYLE.md).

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