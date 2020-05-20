# Welcome to the Simulated Pepper Project !

## Project environment :

The project environment is composed of:  
- [qibullet](https://github.com/ProtolabSBRE/qibullet) to simulate the pepper in a physical world. 
- [naoqi-tablet-simulator](https://gitlab.com/davidvivier/naoqi-tablet-simulator) to simulate the tablet in a web browserand perform human-robot interaction
- [webservices ObjectDetection Coco on Algorithmia](https://algorithmia.com/algorithms/deeplearning/ObjectDetectionCOCO)
- Naoqi (the pepper robot middelware)
- Option : The wrapper [naoqibulletWrapper](https://github.com/m0rph03nix/NaoqibulletWrapper) in order to use qibullet through a naoqi instance ( :warning: Experimental )


## Project main topic ( What you are going to do )

- Set a simulated world with at least: 
  - A Pepper robot
  - A main table (known position) with: 
    - 3 recognizable objects among the [coco dataset](http://cocodataset.org/#explore) and mounted on a totem
    - 3 known locations were to place objects (on their totem)
    - A random attribution of the objects on the 3 locations
  - 3 known and different (color, type, ...) storage locations (box, crate, shelf, table, ...)

- Create an Human-Robot interface (tablet + .top file) with the following scenario:
  - Ask (qichat and/or tablet) the robot to take an object and to place it in one of the storage location

- With a simulated Pepper Robot, you will: 
  - Move in front of the main table (open loop)
  - Take a picture of the objects
  - Send the picture to [the coco service of Algorithmia](https://algorithmia.com/algorithms/deeplearning/ObjectDetectionCOCO) and get back the category and the location of each object 
  - Deduce which object is in which location
  - Grab (you can use [python_pepper_kinematics](https://github.com/cpe-majeure-robotique/python_pepper_kinematics.git)) the object (by the totem) asked by the user
  - Move to the storage location asked by the user
  - Release the object in/on the storage location

## Assessment and Bonus
Developping the project main topic allow you to get the mark **9 / 20**.  
However you can add points with one or more of the following contribution:

1. Contribution to [python_pepper_kinematics](https://github.com/cpe-majeure-robotique/python_pepper_kinematics.git) __[up to 9 points]__ : Add orientation, body limits, approximate nearest available invert kinematics  
     
2. Contribution to [qibullet](https://github.com/cpe-majeure-robotique/qibullet.git) __[up to 9 points]__ : Add bumpers and ultrasound (sonar) to the robot
   
3. Display the [naoqi-tablet-simulator](https://gitlab.com/davidvivier/naoqi-tablet-simulator) web page into the simulated robot tablet (with tactile) __[up to 8 points]__

4. Contribute to [naoqibulletWrapper](https://github.com/m0rph03nix/NaoqibulletWrapper) __[up to 7 points]__ : Add every features needed for the project (lasers, camera, posture, dialog voice interface)

5. Grasp objects with unknown position thanks to the 3D camera __[up to 5 points]__

5. Add voice recognition so that users can either click on tablet or use voice orders for each step of the scenario  __[up to 4 points]__

7. Contribution to [qibullet](https://github.com/cpe-majeure-robotique/qibullet.git) __[up to 2 points]__ : Add voice synthesis

8. Make a beautiful usecase __[up to 2 points]__ : Create a beautiful world, with an enhanced scenario, and an enhanced HRI
   
9. Replace Algoritmia by your own webservice server __[up to 2 points]__ : Use darknet/yolo with a webserver among flask/tornado/django. Your code must be in python.
   
   
10. Manipulate objects without the totem __[up to 3 points]__ 
   
11.  ~~Make it work on the real robot __[up to 2 points]__~~ 
    

**To get your credit, you MUST make at least 1 commit per person (not per group) per project slot (every 4 hours)**

## Work to give back
- A 30s video on your youtube channel
- On your GitLab repository
  - Your code commented and nicely architectured
  - A Readme file with (markdown format):
    - Team member names
    - youtube link(s)
    - github links with your contribution on forked projects (bonus 1, 2, 3, 4 & 7 only )
    - sources
    - Bonus number(s) with its/their status (e.g. draft, almost done, done)
  - A presentation support of your work (pdf/ppt/pptx)
    - Introduction with your screenshots (physical environment and HRI)
    - show your video
    - describe an algorithm (e.g. find object location)
    - explain your bonus work
    - Individual repartition (who did what and how much) 
  - Tag your last commit with the label "final" (don't know how to tag ? [click here](https://docs.gitlab.com/ee/university/training/topics/tags.html))
  - For bonus 1, 2, 3, 4, 7 : [Follow this](https://akrabat.com/the-beginners-guide-to-contributing-to-a-github-project/) to contribute to github projects



<!--- - [Template](https://e-campus.cpe.fr/file.php/5210/TOTO_JOHN_TONY_5_8.zip) -->
- Presentation : 7 minutes per person + 30s to 1'30s video + 5mn for the questions + 5mn to give your opinion on this semester (last topic not graded)


<!---
## SCHEDULE

SLOT  | ROOM | GROUP
------------- | ------------- | -------------
- |- | -
-->

