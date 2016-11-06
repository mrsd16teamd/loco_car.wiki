Linux stuff
Passwords
Odroid: odroid 
Jetson: ubuntu 


Hostnames are bound to change
Jetson: tegra-ubuntu


Wifi settings on odroid, if it doesn’t connect on boot



Connecting to odroid
ifconfig to find wlan2 ip of odroid -> ssh odroid@[IP] on local machine -> pw=odroid
	Or hostname -I (that’s a capital i)
scp odroid@[ip]:[path to file] [local path and name]
http://wiki.ros.org/ROS/NetworkSetup


Terminator keyboard shortcuts
Documentation: https://wiki.archlinux.org/index.php/Terminator 
Ctrl+shift+o, ctrl+shift+e to split window into panes
Ctrl+shift+w to close pane
Ctrl+tab to switch panes


Git
There is a loco-car repo for all the source code on our onboard computers. 
Learn git in 20 minutes: https://www.youtube.com/watch?v=Y9XZQO1n_7c 
Tutorial: https://www.atlassian.com/git/tutorials/comparing-workflows/ 
In-depth explanation: https://codewords.recurse.com/issues/two/git-from-the-inside-out 
List of commands: https://confluence.atlassian.com/bitbucketserver/basic-git-commands-776639767.html 


To clone loco-car: git clone [loco-car.git] src 


General workflow (w/ git cola)
Make some changes in catkin_ws/src directory
cd to catkin_ws/src
git cola to see all changes, review and double click changes that you want to commit
Enter commit message (should reflect main idea of changes that were made), hit commit
git push to push to remote repo


Workflow with only terminal: replace steps 3 and 4 with:
Git status to check changed/added files, git add [filename] or git add *  to stage files, git commit -m ‘[commit message’


Other useful commands
git checkout -b [branch name] 
Make new branch (usually for testing features)
git checkout [branch name]
Ex. git checkout master 
Switch branches. Usually git doesn’t let you do this if you have uncommitted changes 
Clone, status
Git branch -d [branch name] to delete branch locally
Git merge [branch1] : merges branch1 into current branch




Jetson 
Read jetsonhacks.com for lots of info
Formatting SD card: http://www.jetsonhacks.com/2015/02/07/format-sd-card-ext4-nvidia-jetson-tk1/ 
They used this SD card: https://www.amazon.com/gp/product/B00AFTV3FC/ref=as_li_qf_sp_asin_il_tl?ie=UTF8&camp=1789&creative=9325&creativeASIN=B00AFTV3FC&linkCode=as2&tag=jetsonhacks-20&linkId=NUAGED2WHHHC4HPM 


Misc
gedit [filename]& to open gedit window that’s not tied to current terminal 
df -h to check remaining disk space 
ls -sh to check file size (-s is file size, -h is human readable)
find . -name myFile.txt to find files in directory
cp  -a  /source/.  /dest/  to copy folders
http://askubuntu.com/questions/86822/how-can-i-copy-the-contents-of-a-folder-to-another-folder-in-a-different-directo 
Or cp -R source dest  (R is for recursive)
sudo shutdown -P now to shutdown  
Swap file creation: https://www.digitalocean.com/community/tutorials/how-to-add-swap-on-ubuntu-14-04 
