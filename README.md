# Turtlebo4 Navigation from Point A to Point B

This Project was build for my midterm exam, the purpose is move to 
point A, and active the buzzer one time and go to another point B and active the Buzzer twice.

---

# How To Build
### Create Folder Workspace
```
mkdir -p turtlebot4_ws/src
cd turtlebot4_ws/src
```
### Clone this repo 
```
git clone https://github.com/MasdikaAliman/turtlebot4_nav_point_to_point.git
```
### Install package and dependiencies
```
cd ../ && rosdep install --from-paths src --ignore-src -r -y
```
### Build the package
```
colcon build
```
---
# How To Run
### Localization Launch
```
source install/setup.bash
ros2 launch turtlebot4_pick_place localization.launch.py
```
### Navigation Launch
```
source install/setup.bash
ros2 launch turtlebot4_pick_place uts_nav.launch.py
```
### Run the send goal point A and B 
```
source install/setup.bash
ros2 run turtlebot4_pick_place turtlebot4_pick_place_node
```


