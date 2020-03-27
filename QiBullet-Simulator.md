# QiBullet Simulator

## Install qibullet

qibullet 1.0.12 is already installed

qibullet doesn't work in the project setting above `version 1.3.0`

If you want to (re)install a specific version, follow this example :
```bash
python -m pip install --user qibullet==1.3.0
```
or 
```bash
git clone https://github.com/ProtolabSBRE/qibullet.git
cd qibullet
git checkout tags/1.3.0 -b cpe # Creates a branch 'cpe' with the content of the tag 1.3.0
python setup.py install --user
```

## Doc and examples

Please refer to [the official wiki of qibullet](https://github.com/ProtolabSBRE/qibullet/wiki) and to [code examples](https://github.com/ProtolabSBRE/qibullet/tree/master/examples). Find the rest of the API in the API documentation [link in the wiki](https://github.com/ProtolabSBRE/qibullet/wiki)


## Objects in the simulator

### Existing objects

Existing objects can be found at this location: 
<!--->
```bash
/softwares/INFO/Pepper/python/python-2.7.16/lib/python2.7/site-packages/pybullet_data
```
or (if you installed qibullet in your user session):
-->
```bash
~/.local/lib/python2.7/site-packages/pybullet-2.5.0-py2.7-linux-x86_64.egg/pybullet_data # change version numbers if needed ...
```

### Understand URDF files

Read [totem_duck.urdf](https://github.com/cpe-majeure-robotique/S8-Simulated-Pepper-Project/tree/master/urdf) in a text editor (with xml color syntax) and try to understand the tags : 
- link
  - visual
    - mesh
    - cylinder
  - collision
  - inertial
    - mass
    - inertia
- joint

### Create/Add a new object
- If you build an object made of simple shapes, just use the URDF descirption in a new URDF file
- You can also call a mesh file (DAE, OBJ, STL) with the URDF mesh tag.
  - You can find such files on different websites like [free3d](https://free3d.com/)
- You can access those file by giving their path to the __pybullet__ method ```setAdditionalSearchPath()```


### Manage collision with mesh files
If you use a mesh file for an object, you will need in some case (e.g: object to grasp, containers) to generate another mesh (convex decomposition) for the collision. [Check here to understand](https://github.com/kmammou/v-hacd#why-do-we-need-approximate-convex-decomposition).
To do so, go in the [tools/OBJ Convex Hull Decomposition](https://github.com/cpe-majeure-robotique/S8-Simulated-Pepper-Project/tree/master/tools/OBJ%20Convex%20Hull%20Decomposition) folder in your terminal an write this:
```bash
./vHACD_to_OBJ.sh input_file.obj output_file.obj
```
For more information check the README

:warning: If you see in the log the following statement
```bash
Error: Object does not have geometry data
```
please follow those steps:
- import tmp.wrl (same path than vHACD_to_OBJ.sh) in Blender
- in Blender, export it in obj file

