The following instructions assume use of the Intel compilers.  Switching the programming environment module should not require changes to the scripts.

# KNL

```
module swap craype-haswell craype-mic-knl
module load cmake
```

## Bzip2

Make a script with the following contents and run it:

NOTE: As of 09/17/18 the bzip.org website is unregistered, so the ```http://www.bzip.org/1.0.6/bzip2-1.0.6.tar.gz``` file is unobtainable. The script has been switched to use ```https://fossies.org/linux/misc/bzip2-1.0.6.tar.gz``` instead.

```
#!/bin/bash -e
[ $# -ne 1 ] && echo "Usage: $0 <path to deps install dir>" && exit 1
DEPS_INSTALL_DIR=$1
[ ! -e $DEPS_INSTALL_DIR ] &&  echo "ERROR $DEPS_INSTALL_DIR does not exist" && exit 1
wget https://fossies.org/linux/misc/bzip2-1.0.6.tar.gz
tar xf bzip2-1.0.6.tar.gz
cd bzip2-1.0.6
sed -i 's!CC=gcc!CC=cc!g' Makefile
make -j4 install PREFIX=$DEPS_INSTALL_DIR
```

## ParMETIS

Make a script with the following contents and run it.

```
#!/bin/bash -e
[ $# -ne 1 ] && echo "Usage: $0 <path to deps install dir>" && exit 1
[ ! -e $1 ] &&  echo "ERROR $1 does not exist" && exit 1
set -x
DEPS_INSTALL_DIR=$1
wget http://glaros.dtc.umn.edu/gkhome/fetch/sw/parmetis/parmetis-4.0.3.tar.gz
tar xf parmetis-4.0.3.tar.gz
cd parmetis-4.0.3
sed -i 's/IDXTYPEWIDTH 32/IDXTYPEWIDTH 64/g' metis/include/metis.h
cmake -DCMAKE_INSTALL_PREFIX=$DEPS_INSTALL_DIR \
-DMETIS_PATH=$PWD/metis -DGKLIB_PATH=$PWD/metis/GKlib \
-DCMAKE_C_COMPILER=cc -DCMAKE_CXX_COMPILER=CC
make
#because there is no installer...
mkdir -p $DEPS_INSTALL_DIR/include
mkdir -p $DEPS_INSTALL_DIR/lib
cp metis/include/metis.h include/parmetis.h $DEPS_INSTALL_DIR/include
cp lib*metis/lib*metis.a $DEPS_INSTALL_DIR/lib/.
export PARMETIS_INSTALL_DIR=${DEPS_INSTALL_DIR}
```

## Zoltan

Make a script with the following contents and run it.

```
#!/bin/bash -e
[ $# -ne 1 ] && echo "Usage: $0 <path to deps install dir>" && exit 1
DEPS_INSTALL_DIR=$1
[ ! -e $DEPS_INSTALL_DIR ] &&  echo "ERROR $DEPS_INSTALL_DIR does not exist" && exit 1
[ ! -e $DEPS_INSTALL_DIR/include/metis.h ] &&
  echo "ERROR $DEPS_INSTALL_DIR/include/metis.h does not exist.  Install ParMETIS first." && exit 1
set -x
version=3.81
wget http://www.cs.sandia.gov/~kddevin/Zoltan_Distributions/zoltan_distrib_v${version}.tar.gz
tar xzf zoltan_distrib_v${version}.tar.gz
cd Zoltan_v${version}
mkdir buildIntel${NERSC_HOST}
cd buildIntel${NERSC_HOST}
unset CXXCPP
module swap craype-mic-knl craype-haswell #HACK to avoid cross-compile config errors
../configure --prefix=$DEPS_INSTALL_DIR --with-parmetis --with-parmetis-libdir=$DEPS_INSTALL_DIR/lib \
--with-parmetis-incdir=$DEPS_INSTALL_DIR/include --enable-mpi --disable-examples \
--with-gnumake --with-id-type=ulong CXXCPP='CC -E ' CC=cc CXX=CC
module swap craype-haswell craype-mic-knl
make install -j8
```

## Core

Create a build directory

```
mkdir build-core-simOn-knl-intel
cd !$ #bash-fu for the argument to the previous command
```

Make a script with the following contents, edit the paths, and run it.

```
#!/bin/bash -e
[ $# -ne 1 ] && echo "Usage: $0 </path/to/core/src/dir>" && exit 1
src=$1
[ ! -e $src ] &&  echo "ERROR core source directory $src does not exist" && exit 1
deps=/path/to/dependencies/install/dir
sim=/path/to/simmetrix/simModSuite/install/dir
simlib=$sim/lib/x64_rhel6_gcc44/
siminc=$sim/include
simmpi=simmetrixMpiLibrarySuffix
[ ! -e $deps ] &&  echo "ERROR deps $deps does not exist" && exit 1
[ ! -e $simlib ] &&  echo "ERROR simlib $simlib does not exist" && exit 1
[ ! -e $siminc ] &&  echo "ERROR siminc $siminc does not exist" && exit 1
export CMAKE_PREFIX_PATH=$deps:$simlib:$siminc
cmake $src \
-DCMAKE_CXX_COMPILER=CC \
-DCMAKE_C_COMPILER=cc \
-DCMAKE_SKIP_INSTALL_RPATH=true \
-DPCU_COMPRESS=ON \
-DMDS_ID_TYPE="long" \
-DMDS_SET_MAX=1024 \
-DENABLE_ZOLTAN=ON \
-DENABLE_SIMMETRIX=ON \
-DSIM_MPI=$simmpi \
-DCMAKE_INSTALL_PREFIX=$PWD/install
```