# 基于ROS2和NAvigation2的自动巡检机器人

## 1.项目介绍
本项目基于ROS2和Navigation2设计了一个自动巡检机器人仿真功能。

该巡检机器人能在不同的目标点之间循环移动，并且每到达一个目标点子厚会线通过语音播报的方式播报到达的目标点信息及通过摄像头采集一张实时的图像并保存到本地。

各功能包如下：
- fishbot_description 机器人仿真描述文件，包括仿真相关配置
- fishbot_navigation2 机器人导航配置文件
- fishbot_application 机器人导航应用示例Python代码
- fishbot_application_cpp 机器人导航应用示例C++代码
- autopatrol_interfaces 自动巡检相消息接口
- autopatrol_robot 自动巡检实现功能包

## 2.使用方法
本项目开发平台信息如下：
- 系统版本：Ubuntu22.04
- ROS2版本：ROS2 Humble

### 2.1 安装依赖
本项目建图采用slam_toolbox，导航采用Navigation2，仿真采用Gazebo，运动控制采用ros2_control实现，构建之前请先安装依赖，指令如下：
1.安装slam_toolbox和Navigation2
---
sudo apt install ros-$ROS_DISTRO-nav2-bringup ros-$ROS_DISTRO-slam-toolbox
---

2.安装仿真相关功能包:
---
sudo apt install ros-$ROS_DISTRO-robot-state-publisher ros-$ROS_DISTRO-joint-state-publisher    ros-$ROS_DISTRO-gazebo-ros-pkgs ros-$ROS_DISTRO-ros2-controllers ros-$ROS_DISTRO-xacro
---

3.安装语音合成和图像相关功能包
---
sudo apt install python3-pip -y
sudo apt install espeak-ng -y
sudo pip3 install espeaking
sudo apt install ros-$ROS_DISTRO-tf-transformations
sudo pip3 install transform3d
---

### 2.2 运行
安装完成依赖后，使用colcon工具进行构建和运行：
1.构建功能包
---
colcon build
source install/setup.bash
---

2.运行仿真
---
ros2 launch fishbot_description gazebo.launch.py
---

3.运行导航
---
ros2 launch fishbot_navigation2 navigation2.launch.py
---

4.运行自动巡检
---
ros2 launch autopatrol_robot autopatrol.launch.py
---
## 3.作者
- [LittleYANG]