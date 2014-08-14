# Download  
  cd $WORK/
  git clone git@github.com:SCOREC/core.git 
# Setup
  module swap mvapich2 impi 
  module load cmake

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

# Configure
  cd core
  mkdir build
  cd build
  ../configPhi.sh

# Build
  make balance -j 8

# Download the test meshes
  cd $SCRATCH/
  svn co http//redmine.scorec.rpi.edu/anonsvn/meshes 

# Run 
  mkdir $SCRATCH/testBalance
  cd $SCRATCH/testBalance
Create an executable run script 'balance.sh':
<pre>export MIC_MY_NSLOTS=4
  export MIC_PPN=60
  ibrun.symm  -m "$WORK/core/build/test/balance  $SCRATCH/meshes/torus/torus.dmg $SCRATCH/meshes/torus/4imb/torus.smb torusBal4p/"
</pre>
  sbatch -N 1 -n 1 -p development -t 5 ./balance.sh

# Expected output
<pre>model ../../meshes/torus/torus.dmg loaded in 0.000230 seconds
mesh ../../meshes/torus/4imb/torus.smb loaded in 0.052261 seconds
mesh entity counts: v 3816 e 22043 f 34884 r 16661
centroid balanced to 1.100000 in 0.156038 seconds
mesh torusBal4p/ written in 0.031354 seconds
</pre>

