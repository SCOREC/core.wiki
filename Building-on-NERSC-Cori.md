## ParMETIS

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
