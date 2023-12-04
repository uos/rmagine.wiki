> [<< Rmagine](GettingStarted-Rmagine) | [Home](Home) | [Integration >>](GettingStarted-Integration)
---

# Installation

The following instructions are tested on an Ubuntu 20.04 operating system.

## Dependencies

Assimp (Open Assets Importer Library)
```bash
user@pc:~$ sudo apt install libassimp-dev
```

### Embree Backbone

Clone latest Embree **3** version from github. 

```bash
user@pc:~/embree$ mkdir build
user@pc:~/embree$ cd build
user@pc:~/embree/build$ cmake -DCMAKE_BUILD_TYPE=Release ..
user@pc:~/embree/build$ make
user@pc:~/embree/build$ sudo make install
```

During the `cmake`-process errors could occur. The following flags could fix it. You can edit them by calling `ccmake .` in build directory.

```bash
# The Intel Implicit SPMD Program Compiler is not necessarily needed 
EMBREE_ISPC_SUPPORT=OFF
# Tasking system: TBB/Internal. You can choose INTERNAL if TBB is not installed
EMBREE_TASKING_SYSTEM=INTERNAL 
# Tutials are not needed for library compilation
EMBREE_TUTORIALS=OFF
```

### OptiX Backbone

Rmagine supports NVIDIA OptiX versions of 7.2 or newer.
The OptiX-Library is installed via the GPU driver.
The OptiX-Headers can be downloaded [here](https://developer.nvidia.com/designworks/optix/download).
The Headers require a specific GPU driver and CUDA version to be installed on your system:

| OptiX Version | Minimum Driver Version |
|---------------|------------------------|
|     7.2       |  456.71                |
|     7.3       |  465.84                |
|     7.4       |  495.89                |
|     7.5       |  495.89 (untested)     |
|     7.6       |  520.00 (untested)     |
|     7.7       |  530.41                |


## Compilation

Download the Rmagine repository. 

```bash
user@pc:~/rmagine$ mkdir build
user@pc:~/rmagine$ cd build
user@pc:~/rmagine/build$ cmake ..
user@pc:~/rmagine/build$ make
```

The path to OptiX-Headers should be specified with the CMake-Variable `OptiX_INCLUDE_DIR`. This can be done using ccmake, for example.

### Bash Variable (Alternative)

Alternatively, cmake checks for the environment variable `OPTIX_INCLUDE_DIR` to exist. After downloading the OptiX-SDK you can add the following command to your `.bashrc`:

```bash
export OPTIX_INCLUDE_DIR=~/.../NVIDIA-OptiX-SDK-7.4.0-linux64-x86_64/include
```

After adding this path, the project should compile without changing the cmake flags.

### Optional: Check Compilation 

You can check if everything went wrong by running the benchmark that was build besides the library:

```bash
user@pc:~/rmagine/build$ ./bin/rmagine_benchmark ../dat/sphere.ply cpu
...
[ 100% - velos/s: 6261.9, mean: 6244.84] 
Result: 6244.84 velos/s
```

or if the OptiX support was successfully build:

```bash
user@pc:~/rmagine/build$ ./bin/rmagine_benchmark ../dat/sphere.ply gpu
...
[ 100% - velos/s: 383094, mean: 383457, rays/s: 5.52178e+09] 
Result: 383457 velos/s
```

## Installation

After compilation do

```bash
user@pc:~/rmagine/build$ sudo make install
```

### Optional: Check Installation

You can check if everything went wrong by running the benchmark that was build besides the library:

```bash
user@pc:~$ rmagine_benchmark rmagine/dat/sphere.ply cpu
...
[ 100% - velos/s: 6261.9, mean: 6244.84] 
Result: 6244.84 velos/s
```

or if the OptiX support was successfully build:

```bash
user@pc:~$ rmagine_benchmark rmagine/dat/sphere.ply gpu
...
[ 100% - velos/s: 383094, mean: 383457, rays/s: 5.52178e+09] 
Result: 383457 velos/s
```

## Uninstall Rmagine

```bash
user@pc:~/rmagine/build$ sudo make uninstall
```


---
> [<< Rmagine](GettingStarted-Rmagine) | [Home](Home) | [Integration >>](GettingStarted-Integration)
