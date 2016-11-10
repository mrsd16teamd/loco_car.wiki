**Passwords**
* Odroid: odroid 
* Jetson: ubuntu 

**Hostnames** (bound to change)
* Jetson: tegra-ubuntu

**Connecting to Jetson**

ifconfig to find wlan2 ip of odroid -> _ssh ubuntu@[IP]_ or _ssh ubuntu@tegra-ubuntu_ on local machine -> pw=ubuntu

Or hostname -I (that’s a capital i)

ssh [stuff] -X to use GUI applications like gedit on Jetson

scp odroid@[ip]:[path to file] [local path and name]

http://wiki.ros.org/ROS/NetworkSetup


**Terminator keyboard shortcuts**

Documentation: https://wiki.archlinux.org/index.php/Terminator 
* Ctrl+shift+o, ctrl+shift+e to split window into panes
* Ctrl+shift+w to close pane
* Ctrl+tab to switch panes


**Git**

There is a loco-car repo for all the source code on our onboard computers. 
* Learn git in 20 minutes: https://www.youtube.com/watch?v=Y9XZQO1n_7c 
* Tutorial: https://www.atlassian.com/git/tutorials/comparing-workflows/ 
* In-depth explanation: https://codewords.recurse.com/issues/two/git-from-the-inside-out 
* List of commands: https://confluence.atlassian.com/bitbucketserver/basic-git-commands-776639767.html 
* Guidelines for writing useful commit messages: http://chris.beams.io/posts/git-commit/

To clone loco-car: git clone [loco-car.git] src 

_Troubleshooting_
* Broken .git objects: http://stackoverflow.com/questions/11706215/how-to-fix-git-error-object-file-is-empty
* SSH authentication (so you don't have to type in username, password each time): 
     * https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/
     * http://stackoverflow.com/questions/11200237/how-do-i-get-git-to-default-to-ssh-and-not-https-for-new-repositories

_General workflow (w/ git cola)_

* Make some changes in catkin_ws/src directory
* cd to catkin_ws/src
* git cola to see all changes, review and double click changes that you want to commit
* Enter commit message (should reflect main idea of changes that were made), hit commit
* git push to push to remote repo

_Workflow with only terminal: replace steps 3 and 4 with:_

Git status to check changed/added files, git add [filename] or git add *  to stage files, git commit -m ‘[commit message’


**Other useful commands**  

* git checkout -b [branch name] Make new branch (usually for testing features)
* git checkout [branch name] Ex. git checkout master 
     * Switch branches. Usually git doesn’t let you do this if you have uncommitted changes 
* clone, status
* git branch -d [branch name] to delete branch locally
* git merge [branch1] : merges branch1 into current branch
* gitk to show history of commits, branches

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

**Qt Creator**

Qt Creator is an IDE. You can set it up with your catkin workspace by following the directions here: http://www.ciencia-explicada.com/2014/12/ros-how-to-develop-catkin-packages-from-an-ide.html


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

**Wifi settings on odroid, if it doesn’t connect on boot**
![](https://kazuotani14.github.io/images/mrsd_teamd_wiki/odroid_wifi.png)
