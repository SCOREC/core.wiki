These are build instructions for building
Albany on the Blue Gene Q (AMOS) in the
PGES directory. Trilinos third party
libraries (TPLs) are already installed
in the PGES project, so the installation
of those will not be covered. Because
the Q is a closed network, we will be
pushing local Trilinos / Albany / and
core repositories from SCOREC workstations
to the Q to easily maintain up-to-date
versions of the software. 

## Create bare git repositories on the Q
Log onto the Blue Gene Q
<pre>
ssh USER@lp02.ccni.rpi.edu
ssh q
</pre>
and cd into your scratch directory
<pre>
cd scratch
</pre>
Create three bare repositories for Trilinos,
Albany, and core, respectively
<pre>
git init --bare publicTrilinos.git
git init --bare Albany.git
git init --bare core.git
</pre>

## Get the necessary software
On a SCOREC workstation, cd into a working
directory of your choosing and obtain
Trilinos, Albany, and SCOREC/core by typing
<pre>
git clone https://software.sandia.gov/trilinos/repositories/publicTrilinos
git clone https://github.com/gahansen/Albany.git
git clone https://github.com/SCOREC/core.git
</pre>
Cloning publicTrilinos and Albany will take while,
so do be patient.

Now we are going to add
[remote repositories](https://help.github.com/articles/about-remote-repositories/)
to each of these newly cloned repositories

<pre>
cd publicTrilinos
git remote add cci USER@lp02.ccni.rpi.edu:scratch/publicTrilinos.git
cd ../Albany
git remote add cci USER@lp02.ccni.rpi.edu:scratch/Albany.git
cd ../core
git remote add cci USER@lp02.ccni.rpi.edu:scratch/core.git
</pre>

Now that we have remote repositories added to our local
repositories, we are going to push up-to-date versions to the
remote repository (the repository created on the Q)
<pre>
cd ../publicTrilinos
git pull
git push cci master
cd ../Albany
git pull
git push cci master
cd ../core
git pull
git push cci master
</pre>

## build Trillions
Log back onto the Q and cd into ~/scratch.
<pre>
git clone publicTrilinos.git
cd publicTrilinos
git clone ../core.git SCOREC
mkdir build
cd build
**make configTrilinos.sh**
chmod +x configTrilinos.sh
./config.sh
make -j 4
make install -j 4
</pre>

This example configTrilinos.sh points to
the TPLs in the PGES project, and is sufficient
for building Albany

<pre>
# Modify these paths for your system.
TOOLS=/gpfs/u/home/PGES/PGESgnzw/barn-shared/tpls
TRILINSTALLDIR=../install-trilinos
BOOSTDIR=$TOOLS
NETCDFDIR=$TOOLS
HDF5DIR=$TOOLS
ZLIBDIR=$TOOLS
SUPERLUDIR=$TOOLS/superlu
PARMETISDIR=$TOOLS
BLASDIR=$TOOLS
LAPACKDIR=$TOOLS
HAVE_LL=ON

rm -f CMakeCache.txt;

cmake \
 -D Trilinos_DISABLE_ENABLED_FORWARD_DEP_PACKAGES=ON \
 -D CMAKE_INSTALL_PREFIX:PATH=${TRILINSTALLDIR} \
 -D CMAKE_BUILD_TYPE:STRING=NONE \
 -D TPL_ENABLE_MPI:BOOL=ON \
 -D CMAKE_C_FLAGS:STRING="-O2 -g" \
 -D CMAKE_CXX_FLAGS:STRING="-O2 -g -Wno-deprecated-declarations -Wno-sign-compare" \
 -D Trilinos_EXTRA_LINK_FLAGS:STRING="-ldl" \
 -D CMAKE_VERBOSE_MAKEFILE:BOOL=OFF \
 -D BUILD_SHARED_LIBS:BOOL=OFF \
 -D Trilinos_ENABLE_SECONDARY_TESTED_CODE:BOOL=OFF \
\
 -D Trilinos_ENABLE_ALL_PACKAGES:BOOL=OFF \
 -D Trilinos_WARNINGS_AS_ERRORS_FLAGS:STRING="" \
 -D Trilinos_ENABLE_Teuchos:BOOL=ON \
 -D Trilinos_ENABLE_Shards:BOOL=ON \
 -D Trilinos_ENABLE_Sacado:BOOL=ON \
 -D Trilinos_ENABLE_Epetra:BOOL=ON \
 -D Trilinos_ENABLE_EpetraExt:BOOL=ON \
 -D Trilinos_ENABLE_Ifpack:BOOL=ON \
 -D Trilinos_ENABLE_AztecOO:BOOL=ON \
 -D Trilinos_ENABLE_Amesos:BOOL=ON \
 -D Trilinos_ENABLE_Anasazi:BOOL=ON \
 -D Trilinos_ENABLE_Belos:BOOL=ON \
 -D Trilinos_ENABLE_ML:BOOL=ON \
 -D Trilinos_ENABLE_Phalanx:BOOL=ON \
 -D Trilinos_ENABLE_Intrepid:BOOL=ON \
 -D Trilinos_ENABLE_NOX:BOOL=ON \
 -D Trilinos_ENABLE_Stratimikos:BOOL=ON \
 -D Trilinos_ENABLE_Thyra:BOOL=ON \
 -D Trilinos_ENABLE_Rythmos:BOOL=ON \
 -D Trilinos_ENABLE_MOOCHO:BOOL=ON \
 -D Trilinos_ENABLE_Stokhos:BOOL=ON \
 -D Trilinos_ENABLE_Piro:BOOL=ON \
 -D Trilinos_ENABLE_Teko:BOOL=ON \
\
 -D Trilinos_ENABLE_STKIO:BOOL=ON \
 -D Trilinos_ENABLE_STKMesh:BOOL=ON \
 -D TPL_ENABLE_Boost:BOOL=ON \
 -D Boost_INCLUDE_DIRS:FILEPATH="$BOOSTDIR/include" \
 -D Boost_LIBRARY_DIRS:FILEPATH="$BOOSTDIR/lib" \
 -D TPL_ENABLE_BoostLib:BOOL=ON \
 -D BoostLib_INCLUDE_DIRS:FILEPATH="$BOOSTDIR/include" \
 -D BoostLib_LIBRARY_DIRS:FILEPATH="$BOOSTDIR/lib" \
\
 -D Trilinos_ENABLE_SEACAS:BOOL=ON \
 -D TPL_ENABLE_X11:BOOL=OFF \
 -D TPL_ENABLE_Matio:BOOL=OFF \
 -D Trilinos_ENABLE_SEACASIoss:BOOL=ON \
 -D Trilinos_ENABLE_SEACASExodus:BOOL=ON \
 -D TPL_ENABLE_Netcdf:BOOL=ON \
 -D Netcdf_INCLUDE_DIRS:PATH="$NETCDFDIR/include" \
 -D Netcdf_LIBRARY_DIRS:PATH="$NETCDFDIR/lib" \
 -D TPL_Netcdf_LIBRARIES:STRING="$NETCDFDIR/lib64/libnetcdf.a;$HDF5DIR/lib/libhdf5_hl.a;$HDF5DIR/lib/libhdf5.a;$ZLIBDIR/lib/libz.a" \
 -D TPL_ENABLE_HDF5:BOOL=ON \
 -D HDF5_INCLUDE_DIRS:PATH="$HDF5DIR/include" \
 -D HDF5_LIBRARY_DIRS:PATH="$HDF5DIR/lib" \
 -D TPL_HDF5_LIBRARIES:STRING="$HDF5DIR/lib/libhdf5.a;$ZLIBDIR/lib/libz.a" \
 -D TPL_ENABLE_Zlib:STRING=ON \
 -D Zlib_INCLUDE_DIRS:PATH="$ZLIBDIR/include" \
 -D Zlib_LIBRARY_DIRS:PATH="$ZLIBDIR/lib" \
\
 -D TPL_ENABLE_BLAS:STRING=ON \
 -D TPL_BLAS_LIBRARIES:FILEPATH="$BLASDIR/lib/libblas.a" \
 -D TPL_ENABLE_LAPACK:STRING=ON \
 -D TPL_LAPACK_LIBRARIES:FILEPATH="$LAPACKDIR/lib/liblapack.a" \
\
 -D Trilinos_ENABLE_Tpetra:BOOL=ON \
 -D Trilinos_ENABLE_Kokkos:BOOL=ON \
 -D Trilinos_ENABLE_Ifpack2:BOOL=ON \
 -D Trilinos_ENABLE_Amesos2:BOOL=ON \
 -D Trilinos_ENABLE_Zoltan2:BOOL=ON \
 -D Trilinos_ENABLE_MueLu:BOOL=ON \
 -D Amesos2_ENABLE_KLU2:BOOL=ON \
\
 -D Trilinos_ENABLE_SCOREC:BOOL=ON \
 -D PCU_COMPRESS:BOOL=ON \
 -D SCOREC_DISABLE_STRONG_WARNINGS:BOOL=ON \
 -D Trilinos_ENABLE_EXPORT_MAKEFILES:BOOL=OFF \
 -D Trilinos_ASSERT_MISSING_PACKAGES:BOOL=OFF \
\
 -D TPL_ENABLE_ParMETIS:STRING=ON \
 -D ParMETIS_INCLUDE_DIRS:PATH="$PARMETISDIR/include" \
 -D ParMETIS_LIBRARY_DIRS:PATH="$PARMETISDIR/lib" \
 -D TPL_ENABLE_METIS:STRING=ON \
 -D METIS_INCLUDE_DIRS:PATH="$PARMETISDIR/include" \
 -D METIS_LIBRARY_DIRS:PATH="$PARMETISDIR/lib" \
 -D Zoltan_ENABLE_ULLONG_IDS:BOOL=ON \
 -D Teuchos_ENABLE_LONG_LONG_INT:BOOL=$HAVE_LL \
\
 -D Trilinos_ENABLE_EXPLICIT_INSTANTIATION:BOOL=ON \
 -D Tpetra_INST_FLOAT=OFF \
 -D Tpetra_INST_INT_INT=ON \
 -D Tpetra_INST_DOUBLE=ON \
 -D Tpetra_INST_COMPLEX_FLOAT=OFF \
 -D Tpetra_INST_COMPLEX_DOUBLE=OFF \
 -D Tpetra_INST_INT_LONG=OFF \
 -D Tpetra_INST_INT_UNSIGNED=OFF \
 -D Tpetra_INST_INT_LONG_LONG=$HAVE_LL \
\
 ..
</pre>

## build Albany
<pre>
cd ~/scratch
git clone Albany.git
cd Albany
cd build
** make configAlbany.sh **
chmod +x configAlbany.sh
./configAlbany.sh
make -j 4
</pre>

The example configAlbany.sh builds Albany
with the LCM project enabled, to enable mechanics
simulations, and points to the Trilinos that
was just installed in ~/scratch

<pre>
#!/bin/sh
export TRILINOS_INSTALL_DIR=../publicTrilinos/install-trilinos
cmake \
  -D ALBANY_TRILINOS_DIR:FILEPATH="$TRILINOS_INSTALL_DIR" \
  -DUSE_PUBLICTRILINOS:BOOL=True \
  -D ENABLE_LCM:BOOL=ON \
  -D ENABLE_QCAD:BOOL=OFF \
  -D ENABLE_LCM_SPECULATIVE:BOOL=OFF \
  -D ENABLE_LAME:BOOL=OFF \
  -D CMAKE_VERBOSE_MAKEFILE:BOOL=OFF \
  -D ENABLE_DEBUGGING:BOOL=OFF \
  -D ENABLE_CHECK_FPE:BOOL=OFF \
  -D ENABLE_HYDRIDE:BOOL=OFF \
  -D ENABLE_SCOREC:BOOL=ON \
  -D ENABLE_FELIX:BOOL=OFF \
  -D ENABLE_MOR:BOOL=OFF \
  -D ENABLE_ALBANY_CI:BOOL=OFF \
  -D ENABLE_ASCR:BOOL=OFF \
  -D ENABLE_SG_MP:BOOL=OFF \
  -D ENABLE_64BIT_INT:BOOL=ON \
  -D ENABLE_ALBANY_EPETRA_EXE:BOOL=ON \
  -D ENABLE_MALLINFO:BOOL=ON \
  -D ENABLE_GETRUSAGE:BOOL=ON \
  -D ENABLE_KERNELGETMEMORYSIZE:BOOL=ON \
../
</pre>