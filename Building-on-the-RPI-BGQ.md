## environment file

create the file `envXl.sh` with the following contents
```
module load \
  xl \
  cmake \
  parmetis/xl \
  zoltan/xl \
  bzip2/xl
```
Source the file
```source envXl.sh```

## configure

create the file `config.xl.sh` with the following contents

```
#!/bin/bash -ex
cmake .. \
  -DCMAKE_C_COMPILER="mpicc" \
  -DCMAKE_CXX_COMPILER="mpicxx" \
  -DCMAKE_C_FLAGS="-O2 -g -qminimaltoc" \
  -DCMAKE_CXX_FLAGS="-O2 -g -qminimaltoc" \
  -DENABLE_ZOLTAN=ON \
  -DPCU_COMPRESS=ON \
  -DIS_TESTING=ON
```

make a build directory and run the configure script

```
mkdir build
cd build
chmod +x ../config.xl.sh
../config.xl.sh
```

## make

```
make -j8
```
