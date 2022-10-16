![rmagine_teaser_image](dat/img/sensor_models_3d.png)

# Rmagine 

This library called Rmagine allows a robot to simulate sensor data for arbitrary range sensors directly on board via raytracing. Since robots typically only have limited computational resources, the Rmagine aims at being flexible and lightweight, while scaling well even to large environment maps. It runs on several platforms like Laptops or embedded computing boards like Nvidia Jetson by putting an unified API over the specific proprietary libraries provided by the hardware manufacturers. This work is designed to support the future development of robotic applications depending on simulation of range data that could previously not be computed in reasonable time on mobile systems.

## Wiki

[Getting Started](gettingstarted)
- [Overview](GS-Rmagine)
- [Installation](GS-Installation)
- [Integration](GS-Integration)
- [Maps](GS-Maps)
- [Sensors](GS-Sensors)
- [Simulation](GS-Simulation)
- [Problem Modelling](GS-ProblemModelling)
- [Noise](GS-Noise)

Library
- [Maps](LIB-Maps)