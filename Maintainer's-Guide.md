## Creating a Release

0. select the new version number following https://semver.org/:

> Given a version number MAJOR.MINOR.PATCH, increment the:
>
>    - MAJOR version when you make incompatible API changes
>    - MINOR version when you add functionality in a backward compatible manner
>    - PATCH version when you make backward compatible bug fixes


1. create a github issue documenting significant release changes; review the commit log and closed issues to find them

```
This issue is to document functionality and features added to PUMI since the #.#.# release (SHA1 of prior release):

New functionality or feature support:

- <feature> (SHA1,issueNumber)
- ...

Bug Fixes:

- <feature> (SHA1,issueNumber)
- ...

Other Updates and Improvements:

- <feature> (SHA1,issueNumber)
- ...
```

2. tag the issue 'tracking version features'
3. apply the issue/PR label 'v#.#.#' to significant issues and PR that are part of the release
4. increase the pumi version # in [CMakeLists.txt](https://github.com/SCOREC/core/blob/d200cb366813695d0f18b514d8d8ecc382cb79fc/CMakeLists.txt#L9) in the `develop` branch
5. commit; include the issue # in the commit message

```
pumi version #.#.#                                                                                                                                                                                                                                                                                                           
                                                                                                                                                                                                                                                                                                                             
see issue #<###>
```

6. push
7. create the tag `git tag -a v#.#.# -m "PUMI version #.#.#"`
8. push the tag `git push origin v#.#.#`


## Updating the spack version

Updated for spack 1.0 as of 9/30/2025.

1. Clone spack and spack-packages then create a branch of spack-packages

```
git clone -b develop --depth=2 git@github.com:spack/spack.git
git clone git@github.com:spack/spack-packages.git
source spack/share/spack/setup-env.sh
spack repo set --destination $PWD/spack-packages builtin
pushd spack-packages
git checkout -b pumi#### 
git remote add scorec git@github.com:SCOREC/spack-packages.git # add scorec remote for the new branch
```

2. Run `spack edit pumi` to edit `pumi/package.py` and change both the

- version number and 
- commit hash which changes the pumi version (step 4 above)

3. Commit and push the new branch

```
git commit -am "pumi: add version #.#.#"
git push -u scorec pumi####
```

4. As of spack 0.21.0 (develop@abad16c) the following script will build and install pumi.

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
                                                                                                                                                                                                                                                                                                                             
# setup scratch space for spack                                                                                                                                                                                                                                                                                              
spackScratch=$pumiSpackDir/spack_scratch                                                                                                                                                                                                                                                                                     
mkdir -p $spackScratch                                                                                                                                                                                                                                                                                                       
export SPACK_USER_CACHE_PATH=$spackScratch                                                                                                                                                                                                                                                                                   
export SPACK_DISABLE_LOCAL_CONFIG=true #disable use of user and system config files                                                                                                                                                                                                                                          
                                                                                                                                                                                                                                                                                                                             
export SPACK_ROOT=$PWD                                                                                                                                                                                                                                                                                                       
source $SPACK_ROOT/share/spack/setup-env.sh                                                                                                                                                                                                                                                                                  
which spack # sanity check                                                                                                                                                                                                                                                                                                   
                                                                                                                                                                                                                                                                                                                             
#specify upstream                                                                                                                                                                                                                                                                                                            
(                                                                                                                                                                                                                                                                                                                            
cat <<APPEND_HEREDOC
upstreams:
  spack-instance-1:
      install_tree: /path/to/spack/package/install/dir
APPEND_HEREDOC
) >> $SPACK_ROOT/etc/spack/upstreams.yaml                                                                                                                                                                                                                                                                       
                                                                                                                                                                                                                                                                                                                             
#add compiler                                                                                                                                                                                                                                                                                                                
spack compiler add /path/to/compiler/install/dir                                                                                                                                                                                               
                                                                                                                                                                                                                                                                                                                             
spack find #sanity check that the upstream was found                                                                                                                                                                                                                                                                                                                  
spec="pumi"                                                                                                                                                                                                                                                                                                                  
spack spec -I $spec                                                                                                                                                                                                                                                                                                          
spack install --fail-fast $spec   
```

Run the script:

```
chmod +x testSpackPumi.sh
./testSpackPumi.sh pumi####
```

5. Create a PR to Spack `develop`.

6. Create a highlight slide (using the [ASCR Highlight Template 2025-FASTMath.pptx](https://github.com/user-attachments/files/20801676/ASCR.Highlight.Template.2025-FASTMath.pptx)) for releases that include significant new functionality. 

