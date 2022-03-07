> [<< Integration ](gettingstarted/Integration) | [Getting Started](gettingstarted) | [ Simulation >>](gettingstarted/Simulation)
---

# Supported Sensor Models

Rmagine supports several mathematical models of commonly used depth sensors as Spherical, Pinhole or even fully customizable O1Dn and OnDn models.
The following image shows how the results could look like using these different models.

![sensor_models_3d](../dat/img/sensor_models_3d.png) 
![sensor_models_ortho](../dat/img/sensor_models_ortho.png)

The next instructions show how to initialize each model individually.

## Spherical

```c++
struct SphericalModel
{
    DiscreteInterval phi;
    DiscreteInterval theta;
    Interval range;
};
```

Example:

```c++
SphericalModel model;
// TODO
```

## Pinhole

```c++
struct PinholeModel
{
    uint32_t width;
    uint32_t height;

    Interval range;

    float f[2]; // focal lengths fx, fy
    float c[2]; // centroid cx, cy
};
```

## O1Dn

```c++
struct O1DnModel
{
    uint32_t width;
    uint32_t height;

    // maximum and minimum allowed range
    Interval range;

    // i-th ray = orig, dirs[i]
    Vector orig; // One origin
    Memory<Vector> dirs; // N directions
};
```

## OnDn

```c++
struct OnDnModel
{
    uint32_t width;
    uint32_t height;

    Interval range;

    // i-th ray = origs[i], dirs[i]
    Memory<Vector> origs; // N origins
    Memory<Vector> dirs; // N directions
};
```
---
> [<< Integration ](gettingstarted/Integration) | [Getting Started](gettingstarted) | [ Simulation >>](gettingstarted/Simulation)