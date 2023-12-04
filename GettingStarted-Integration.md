
> [<< Installation ](GettingStarted-Installation) | [Home](Home) | [ Maps >>](GettingStarted-Maps)
---

# Integration

How to use and integrate Rmagine into your own project.

## CPU (Embree)

### In Code

```cpp
#include <rmagine/map/EmbreeMap.hpp>
#include <rmagine/simulation/SphereSimulatorEmbree.hpp>

namespace rm = rmagine;

int main(int argc, char** argv)
{
    std::string filename = "path/to/mesh/file";
    rm::EmbreeMapPtr map = rm::import_embree_map(filename);

    rm::SphereSimulatorEmbree sim;
    sim.setMap(map);

    // go on (see workflow section)

    return 0;
}

```

### CMake

Add to your CMakeFile:

```cmake
find_package(rmagine COMPONENTS core embree)

add_executable(my_rmagine_app src/my_rmagine_app.cpp)
target_link_libraries(my_rmagine_app
    rmagine::embree
)
```

## GPU (OptiX)

### In Code

```cpp
#include <rmagine/map/OptixMap.hpp>
#include <rmagine/simulation/SphereSimulatorOptix.hpp>

namespace rm = rmagine;

int main(int argc, char** argv)
{
    std::string filename = "path/to/mesh/file";
    rm::OptixMapPtr map = rm::import_optix_map(filename);

    rm::SphereSimulatorOptix sim;
    sim.setMap(map);

    // go on (see workflow section)

    return 0;
}

```

### CMake

Add to your CMakeFile:

```cmake
find_package(rmagine COMPONENTS core cuda optix)

add_executable(my_rmagine_app src/my_rmagine_app.cpp)
target_link_libraries(my_rmagine_app
    rmagine::optix
)
```

---
> [<< Installation ](GettingStarted-Installation) | [Home](Home) | [ Maps >>](GettingStarted-Maps)