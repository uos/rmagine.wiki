> | [Library](library) | [Math >>](library/Math)
---

# Key Concepts

TODO

# Structure

- Math
- Types
- Util
- Map
- Simulation

## Math

Math types and functions. Math types are completely CUDA compatible.
See `rmagine/math/types.h` for all types.

## Types

Fundamental types required for simulations. Depends on math types.

## Util

Utility functions. For exaple, including `rmagine/util/prints.h` lets you print every math types via std::cout.

```cpp
#include <iostream>
#include <rmagine/math/types.h>
#include <rmagine/util/prints.h>

namespace rm = rmagine;

int main(int argc, char* argv)
{
    rm::Transform T = rm::Transform::Identity();
    std::cout << "my transformation: " << T << std::endl;
    return 0;
}
```

The Stopwatch in `rmagine/util/StopWatch.hpp` lets you easily stop the runtime of a Code section.

```cpp
#include <iostream>
#include <rmagine/util/StopWatch.hpp>

namespace rm = rmagine;

void demanding_function()
{
    // ...
}

int main(int argc, char* argv)
{
    rm::StopWatch sw;
    double el;

    sw();
    demanding_function();
    el = sw();
    std::cout << "Demanding Function took " << el << " s" << std::endl;
    
    return 0;
}

```

---
> | [Library](library) | [Math >>](library/Math)