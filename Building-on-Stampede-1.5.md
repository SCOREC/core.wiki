## Environment

```
module load git cmake
```

## ParMETIS 4.0.3
```
#!/bin/bash -e
metis=/path/to/parmetis-4.0.3/metis/
cmake \
-DCMAKE_INSTALL_PREFIX=$1 \
-DMETIS_PATH=$metis \
-DGKLIB_PATH=$metis/GKlib \
-DCMAKE_C_COMPILER=mpicc \
-DCMAKE_CXX_COMPILER=mpicxx \
-DCMAKE_BUILD_TYPE=None \
-DCMAKE_C_FLAGS='-O2 -xMIC-AVX512 ' \
-DCMAKE_CXX_FLAGS='-O2 -xMIC-AVX512 ' \
..
```

## Zoltan 3.81
```
#!/bin/bash -ex
unset CXXCPP
../configure \
--prefix=$1 \
--with-parmetis \
--with-parmetis-libdir=$PARMETIS_INSTALL_DIR/lib \
--with-parmetis-incdir=$PARMETIS_INSTALL_DIR/include \
--enable-mpi \
--disable-examples \
--with-gnumake \
--with-id-type=ulong \
CXXCPP='mpicxx -E ' \
CC=mpicc \
CXX=mpicxx \
--with-cxxflags='-O2 -xMIC-AVX512 ' \
--with-cflags='-O2 -xMIC-AVX512 '
```

## Core
```
#!/bin/bash -ex
base=/path/to/working/directory/ #parent of the source directory
opt="-g -O3 -xMIC-AVX512 -static-intel"
cmake \
-DCMAKE_C_COMPILER=mpicc \
-DCMAKE_CXX_COMPILER=mpicxx \
-DCMAKE_BUILD_TYPE=None \
-DCMAKE_C_FLAGS="$opt" \
-DCMAKE_CXX_FLAGS="$opt" \
-DCMAKE_EXE_LINKER_FLAGS="$opt" \
-DCMAKE_INSTALL_PREFIX=$PWD/install \
-DPCU_COMPRESS=ON \
-DENABLE_ZOLTAN=ON \
-DIS_TESTING=True \
-DMESHES=$base/meshes \
-DMPIRUN=/opt/intel/impi/2017.0.098/intel64/bin/mpirun \
-DMPIRUN_PROCFLAG=-n \
$base/core
```

The following tests fail
```
4:bezierMesh
5:bezierMisc
6:bezierRefine
7:bezierSubdivision
8:bezierValidity
12:qr_test
```
