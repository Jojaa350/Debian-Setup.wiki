# Welcome to the Debian-Setup wiki!

Debian-Setup is primarily designed to allow myself to be able to clone a setup script anywhere where I have access to the internet. Therefore, this project is public primarily to allow myself to clone this repository easily.

With that said, I publish this project under the GNU GPL-3.0-or-later. So feel free to fork and customize if you like this project as a baseline. (Although I'm not sure if anyone would really want to do this - but hey, it's the GPL. Here you are.)

## Overview over the most important files:
```
Debian-Setup
├─ fs (all files to copy, located in their final positions starting from /)
├─ packages (all about the packages to install)
│  └─ configure.bash (script to choose which packages to install)
└─ setup.sh (the main install script)
```