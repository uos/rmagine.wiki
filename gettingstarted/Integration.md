
> [<< Installation ](gettingstarted/Installation) | [Getting Started](gettingstarted) | [ Maps >>](gettingstarted/Maps)
---

# Integration

How to use and integrate Rmagine into your own project.

## In Code

```cpp
#include <rmagine/map/EmbreeMap.hpp>
#include <rmagine/simulation/SphereSimulatorEmbree.hpp>

using namespace rmagine;

int main(int argc, char** argv)
{
    std::string filename = "path/to/mesh/file";
    EmbreeMapPtr map = importEmbreeMap(filename);

    SphereSimulatorEmbree sim;
    sim.setMap(map);

    // go on (see workflow section)

    return 0;
}

```

## CMake

Add to your CMakeFile:

```cmake
find_package(rmagine REQUIRED)
include_directories(${rmagine_INCLUDE_DIRS})

add_executable(my_rmagine_app src/my_rmagine_app.cpp)
target_link_libraries(my_rmagine_app
    ${rmagine_LIBRARIES}
)
```

---
> [<< Installation ](gettingstarted/Installation) | [Getting Started](gettingstarted) | [ Maps >>](gettingstarted/Maps)