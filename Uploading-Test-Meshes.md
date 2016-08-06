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
  Expect the following output, it is normal
  ```
  Pseudo-terminal will not be allocated because stdin is not a terminal.
  ```
4. Email **ibaned** so he can update the nightly directory