## Creating a Release
1. increase cmake version # in [CMakeLists.txt](https://github.com/SCOREC/core/blob/d200cb366813695d0f18b514d8d8ecc382cb79fc/CMakeLists.txt#L9) the `develop` branch
2. create a github issue documenting significant release changes and updates
```
This issue is to document functionality and features added to PUMI since the #.#.# release (SHA1):
    <feature> (SHA1,issueNumber)
    <otherfeature> (SHA1,issueNumber)
```
3. push to github and include the issue # in the commit message
4. merge develop to master
5. create tag
```
git checkout master
git tag -a v#.#.# -m "PUMI version #.#.#"
git push origin v#.#.#
```