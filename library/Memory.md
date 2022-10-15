> [<< Math ](library/Math) | [Library](library) | [Simulation >>](library/Simulation)
---

## Memory

Rmagine internally uses so-called Memory objects to manage memory located on different hardware.
The location where the actual memory should be allocated can be passed as a template argument using one of the following keywords:

- `RAM` (RAM memory)
- `RAM_CUDA` (pinned CUDA host memory)
- `VRAM_CUDA` (CUDA device memory)

After allocating the memory, accessing elements is similar to using `std::vector`'s:

- access element with `[]`
- resize the memory with `resize()`
- access raw data pointer with `raw()` function

The following code samples are describing how to work with Memory objects and how to transfer Memory to other hardware.


Example CPU-only:

```cpp
#include <rmagine/types/Memory.hpp>

namespace rm = rmagine;

int main(int argc, char** argv)
{
    // allocate memory with 1000 elements
    rm::Memory<float, rm::RAM> mem(1000);

    // shrink memory
    mem.resize(100);

    // set some values
    mem[0] = 10.0;
    mem[10] = 5.0;

    return 0;
}
```

Example GPU-only:


```cpp
#include <rmagine/types/MemoryCuda.hpp>

namespace rm = rmagine;

__global__
void set_value(float* data, unsigned int id, float val)
{
    data[id] = val;
}

int main(int argc, char** argv)
{
    // allocate memory with 1000 elements on GPU
    rm::Memory<float, rm::VRAM_CUDA> mem(1000);

    // shrink memory on GPU
    mem.resize(100);

    // this would cause a segfault. since the underlying memory is not available
    // on the device this code is executed:
    // mem[0] = 10.0;
    //
    // set some values in Cuda kernels instead
    set_value<<<1,1>>>(mem.raw(), 0, 10.0);
    set_value<<<1,1>>>(mem.raw(), 10, 5.0);

    return 0;
}
```

Example CPU <-> CPU:

```cpp
#include <rmagine/types/Memory.hpp>
#include <rmagine/types/MemoryCuda.hpp>

namespace rm = rmagine;

__global__ my_kernel(float* data, unsigned int N)
{
    // ...
}

int main(int argc, char** argv)
{
    // allocate memory with 1000 float elements
    rm::Memory<float, rm::RAM> mem(1000);
    
    // set some values
    mem[0] = 10.0;
    mem[10] = 5.0;

    // copy the whole memory to GPU
    rm::Memory<float, rm::VRAM_CUDA> mem_ = mem;

    // run some kernels
    my_kernel<<<mem_.size(), 1>>>(mem_.raw(), mem_.size());

    // copy back
    mem = mem_;

    return 0;
}
```


## Writing Memory dependent Functions

With the memory objects Rmagine offers at the same time the possibility to make function calls dependent on the location of the memory.
The next example adds two vectors and creates a new one.
The actual addition should be executed on the device where the memory is currently stored on.

```cpp
rm::Memory<float, rm::RAM> vec1(1000);
rm::Memory<float, rm::RAM> vec2(1000);

// fill vec1, vec2 ...

// copy to GPU
rm::Memory<float, rm::VRAM_CUDA> vec1_ = vec1;
rm::Memory<float, rm::VRAM_CUDA> vec2_ = vec2;

// we want to achieve this:
auto vec3 = add(vec1, vec2);
auto vec3_ = add(vec1_, vec2_);

// ...
```

So we try to create a function `add(a, b)` whose code will be executed on the CPU once `a` and `b` are in RAM. However, as soon as `a` and `b` are stored on the GPU the code should be executed on the GPU as well as the function returns a GPU memory object.
This can be done as follows:

### Signatures (Header):

```cpp
rm::Memory<float, rm::RAM> add(
    const rm::Memory<float, rm::RAM>& a, 
    const rm::Memory<float, rm::RAM>& b);

rm::Memory<float, rm::VRAM_CUDA> add(
    const rm::Memory<float, rm::VRAM_CUDA>& a, 
    const rm::Memory<float, rm::VRAM_CUDA>& b);    
```

### Code CPU

```cpp
rm::Memory<float, rm::RAM> add(
    const rm::Memory<float, rm::RAM>& a, 
    const rm::Memory<float, rm::RAM>& b)
{
    rm::Memory<float, rm::RAM> c(a.size());
    for(size_t i=0; i < a.size(); i++)
    {
        c[i] = a[i] + b[i];
    }
    return c;
}
```

### Code GPU

```cpp
__global__
void add_kernel(const float* a, const float* b, float* c, unsigned int N)
{
    const unsigned int id = blockIdx.x * blockDim.x + threadIdx.x;
    if(id < N)
    {
        c[id] = a[id] + b[id];
    }
}

rm::Memory<float, rm::VRAM_CUDA> add(
    const rm::Memory<float, rm::VRAM_CUDA>& a, 
    const rm::Memory<float, rm::VRAM_CUDA>& b)
{
    rm::Memory<float, rm::VRAM_CUDA> c(a.size());
    add_kernel<<<c.size(), 1>>>(a.raw(), b.raw(), c.raw(), c.size());
    return c;
}
```

Having these functions defined allows us to very flexible chain operations:

```cpp

// Simple (as above):
auto vec3 = add(vec1, vec2);
auto vec3_ = add(vec1_, vec2_);

// Advanced
// - add two vectors on CPU and upload to GPU on return
rm::Memory<float, rm::VRAM_CUDA> vec3_ = add(vec1, vec2);
// - add two vectors on GPU and download to CPU on return
rm::Memory<float, rm::RAM> vec3 = add(vec1_, vec2_);
```

## Slicing and MemoryViews

TODO

```cpp
rm::Memory<float, RAM> mem(1000);
// MemoryView to the elements [100: 200]
auto slice = mem(100, 200);
// this sets slice[0] and mem[100] to 10
slice[0] = 10.0;
```

## Cuda Isolated Library Creation

TODO

```cpp

```

---
> [<< Math ](library/Math) | [Library](library) | [Simulation >>](library/Simulation)