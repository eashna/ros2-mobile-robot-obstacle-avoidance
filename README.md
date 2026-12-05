# ROS 2 Obstacle Avoidance Bot

A beginner-friendly ROS 2 Humble project where a TurtleBot3 robot avoids obstacles in a Gazebo simulation using laser scan data.

The robot subscribes to `/scan`, analyzes front, left, and right distances, and publishes velocity commands to `/cmd_vel`.

## Demo

![Obstacle Avoidance Demo](media/demo.gif)

## Screenshot

![RViz/Gazebo Screenshot](media/screenshot.png)

## Features

* ROS 2 Humble Python node
* TurtleBot3 Gazebo simulation
* LaserScan-based obstacle detection
* Automatic turning behavior
* Simple beginner-friendly robot control logic
* GitHub and LinkedIn-ready visualization

## System

Tested with:

* Ubuntu 22.04
* ROS 2 Humble
* TurtleBot3 Burger
* Gazebo Classic

## Dependencies

Install TurtleBot3 packages:

```bash
sudo apt update
sudo apt install ros-humble-turtlebot3 ros-humble-turtlebot3-simulations
```

Set TurtleBot3 model:

```bash
echo "export TURTLEBOT3_MODEL=burger" >> ~/.bashrc
source ~/.bashrc
```

## Build

Clone the repository into your ROS 2 workspace:

```bash
cd ~/ros2_ws/src
git clone <your-repository-url>
```

Build the package:

```bash
cd ~/ros2_ws
colcon build --packages-select obstacle_avoidance_bot
source install/setup.bash
```

## Run

Terminal 1:

```bash
export TURTLEBOT3_MODEL=burger
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
```

Terminal 2:

```bash
cd ~/ros2_ws
source install/setup.bash
ros2 run obstacle_avoidance_bot obstacle_avoidance_node
```

## How It Works

The node subscribes to the TurtleBot3 laser scanner topic:

```text
/scan
```

It checks three regions:

* Front
* Left
* Right

If the robot detects an obstacle in front, it stops moving forward and turns toward the side with more free space. If the path is clear, it continues moving forward.

## Topics

Subscribed:

```text
/scan
```

Published:

```text
/cmd_vel
```

## Project Structure

```text
obstacle_avoidance_bot/
├── obstacle_avoidance_bot/
│   ├── __init__.py
│   └── obstacle_avoidance_node.py
├── media/
│   ├── demo.gif
│   └── screenshot.png
├── package.xml
├── setup.py
├── setup.cfg
├── README.md
└── .gitignore
```

## Future Improvements

* Add launch file
* Add RViz configuration
* Add PID-based wall following
* Add dynamic parameters for speed and safety distance
* Add obstacle avoidance comparison with Bug algorithms

## Author

Parsa Yadollahi
