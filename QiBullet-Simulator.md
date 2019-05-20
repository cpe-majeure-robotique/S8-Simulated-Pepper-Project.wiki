# QiBullet Simulator

## Install 

```bash
python -m pip install --user qibullet
```
or 
```bash
git clone https://github.com/ProtolabSBRE/qibullet.git
cd qibullet
python setup.py install --user
```

## Objects

Existing objects can be found at this location : 
```bash
~/.local/lib/python2.7/site-packages/pybullet-2.5.0-py2.7-linux-x86_64.egg/pybullet_data
```
Read URDF files in a text editor (with xml color syntax) and try to understand the tags : 
- link
  - visual
    - mesh
    - cylinder
  - collision
  - inertial
    - mass
    - inertia
- joint

## Doc and examples

Please refer to [the official wiki of qibullet](https://github.com/ProtolabSBRE/qibullet/wiki) and to [code examples](https://github.com/ProtolabSBRE/qibullet/tree/master/examples). Find the rest of the API in the API documentation [link in the wiki](https://github.com/ProtolabSBRE/qibullet/wiki)




