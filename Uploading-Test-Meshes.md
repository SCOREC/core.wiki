1. Contact **cwsmith** for permission
2. Add the following to your `~/.ssh/config` file:
```
Host uploadPumiTarball
  IdentityFile /users/dibanez/.ssh/id_rsa
  HostName avatar
  User cwsmith
  ForwardX11 no
```
3. Assuming your tarball is called `new_meshes.tar.gz`, run:
```
cat new_meshes.tar.gz | ssh uploadPumiTarball
```
4. Email **ibaned** so he can update the nightly directory