Much of this was project-specific notes on system configuration on our robot. However, the general steps that we took should apply to most projects. Some of the things we did were:

* Set up our own router in the lab, and set a static IP and hostname for each of the robots
* Use terminator (easy multi-terminal)
* Set up bash scripts for common commands (ex. catkin_make, updating system clock, ROS master stuff). Some examples of this are in loco/bash in our code. 
* udev rules for all of our sensors

**Connecting to Jetson**

ifconfig to find wlan2 ip of odroid -> _ssh ubuntu@[IP]_ or _ssh ubuntu@tegra-ubuntu_ on local machine -> pw=ubuntu

Or hostname -I (that’s a capital i)

ssh [stuff] -X to use GUI applications like gedit on Jetson

scp odroid@[ip]:[path to file] [local path and name]

http://wiki.ros.org/ROS/NetworkSetup

**Qt Creator**

Qt Creator is an IDE. You can set it up with your catkin workspace by following the directions here: http://myzharbot.robot-home.it/blog/software/myzharbot-ros/qtcreator-ros/

_Helpful links_

* https://help.ubuntu.com/community/Beginners/BashScripting
* http://www.uccs.edu/~ahitchco/grep/
* http://www.panix.com/~elflord/unix/grep.html
* https://help.ubuntu.com/lts/serverguide/network-configuration.html
* http://manpages.ubuntu.com/manpages/trusty/man1/nmcli.1.html
* http://ryanstutorials.net/linuxtutorial/grep.php

**Terminator keyboard shortcuts**

Documentation: https://wiki.archlinux.org/index.php/Terminator 
* Ctrl+shift+o, ctrl+shift+e to split window into panes
* Ctrl+shift+w to close pane
* Ctrl+tab to switch panes

**Jetson** 

Read jetsonhacks.com for lots of info
* Formatting SD card: http://www.jetsonhacks.com/2015/02/07/format-sd-card-ext4-nvidia-jetson-tk1/ 
* They used this SD card: https://www.amazon.com/gp/product/B00AFTV3FC/ref=as_li_qf_sp_asin_il_tl?ie=UTF8&camp=1789&creative=9325&creativeASIN=B00AFTV3FC&linkCode=as2&tag=jetsonhacks-20&linkId=NUAGED2WHHHC4HPM 

**Checking/Changing file ownership and permissions (try this if getting permission denied errors when trying to git pull or execute stuff)**

* Do a ls -l in the parent directory to list all files/folders with their permissions and ownerships:
![](https://kazuotani14.github.io/images/mrsd_teamd_wiki/vpn_step1.png)
* Notice that some folders are owned by root, and are in the root group rather than ubuntu, which will cause problems while doing stuff without superuser.
* Next, first change the file ownership by doing a sudo chown -r ubuntu:ubuntu imu_odom slam_gmapping slam_karto utilities (in other cases replace the usernames/folder names accordingly) (-r applies change recursively into folders within folders)
* In this case, the file permissions seem to be correct, if still having issues, try doing a sudo chmod 6755 -r  imu_odom slam_gmapping slam_karto utilities  (in other cases replace the usernames/folder names accordingly) (-r applies change recursively into folders within folders)
* Do a ls -l again to verify that the file ownership/permissions have changed.
![](https://kazuotani14.github.io/images/mrsd_teamd_wiki/vpn_step1.png)
* Try whatever you were trying to do again.

**Miscellaneous**  

* gedit [filename]& to open gedit window that’s not tied to current terminal 
* df -h to check remaining disk space 
* ls -sh to check file size (-s is file size, -h is human readable)
* find . -name myFile.txt to find files in directory
* cp  -a  /source/.  /dest/  to copy folders http://askubuntu.com/questions/86822/how-can-i-copy-the-contents-of-a-folder-to-another-folder-in-a-different-directo 
* Or cp -R source dest  (R is for recursive)
* sudo shutdown -P now to shutdown  
* Swap file creation: https://www.digitalocean.com/community/tutorials/how-to-add-swap-on-ubuntu-14-04 
* diff [file or directory1] [file or directory2] to compare files/folders
     * -r to compare recursively
     * Meld is a GUI for this: http://meldmerge.org/

**udev rules**
Follow instructions laid out here:
https://www.clearpathrobotics.com/2015/01/udev/

--------
**Passwords**
* Odroid: odroid 
* Jetson TK1: ubuntu 
* Jetson TX1: ubuntu

Router website: 192.168.1.1
Password: loco_car

**Hostnames** (bound to change)
* Jetson TK1: tegra-ubuntu
* Jetson TX1: tx1
* Odroid: loco-odroid

**udev** 
Currently we have the following mappings:
imu -> /dev/imu
vesc -> /dev/vesc
USB hokuyo lidar -> /dev/hokuyo
teensy -> /dev/teensy

**Wifi settings on odroid, if it doesn’t connect on boot**
![](https://kazuotani14.github.io/images/mrsd_teamd_wiki/odroid_wifi.png)

**Bash scripts**

Utility scripts are currently in loco/scripts. To set them up:

1. In loco/scripts, "chmod +x [script name]" to make them executable.
2. Add "export PATH=$PATH:~/ros_ws/src/loco/scripts/bash_scripts" to bottom of _~/.bashrc_. Make sure to replace "/ros_ws" with whatever the path of your workspace is. 
3. Open a new terminal or "source ~/.bashrc"
4. Type in command (ex. "cmk"). Note - use ". rosip" or "source rosip" for setting ROS Master 
Current set of scripts:

* rosip : set ROS_MASTER_URI and ROS_IP
* cmk : invokes catkin_make in workspace root (arguments optional, check file for instructions)