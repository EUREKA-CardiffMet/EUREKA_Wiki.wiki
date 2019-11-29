# Franka ROS Installation

Desk software: https://robot.franka.de

Franka ROS is installed from source from the following link [Franka ROS Installation](https://frankaemika.github.io/docs/installation.html)
Or follow the instructions below

1. ``` sudo apt remove "*libfranka*" ```
2. ``` sudo apt install build-essential cmake git libpoco-dev libeigen3-dev ```
3. ``` git clone --recursive https://github.com/LCAS/libfranka ``` 
4. ``` cd libfranka ```
5. ``` mkdir build ```
6. ``` cd build ```
7. ``` cmake -DCMAKE_BUILD_TYPE=Release .. ```
8. ``` cmake --build . -- -j ```

Install [ROS Kinetic](https://wiki.ros.org/kinetic/Installation/Ubuntu). Create catkin folder

a). ``` cd /path/to/desired/folder ```

b). ``` mkdir -p catkin_ws/src ```

c). ``` cd catkin_ws ```

d). ``` source /opt/ros/kinetic/setup.sh ```

e). ``` catkin_init_workspace src ```

Clone the franka-ros repository from github

9. :~/..../catkin_ws$  ``` git clone --recursive https://github.com/frankaemika/franka_ros src/franka_ros ``` 
10. ``` rosdep install --from-paths src --ignore-src --rosdistro kinetic -y --skip-keys libfranka ```
11. ``` catkin_make -DCMAKE_BUILD_TYPE=Release -DFranka_DIR:PATH=/path/to/libfranka/build ```
12. ``` source devel/setup.sh ```

Note: A generic linux kernel is not sufficient to run the real robot. A real-time kernel is to be set up for which the instructions can be found [here](https://github.com/LCAS/CLAS_wiki/wiki/RealTimeLinux)

# Franka Collision Detection and Limits

The Franka force and torque limits can be set in the Franka_controller using the function `setCollisionBehavior`. Documentation for this function can be [found here](https://frankaemika.github.io/libfranka/classfranka_1_1Robot.html#a168e1214ac36d74ac64f894332b84534)

to update the limits, use the following command in a terminal:
```bash 
    rosed franka_control franka_control_node.cpp
```

The following values define the robots force and torque limits. By default, both the upper and lower limits are set to be the same, making the contact and collision levels the same.
```cpp
...
    robot.setCollisionBehavior(
        {{20.0, 20.0, 18.0, 18.0, 16.0, 14.0, 12.0}},  // lower_torque_thresholds_acceleration
        {{20.0, 20.0, 18.0, 18.0, 16.0, 14.0, 12.0}},  // upper_torque_thresholds_acceleration
        {{20.0, 20.0, 18.0, 18.0, 16.0, 14.0, 12.0}},  // lower_torque_thresholds_nominal
        {{20.0, 20.0, 18.0, 18.0, 16.0, 14.0, 12.0}},  // upper_torque_thresholds_nominal
        {{20.0, 20.0, 20.0, 25.0, 25.0, 25.0}},        // lower_force_thresholds_acceleration
        {{20.0, 20.0, 20.0, 25.0, 25.0, 25.0}},        // upper_force_thresholds_acceleration
        {{20.0, 20.0, 20.0, 25.0, 25.0, 25.0}},        // lower_force_thresholds_nominal
        {{20.0, 20.0, 20.0, 25.0, 25.0, 25.0}});       // upper_force_thresholds_nominal

...
```



There are two thresholds defined by this function:
* contact
    * This is detected when the force or torque applied is between the lower and upper limits. The robot is still able to move and operate while within this limit.
    * When the franka_controller is running, contact can be seen, as an array of Boolean's, in the `franka_msgs/FrankaState` message under `joint_contact` and `cartesian_contact`, published by default on the topic `/franka_state_controller/franka_states`. No other errors are thrown.
* collision:
    * A reflex exception is thrown when the force or torque applied is above the upper limits.
    * When the franka_controller is running, a collision can be seen, as an array of Boolean's, in the `franka_msgs/FrankaState` message under `joint_collision` and `cartesian_collision`, published by default on the topic `/franka_state_controller/franka_states`.
    * In addition, an error is displayed in the above message under `current_errors`(franka_msgs/Errors) as a `joint_reflex` and `cartesian_reflex`


To view this message in more detail, you can run the following from a terminal:
```bash
    rosmsg show franka_msgs/FrankaState
```

## Franka Joint State Update Rate

In the file `~/ws_moveit/src/franka_ros/franka_control/config/default_controllers.yaml` you can specifiy the update rate from the robot for the joint state
```
