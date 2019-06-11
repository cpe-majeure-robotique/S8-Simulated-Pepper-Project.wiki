# Welcome to the Simulated Pepper Project !

## Project environment :

The project environment is composed of:  
- [qibullet](https://github.com/ProtolabSBRE/qibullet) to simulate the pepper in a physical world. 
- [naoqi-tablet-simulator](https://gitlab.com/davidvivier/naoqi-tablet-simulator) to simulate the tablet in a web browserand perform human-robot interaction
- [webservices ObjectDetection Coco on Algorithmia](https://algorithmia.com/algorithms/deeplearning/ObjectDetectionCOCO)
- Naoqi (the pepper robot middelware)
- Option : The wrapper [naoqibulletWrapper](https://github.com/m0rph03nix/NaoqibulletWrapper) (__/!\ released the 4th of June 2019__) in order to use qibullet through a naoqi instance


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
Developping the project main topic allow you to get the mark 12/20. 
However you can add points with one or more of the following contribution:
1. Contribution to [python_pepper_kinematics](https://github.com/cpe-majeure-robotique/python_pepper_kinematics.git) __[up to 8 points]__ : Add orientation, body limits, approximate nearest available invert kinematics
2. Contribution to [qibullet](https://github.com/cpe-majeure-robotique/qibullet.git) __[up to 8 points]__ : Add bumpers and ultrasound (sonar) to the robot
3. Display the [naoqi-tablet-simulator](https://gitlab.com/davidvivier/naoqi-tablet-simulator) web page into the simulated robot tablet (with tactile) __[up to 8 points]__
4. Make a beautiful usecase __[up to 6 points]__ : Create a beautiful world, with an enhanced scenario, and an enhanced HRI
5. Replace Algoritmia by your own webservice server __[up to 5 points]__ : Use darknet/yolo with a webserver among flask/tornado/django. Your code must be in python.
6. Grasp objects with unknown position thanks to the 3D camera __[up to 5 points]__ 
7. Manipulate objects without the totem __[up to 3 points]__ 
8. Make it work on the real robot __[up to 2 points]__ 
9. Give back and introduce the projet the 11th of June __[0.5 points]__ 


## Work to give back
- A 30s video on your youtube channel
- Your code commented and nicely architectured
- A presentation support of your work (pdf/ppt/pptx)
  - Introduction with your screenshots (physical environment and HRI)
  - show your video
  - describe an algorithm (e.g. find object location)
  - explain your bonus work
  - Individual repartition (who did what and how much)
- A Readme file with:
  - Team member names
  - youtube link(s)
  - **edited the 11th of June** : github link (optional)
  - sources
  - Bonus number(s) with its/their status (e.g. draft, almost done, done)

**edited the 11th of June** :
- [Template](https://e-campus.cpe.fr/file.php/5210/TOTO_JOHN_TONY_5_8.zip)
- Presentation : 4 minutes per person + 30s video + 5mn for the questions + 5mn to give your opinion on this semester (not graded)
- [**SUBMIT YOUR WORK HERE**](https://e-campus.cpe.fr/mod/assignment/view.php?id=33917) with this format : NOM1_NOM2_NOM3_NUMERO-QUESTION-BONUS.ZIP
- If you introduce your work the **11th**, you must submit your work the 11th **before 2pm**. If you introduce your work the **12th**, you must submit your work the 12th **before 8am**

## SCHEDULE

SLOT  | ROOM | GROUP
------------- | ------------- | -------------
11th 14H00  | C223 | PATOLE, MALLENCOURT, RAMADOUR, LECONTE
11th 14H30  | C223 | -
11th 15H00   | C223 | FRANCOIS, LECOCQ, REBOULET
11th 15H30   | C223 | - 
11th 16H00   | C223 | -
11th 16H30   | C223 | GRAEFF, BERNARD, MOUSSA
11th 17H00   | C223 | BLASCO, MATHOU, BLANCHIN, FALLOURD
12th 8H30   | G102 | LABORDE, GRELLIER, LAGANIER
12th 9H00   | G102 | -
12th 9H30   | G102 | BRIAND, JANNIN, PORRET,MARTINEZ
12th 10H00   | G102 | HONEGGER, PASSEMARD, GUY
12th 10H30   | G102 | BOUQUET, JAY, ODET
12th 11H00   | G102 | TRAVERSE, PTP, CARON
12th 11H30   | G102 | NAVAS, ARROYO ?

