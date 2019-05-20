# Welcome to the Simulated Pepper Project !

## Project environment :

The project environment is composed of:  
- [qibullet](https://github.com/ProtolabSBRE/qibullet) to simulate the pepper in a physical world. 
- [naoqi-tablet-simulator](https://gitlab.com/davidvivier/naoqi-tablet-simulator) to simulate the tablet in a web browserand perform human-robot interaction
- Naoqi (the pepper robot middelware)
- The wrapper [naoqibulletWrapper]() in order to use qibullet through a naoqi instance


## What are you going to do ?

- Set a simulated world with at least: 
  - A Pepper robot
  - A main table with: 
    - 3 recognizable objects among the [coco dataset](http://cocodataset.org/#explore) and mounted on a totem
    - 3 known locations were to place objects (on their totem)
    - A random attribution of the objects on the 3 locations
  - 3 known and different (color, type, ...) storage locations (box, crate, shelf, table, ...)
- Create an Human-Robot interface (tablet + .top file) with the following scenario:
  - Ask (qichat and/or tablet) the robot to take an object and to place it in one of the storage location

- With a simulated Pepper Robot, you will: 
