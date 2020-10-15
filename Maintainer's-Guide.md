## Creating a Release

1. create a github issue documenting significant release changes; review the commit log and closed issues to find them

```
This issue is to document functionality and features added to PUMI since the #.#.# release (SHA1):

 - <feature> (SHA1,issueNumber)
 - <otherfeature> (SHA1,issueNumber)
```

2. increase the pumi version # in [CMakeLists.txt](https://github.com/SCOREC/core/blob/d200cb366813695d0f18b514d8d8ecc382cb79fc/CMakeLists.txt#L9) in the `develop` branch
3. commit; include the issue # in the commit message
4. push
5. merge develop to master
6. create and push tag 
```
git checkout master
git pull
# sanity check that the version commit is present!
git log -10 --decorate --oneline
git tag -a v#.#.# -m "PUMI version #.#.#"
git push origin v#.#.#
```

## Updating the spack version

1. Create a branch of spack `develop`

```
git checkout develop
git checkout -b pumi#### 
```

2. Edit `pumi/package.py` and be sure to change both the

- version number and 
- commit hash

3. As of spack 0.15.4 the following script will build and install pumi:

```
#!/bin/bash -x
date=`date +%F-%H-%M`
pumiSpackDir=$HOME/pumiSpack_${date}
mkdir -p $pumiSpackDir
cd $pumiSpackDir
git clone -b pumi224 https://github.com/SCOREC/spack.git
cd spack
export SPACK_ROOT=$PWD
source $SPACK_ROOT/share/spack/setup-env.sh
which spack # sanity check

#yaml files
spack external find --not-buildable --scope site

# setup scratch space for spack
spackScratch=$pumiSpackDir/spack_scratch
mkdir -p $spackScratch
(
cat <<APPEND_HEREDOC
config:
  build_stage:
   - \$tempdir/\$user/spack-stage
   - $spackScratch
   - ~/.spack/stage
APPEND_HEREDOC
) >> $SPACK_ROOT/etc/spack/config.yaml

spec="pumi" 
spack spec -I $spec
spack install $spec
```

4. Push the branch to `SCOREC/spack` and create a PR to Spack `develop`.