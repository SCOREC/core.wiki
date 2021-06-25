## Creating a Release

1. create a github issue documenting significant release changes; review the commit log and closed issues to find them

```
This issue is to document functionality and features added to PUMI since the #.#.# release (SHA1):

 - <feature> (SHA1,issueNumber)
 - <otherfeature> (SHA1,issueNumber)
```

2. apply the issue/PR label 'v#.#.#' to significant issues and PR that are part of the release
3. increase the pumi version # in [CMakeLists.txt](https://github.com/SCOREC/core/blob/d200cb366813695d0f18b514d8d8ecc382cb79fc/CMakeLists.txt#L9) in the `develop` branch
4. commit; include the issue # in the commit message

```
pumi version #.#.#                                                                                                                                                                                                                                                                                                           
                                                                                                                                                                                                                                                                                                                             
see issue #<###>
```

5. push
6. create the tag `git tag -a v#.#.# -m "PUMI version #.#.#"`
7. push the tag `git push origin v#.#.#`


## Updating the spack version

1. Create a branch of spack `develop`

```
git clone -b develop git@github.com:spack/spack.git 
git checkout -b pumi#### 
cd spack
git remote add scorec git@github.com:SCOREC/spack.git # add scorec remote for the new branch
source share/spack/setup-env.sh
```

2. Run `spack edit pumi` to edit `pumi/package.py` and change both the

- version number and 
- commit hash which changes the pumi version (step 4 above)

3. Push the new branch

```
git push -u scorec pumi####
```

4. As of spack 0.16.2 (develop@03f54ea4bb) the following script will build and install pumi.

Create a file named `testSpackPumi.sh`:

```
#!/bin/bash
[[ $# -ne 1 ]] && echo "Test a PUMI Spack build." && echo "Usage: $0 <branch name>" && exit 1
set -x
branch=$1
date=`date +%F-%H-%M`
pumiSpackDir=$PWD/pumiSpack_${date}
mkdir -p $pumiSpackDir
cd $pumiSpackDir
git clone -b ${branch} git@github.com:SCOREC/spack.git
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

Run the script:

```
chmod +x testSpackPumi.sh
./testSpackPumi.sh pumi####
```

5. Create a PR to Spack `develop`.
