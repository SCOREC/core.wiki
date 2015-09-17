An embarrassingly parallel part surface extraction script using a MPI enabled build of ```pvpython``` follows.  Download [extractSurface.py](https://gist.github.com/cwsmith/72343a4038f9c0918607) and run it with the command:

```
mpirun -np numProcesses pvpython ./extractSurface.py /path/to/input/dir/someMesh.pvtu /path/to/output/dir
```
Assuming all goes well a ```pvtp``` file and sub-directories containing ```vtp``` files will be created in the ```/path/to/output/dir``` directory.  **It is critical that pvpython have MPI support.**  [See the CCI wiki for info on the ParaView install.](https://secure.cci.rpi.edu/wiki/index.php/ParaView)

Follow the [CCI wiki instructions](https://secure.cci.rpi.edu/wiki/index.php/ParaView) to visualize the ```*vtp``` files in Parallel on the CCI.
