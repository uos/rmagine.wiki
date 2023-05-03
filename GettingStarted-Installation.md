> [<< Rmagine](GettingStarted-Rmagine) | [Home](Home) | [Integration >>](GettingStarted-Integration)
---

# Installation

The following instructions are tested on an Ubuntu 20.04 operating system.

## Dependencies

### Assimp (Open Assets Importer Library)

For loading commonly used mesh/scene formats.

```bash
user@pc:~$ sudo apt install libassimp-dev
```

## Backbones

![rmagine_backends](dat/img/rmagine_backends.png)

Rmagine provides an interface to integrate ray tracing libraries, we call backbone. All of these backbones are optional. So far we integrated Intel Embree and NVIDIA OptiX.

### Embree Backbone (optional)

We support Embree in its latest version (test v4.0.1):

```bash
user@pc:~$ git clone https://github.com/embree/embree.git
user@pc:~$ mkdir embree/build && cd embree/build
user@pc:~/embree/build$ cmake -DCMAKE_BUILD_TYPE=Release ..
user@pc:~/embree/build$ make -j`nproc`
user@pc:~/embree/build$ sudo make install
```

For older Embree versions we refer to [this](Supplementary-Embree).

#### Embree Version 3 (optional - instead of Version 4)

Follow the following steps if you want Rmagine to work with Embree 3:

```bash
user@pc:~$ git clone https://github.com/embree/embree.git --branch v3.13.5
user@pc:~$ mkdir embree/build && cd embree/build
user@pc:~/embree/build$ cmake -DCMAKE_BUILD_TYPE=Release ..
user@pc:~/embree/build$ make -j`nproc`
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

Or you can pass the arguments directly to cmake for the minimal build
```bash
cmake -DCMAKE_BUILD_TYPE=Release -DEMBREE_ISPC_SUPPORT=OFF -DEMBREE_TASKING_SYSTEM=INTERNAL -DEMBREE_TUTORIALS=OFF ..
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
