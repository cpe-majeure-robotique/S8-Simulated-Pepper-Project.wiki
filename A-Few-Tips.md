# A few tips

## VM virtual env 
A virtual environnement is already set up in the softbankRobotics directory. To activate it run :
``` bash 
source ~/softbankRobotics/venv/bin/activate
```
Use it to install python packages without messing up the VM. You can remove it or create another one.


## Robot

### Forward/Reverse kinematics
You will soon have a whole module on this topic...  
But for now, with a few words:
- Forward Kinematics : Move arm with joint values as input 
  - e.g. move joints to theta1=20°, theta2=31°, theta3=21°, theta4=23°, theta5=29°
  
- Inverse Kinematics : Move arm with effector (gripper, fingers, ...) cartesian coordinates as input 
  - e.g. move your gripper to x=0.5m, y=1.2m, z=0.3m
  
With a few more words [on mathworks website](https://www.mathworks.com/discovery/inverse-kinematics.html)  
Link of a [library for invert kinematic for Pepper in python](https://github.com/cpe-majeure-robotique/python_pepper_kinematics)

## Pybullet World

### Add object with euler orientation and scale
```python
    pybullet.loadURDF(
        "table/table.urdf",
        basePosition=[1.7, 0, 0],
        baseOrientation=pybullet.getQuaternionFromEuler([0, 0, 3.14/2]),
        globalScaling=0.5,
        physicsClientId=client)
```


### CPU economy
Remove shadows in the pybullet simulator : 
```python
    client = simulation_manager.launchSimulation(gui=True)

    pybullet.configureDebugVisualizer(
        pybullet.COV_ENABLE_SHADOWS,
        0,
        physicsClientId=client)
```

## Algorithmia
Create an account on [algorithmia](https://algorithmia.com/), create an api-key. Read quickstart docs

Code example :  

```python
text_file = "data://fabrice/images_directory/IMG_tmp.png"
client = Algorithmia.client(apiKey)

client.file(text_file).putFile("/tmp/tmp_input.png")

input = {
    "image": "data://fabrice/images_directory/IMG_tmp.png",
    "output": "data://.algo/deeplearning/ObjectDetectionCOCO/temp/duck_tmp.png",
    "min_score": 0.05,
    "model": "ssd_mobilenet_v1"
}

algo = client.algo('deeplearning/ObjectDetectionCOCO/0.2.1')
algo.set_options(timeout=300) # optional
print(algo.pipe(input).result)
localfile=client.file("data://.algo/deeplearning/ObjectDetectionCOCO/temp/duck_tmp.png").getFile()
```