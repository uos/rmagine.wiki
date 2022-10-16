> [<< Memory ](library/Memory) | [Library](library) | [Simulation >>](library/Simulation)
---

## Rmagine Scene Graph

Rmagine provides datatypes for scene graphs.
They are seperated into Embree and OptiX scene graphs to store a Scene Graph either on CPU or on GPU.
Both of these Scene Graphs have a very similar interface but are slightly different.
Thus are real shared interface is not implemented yet.
In Rmagine, a scene graph holds Geometries, Instances and Scenes.


### Geometry

A geometry is an abstract description of a physical object.
Implemented Geometries are:

| Concept | Embree       | OptiX     |
|---------|--------------|-----------|
| Mesh    | EmbreeMesh   | OptixMesh |
| Points  | EmbreePoints | -         |

We also implemented some shortcut meshes that are used in later examples.
They are located in the files `rmagine/map/embree/embree_shapes.h` and `rmagine/map/optix/optix_shapes.h`.

| ShortCut Mesh | Embree           | OptiX           |
|---------------|------------------|-----------------|
| Sphere        | `EmbreeSphere`   | `OptixSphere`   |
| Cube          | `EmbreeCube`     | `OptixCube`     |
| Plane         | `EmbreePlane`    | `OptixPlane`    |
| Cylinder      | `EmbreeCylinder` | `OptixCylinder` |

### Scene

A scene is a set of geometries or a set of instances, each of which is assigned a position, an orientation, and a scale.

### Instance

An instance instantiates a given scene or geometry at a certain pose.
Thus things can be instantiated without duplicating their memory.
A classic example for that is 3D asteroids where the same asteroid geometry has to be spawned several times.
Using different geometries would then bring the GPU memory to its limits.
Instead, Instantiating one geometry several times leads to a more memory friendly way of solving this problem.
In robotics one can think of a known geometry as a class, e.g. a chair.
This chair can be placed several times in the map by instantiating it.

## Scene Graph Embree


```cpp
#include <rmagine/map/embree/EmbreeScene.hpp>
#include <rmagine/map/embree/EmbreeInstance.hpp>
// shortcut meshes
#include <rmagine/map/embree/embree_shapes.h>

namespace rm = rmagine;


// create a sphere
rm::EmbreeMeshPtr sphere = std::make_shared<rm::EmbreeSphere>(1.0);

// create a scene and add sphere to it
rm::EmbreeScenePtr scene = std::make_shared<rm::EmbreeScene>();
scene->add(sphere);




rm::GeometryPtr geom2 = std::make_shared<rm::EmbreeSphere>();




```


## Scene Graph OptiX

TODO

---
> [<< Memory ](library/Memory) | [Library](library) | [Simulation >>](library/Simulation)