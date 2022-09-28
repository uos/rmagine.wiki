> [<< Sensors](Sensors) | [Home](Home) | [Problem Modelling >>](ProblemModelling)
---

# Simulation

![simulation_attributes](dat/img/simulation_attributes.png)

## Attributes

| Attribute | Type   | Stride | Description |
|-----------|--------|--------|-------------|
| Hits      | uint8  |   1    | If the a face was intersected (1) or not (0) |
| Ranges    | float  |   1    | Distance from ray origin along the direction to the first intersection |
| Points    | float  |   3    | Cartesian Coordinates of the Intersection (x,y,z) |
| Normals   | float  |   3    | Normal (nx, ny, nz) of intersected face |
| FaceIds   | uint32 |   1    | The id of the face that was intersected |
| ObjectIds | uint32 |   1    | The id of the object that was intersected |
| GeomIds   | uint32 |   1    | The id of the geometry that was intersected |


## Handle Results



## Example

```c++
// Map
#include <rmagine/map/EmbreeMap.hpp>
// Range sensor Simulation
#include <rmagine/simulation/SphereSimulatorEmbree.hpp>
// Attributes
#include <rmagine/simulation/SimulationResults.hpp>


using namespace rmagine;

...

SphereSimulatorEmbree sim;
// TODO: load and set map

SphericalModel model;
// TODO: fill model
sim.setModel(model);

// 100 Transformations between base and map. e.g. the poses of the robot
Memory<Transform, RAM> Tbm(100); 

// TODO: fill poses

// add your desired attributes at intersection here
// - optimizes the code at compile time
using ResultT = Bundle<
    Hits<RAM>, 
    Ranges<RAM> 
>;

ResultT result = sim.simulate<ResultT>(Tbm);
// result.hits, result.ranges contain the resulting attribute buffers
std::cout << "printing the first ray's range: " << result.ranges[0] << std::endl;


// or slice the results for the scan of pose 5
auto ranges5 = result.ranges(5 * model.size(), 6 * model.size());
std::cout << "printing the first ray's range of the fifth scan: " << ranges5[0] << std::endl;
// slicing and other useful operations will be described at another Wiki page.
```

---
> [<< Sensors](Sensors) | [Home](Home) | [Problem Modelling >>](ProblemModelling)