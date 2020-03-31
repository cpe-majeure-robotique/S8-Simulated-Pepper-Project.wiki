# Install

## Virtual Machine
Download the Virtual Machine :
* [download here](http://tiny.cc/vm_rob_cpe_pepper)<!---https://drive.google.com/file/d/1gVJgsYT1YJLiwjfwpOBXCqqvt9uvybYS/view-->
* :warning: password required to enter session! Password given on eCampus / Slack
* Look at the softbankRobotics folder in /home/tp

# Fit your VM performances to your computer
Change RAM, CPU and graphic acceleration in the VM settings with "max of green" for each slidebar (usualy half of your computer ressources)

# Enhance your VM capabilities (copy/paste, shared folder, ...)
To work in better conditions, install VBoxGuestAdditions. It's up to you to do it because it depends on your own VBox version. It worth installing it, for not being able to copy/paste between host and guest system is such a pain in the neck !
- Check your virtual Box version (e.g. mine is 6.0.14)
- Inside your VM, get VBoxGuestAdditions_6.0.14.iso on internet. Of course replace 6.0.14 by your own VirtualBox version number !
- Now create a path for the mounted iso file :
```bash
sudo mkdir /media/iso
```
- Mount it:
```bash
sudo mount /path/to/VBoxGuestAdditions_x.y.z.iso /media/iso -o loop #change file path and name
```
- Install additionnal tools:
```bash
cd /media/iso
sudo ./VBoxLinuxAdditions.run
```
- In the "Shared Folders" (Dossiers Partagés) menu, add the folders of your choice and mount them in /media/WhateverYouWant
- Reboot your VM 
- Allow your session "tp" to access shared folders of your host system. Run in the VM : 
```bash
sudo usermod -aG vboxsf tp
```

- Reboot VM and enjoy :)


# Edit your code

The default text editor of Xubuntu is MousePad. There is no Visual Studio Code installed...  
You can either install the editor of your choice... or you can use an editor of your host system and share the project folder between host and guest system.