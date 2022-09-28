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
SphereSimulatorEmbree sim;
// TODO: set map
// TODO: set model

// 100 Transformations between base and map. e.g. the poses of the robot
Memory<Transform, RAM> Tbm(100); 

// TODO: fill poses

// add your desired attributes at intersection here
using ResultT = Bundle<
    Hits<RAM>, 
    Ranges<RAM> 
>;

ResultT result = sim.simulate<ResultT>(poses);
// result.hits, result.ranges contain the resulting attribute buffers
std::cout << "printing the first ray's range: " << result.ranges[0] << std::endl; 
```

---
> [<< Sensors](Sensors) | [Home](Home) | [Problem Modelling >>](ProblemModelling)