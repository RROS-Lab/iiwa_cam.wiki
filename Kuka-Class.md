
## Content  
1. [Kuka Class](#kuka-class)
1. [Kuka with MoveIt!](wiki/KukaMoveIt.md)
1. [Microservices](./wiki/KukaMicroservices.md)
1. [Dependencies](#dependencies)

## Kuka Class 
The Kuka class impelements common functions for controlling the KUKA manipulator through ROS C++

**APIs of the cam::Kuka Class:**
- [API Reference](Kuka-Class-API-Reference)

**Source File:**   
- [iiwa.hpp](https://github.com/RROS-Lab/iiwa_cam/blob/master/iiwa_cam/include/iiwa_cam/iiwa.hpp): definition and implementation of the cam::Kuka class

## Microservice List
- [MoveIt! - RViz Support Services](Microservices#moveit---rviz-support-services)
- [End Effector State Services ](Microservices#end-effector-state-services)
- [Special Services of iiwa_stack_cam](KukaMicroservices#special-services-of-iiwastackcam)
- [Services from Original iiwa_stack](Microservices#services-from-original-iiwastack)


## Dependencies
- [iiwa_stack_cam](https://github.com/RROS-Lab/iiwa_stack_cam) (need installation)
- [csv2](https://github.com/p-ranav/csv2) (included already)

