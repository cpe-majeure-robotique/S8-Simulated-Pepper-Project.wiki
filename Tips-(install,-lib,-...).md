# VM with everything installed and configured
* [download here](https://tiny.cc/vm_rob_cpe) ( :warning: password required! Ask your teacher)
* Look at the softbankRobotics folder in /home/tp


# Python 

On the CPE computers, benefit of the right version of python with preinstalled python packages (qibullet, algorithmia, ...) by adding the folowing lines to your .bashrc file: 

```bashrc
export PATH="/softwares/INFO/Pepper/python/python-2.7.16/bin":$PATH
export PYTHONPATH=/softwares/INFO/Pepper/python/python-2.7.16/lib/python2.7/site-packages:${PYTHONPATH}
export PYTHONPATH=${PYTHONPATH}:/softwares/INFO/Pepper/pynaoqi-python2.7-2.5.5.5-linux64/lib/python2.7/site-packages
```

By doing so, you don't have to install any dependencies


# Pepper kinematics

* [Lib to manage forward and invert kinematics of the pepper robot](https://github.com/m0rph03nix/python_pepper_kinematics)

