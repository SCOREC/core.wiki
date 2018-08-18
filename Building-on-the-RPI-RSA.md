# Compile with mvapich2
## environment file

create the file `env-rsa.sh` with the following contents
```
module load \
  gcc/6.2.0_1 \
  mvapich2 \
  parmetis/4.0.3 \
  zoltan/3.8 \
  simmetrix/simModSuite \
  cmake
```
Source the file
```
source env-rsa.sh
```

## configure

create the file `config-rsa.sh` with the following contents

```
cmake .. \
  -DCMAKE_C_COMPILER="mpicc" \
  -DCMAKE_CXX_COMPILER="mpicxx" \
  -DSIM_MPI="mvapich2-2.0.1_1" \
  -DENABLE_ZOLTAN=ON \
  -DCMAKE_INSTALL_PREFIX=$PWD/install/ \
  -DENABLE_SIMMETRIX=True \
  -DSIM_PARASOLID=True \
  -DPCU_COMPRESS=True \
  -DPUMI_FORTRAN_INTERFACE=ON \
  -DCMAKE_Fortran_COMPILER="mpif90" \
  ..
```

make a build directory and go into it and run the configure script

```
mkdir build
cd build
source ../config-rsa.sh
```

## make and install

```
make install -j8
```


# Compile with openmpi

Please note that we don't have Zoltan for openmpi on RSA yet. So we have to turn Zoltan off when configuring. 

## environment file

create the file `env-rsa.sh` with the following contents
```
module load \
  gcc/6.3.0_1 \
  openmpi/2.1.1_1 \ 
  simmetrix/simModSuite/12.0-180811 \
  cmake/3.9.1
```
Source the file
```
source env-rsa.sh
```

## configure

create the file `config-rsa.sh` with the following contents

```
cmake .. \
  -DCMAKE_C_COMPILER="mpicc" \
  -DCMAKE_CXX_COMPILER="mpicxx" \
  -DSIM_MPI="openmpi2" \
  -DENABLE_ZOLTAN=OFF \
  -DCMAKE_INSTALL_PREFIX=$PWD/install/ \
  -DENABLE_SIMMETRIX=True \
  -DENABLE_FIELDSIM=True \
  -DSIM_PARASOLID=True \
  -DPCU_COMPRESS=True \
  -DPUMI_FORTRAN_INTERFACE=ON \
  -DCMAKE_Fortran_COMPILER="mpif90" \
  ..
```

make a build directory and go into it and run the configure script

```
mkdir build
cd build
source ../config-rsa.sh
```

## make and install

```
make install -j8
```
