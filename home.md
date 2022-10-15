
![rmagine_teaser_image](./dat/img/sensor_models_3d.png)

# Rmagine 

This library called Rmagine allows a robot to simulate sensor data for arbitrary range sensors directly on board via raytracing. Since robots typically only have limited computational resources, the Rmagine aims at being flexible and lightweight, while scaling well even to large environment maps. It runs on several platforms like Laptops or embedded computing boards like Nvidia Jetson by putting an unified API over the specific proprietary libraries provided by the hardware manufacturers. This work is designed to support the future development of robotic applications depending on simulation of range data that could previously not be computed in reasonable time on mobile systems.

## Wiki

[Getting Started](gettingstarted)

- [Overview](gettingstarted/Rmagine)
- [Installation](gettingstarted/Installation)
- [Integration](gettingstarted/Integration)
- [Maps](gettingstarted/Maps)
- [Sensors](gettingstarted/Sensors)
- [Simulation](gettingstarted/Simulation)
- [Problem Modelling](gettingstarted/ProblemModelling)
- [Noise](gettingstarted/Noise)


[Library](library)
- [Concepts](library/Concepts)
- [Math](library/Math)
- [Memory](library/Memory)
- [Maps](library/Maps)
- [Simulation](library/Simulation)
- [Post Processing](library/PostProcessing)

[Supplementary](supplementary)
- [Blender](supplementary/Blender)