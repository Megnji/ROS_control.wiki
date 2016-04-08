This page contains instructions on how to set-up the ROS workspace and add the repository to it.

### ROS workspace and Repository Set-up

Terminal Commands:
```bash
cd ~
mkdir -p rosws/src
cd rosws/src
source /opt/ros/indigo/setup.bash
catkin_init_workspace
git clone https://github.com/Megnji/ROS_control.git
cd ..
catkin_make
source devel/setup.bash
catkin_make
roslaunch robot_driver launchStageLaser.launch
```

### Running a Node in Stage

Terminal Commands:  

IN TERMINAL 1:
```bash
cd ~/rosws
source devel/setup.bash
roscore
```

IN TERMINAL 2:
```bash
cd ~/rosws
source devel/setup.bash
cd src/SOFTENG306T7/
rosrun stage_ros stageros world/orchard.world
```

IN TERMINAL 3
```bash
cd ~/rosws
source devel/setup.bash
rosrun package **((name of node to be run))** NAME/robot_n #(n is the index of robot in world file)
```

### Running the Start-up Bash Script

Terminal Commands:  
```bash
cd ~/rosws/src/SOFTENG306T7
./startBots.sh
```
### Running on the pioneer robot(password:robot_3c3)
```scp -r robot@172.22.0.xx:~/catkin_ws```

### Running the Google Unit Tests

Terminal Commands:  
```bash
cd ~/rosws/
source devel/setup.bash
catkin_make run_tests_package
```