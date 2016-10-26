## environment file

create the file `env-drp.sh` with the following contents
```
module load \
  gcc \
  openmpi \
  simmetrix/simModSuite \
  cmake
```
Source the file
```
source env-drp.sh
```

## configure

create the file `config-drp.sh` with the following contents

```
cmake .. \
  -DCMAKE_C_COMPILER="mpicc" \
  -DCMAKE_CXX_COMPILER="mpicxx" \
  -DSIM_MPI="openmpi18" \
  -DENABLE_ZOLTAN=OFF \
  -DCMAKE_INSTALL_PREFIX=$PWD/install_nothread/ \
  -DENABLE_SIMMETRIX=True \
  -DSIM_PARASOLID=True \
  -DPCU_COMPRESS=True \
  ..
```

make a build directory and go into it and run the configure script

```
mkdir build
cd build
source ../config-drpsh
```

## make

```
make -j8
```