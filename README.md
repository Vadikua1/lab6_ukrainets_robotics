
# Lab 6: Motion Planning for Mobile Robots (Nav2)


## Installation & Setup

1.  **Clone the repository**:
    
    ```    
    git clone https://github.com/Vadikua1/lab6_ukrainets_robotics.git
    ```
2. **Build and run docker**:
	 ```
	./scripts/cmd build-docker
	./scripts/cmd run 
	```
3.  **Build the package**:
    
    
    ```
    cd /opt/ws
    colcon build --packages-select lab6
    source install/setup.bash
    source /opt/ros/jazzy/setup.bash
    ```
    

----------

## How to Run

## 1. Launch




``` bash
ros2 launch lab6 nav2_room_bringup.launch.py
```
