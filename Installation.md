
Install dependencies: ROS1_lifefycle and behaviorTree_cpp

```
cd ${HOME}/ros/astrobee/src
git clone git@github.com:traclabs/ros1_lifecycle.git
cd ros1_lifecycle
git checkout noetic-devel
cd ..
```
```
git clone git@github.com:traclabs/BehaviorTree.CPP behaviortree_cpp
cd behaviortree_cpp
git checkout master
cd ..
```

Install package:

```
git clone git@github.com:traclabs/ros2_planning_system.git
cd ros2_planning_system
git checkout behaviortree_cpp
cd ..
```

Build:

```
catkin build
```