# Setup
<pre>cd core
module swap intel intel/14.0.1.106
module swap mvapich2 impi/4.1.3.049
module load cmake
</pre>

# Optional Dependencies

## Parmetis And Zoltan
Edit metis.h for 64bit indices:
<pre>
sed -i 's/IDXTYPEWIDTH 32/IDXTYPEWIDTH 64/g' metis/include/metis.h
</pre>
Create a ParMETIS configure script (call it <code>config.sh</code>)
<pre>
srcDir=/path/to/parmetis
installDir=/path/to/install/dir
cmake \
-DCMAKE_INSTALL_PREFIX=$installDir \
-DMETIS_PATH=$srcDir/metis/ \
-DGKLIB_PATH=$srcDir/metis/GKlib/ \
-DCMAKE_C_COMPILER=mpicc \
-DCMAKE_CXX_COMPILER=mpicxx \
-DCMAKE_BUILD_TYPE=None \
-DCMAKE_C_FLAGS='-O2 -mmic' \
-DCMAKE_CXX_FLAGS='-O2 -mmic' \
..
</pre>

Build ParMETIS
<pre>
mkdir build
cd build
../config.sh
make install 
cp libmetis/libmetis.* /path/to/install/dir/lib/                                            
cp ../metis/include/metis.h /path/to/install/dir/include/
</pre>

Create a Zoltan configure script (call it <code>config.sh</code>)
<pre>
depDir=/path/to/install/dir
unset CXXCPP
../configure \
--prefix=$depDir \
--with-parmetis \
--with-parmetis-libdir=$depDir/lib \
--with-parmetis-incdir=$depDir/include \
--enable-mpi \
--disable-examples \
--with-gnumake \
--with-id-type=ulong \
CXXCPP='mpicxx -E ' \
CC=mpicc \
CXX=mpicxx \
--with-cxxflags='-mmic ' \
--with-cflags='-mmic '
</pre>

Build Zoltan
<pre>
mkdir build
cd build
../config.sh
make install
</pre>

# Core

## Download
<pre>cd $WORK/
git clone git@github.com:SCOREC/core.git 
</pre>


Create a configure file 'configPhi.sh' with the following contents and execute permissions:
<pre>#!/bin/bash -ex
cmake \
-DCMAKE_CXX_COMPILER=mpicxx \
-DCMAKE_C_COMPILER=mpicc \
-DCMAKE_BUILD_TYPE=None \
-DCMAKE_C_FLAGS='-mmic -O2 -g ' \
-DCMAKE_CXX_FLAGS='-mmic -O2 -g -DMPICH_SKIP_MPICXX -DMPICH_IGNORE_CXX_SEEK ' \
-DCMAKE_EXE_LINKER_FLAGS='-mt_mpi ' \
-DENABLE_THREADS=ON \
../
</pre>
Optionally pass <code>-DENABLE_ZOLTAN=ON</code> to enable Zoltan support with the <code>CMAKE_PREFIX_PATH</code> environment variable pointing at the Zoltan and ParMETIS install directory.

## Configure
<pre>mkdir build
cd build
../configPhi.sh
</pre>
# Build
<pre>
make -j 8
make balance
</pre>

## Download the test meshes
<pre>cd $SCRATCH/
svn co http://redmine.scorec.rpi.edu/anonsvn/meshes 
</pre>

## Run 
<pre>mkdir $SCRATCH/testBalance
cd $SCRATCH/testBalance
</pre>
Create an executable run script 'balance.sh' with the following contents:
<pre>#!/bin/bash -ex
export MIC_MY_NSLOTS=4
export MIC_PPN=60
ibrun.symm  -m "$WORK/core/build/test/balance  $SCRATCH/meshes/torus/torus.dmg $SCRATCH/meshes/torus/4imb/torus.smb torusBal4p/"
</pre>
Submit the job with the proper allocation identifier:
<pre>sbatch -A <Allocation ID> -N 1 -n 1 -p development -t 5 ./balance.sh</pre>

## Expected output
<pre>model ../../meshes/torus/torus.dmg loaded in 0.000230 seconds
mesh ../../meshes/torus/4imb/torus.smb loaded in 0.052261 seconds
mesh entity counts: v 3816 e 22043 f 34884 r 16661
centroid balanced to 1.100000 in 0.156038 seconds
mesh torusBal4p/ written in 0.031354 seconds
</pre>