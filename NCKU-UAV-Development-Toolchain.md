# NCKU UAV Development Toolchain
Qgroundcontrol 是一個可用於UAV路徑規劃及各參數調整的工作平台，與 Missionplanner 並稱，我們稱之｢地面站｣。在此，我所使用的OS為 **ubuntu 16.04 LTS**。
## Qgroundcontrol
* **Download the [QGroundControl.AppImage.](https://s3-us-west-2.amazonaws.com/qgroundcontrol/latest/QGroundControl.AppImage)**
You can find QGroundControl.AppImage on https://docs.qgroundcontrol.com/en/getting_started/download_and_install.html
* **Install using the terminal command:**
```
chmod +x ./QGroundControl.AppImage
```
* **Open it with the command (or double click):**
```
./QGroundControl.AppImage
```
## Gazebo with ROS
* **Download the [ubuntu_sim_ros_gazebo.sh.](https://raw.githubusercontent.com/PX4/Devguide/master/build_scripts/ubuntu_sim_ros_gazebo.sh)**
You can find ubuntu_sim_ros_gazebo.sh on https://dev.px4.io/en/setup/dev_env_linux.html#jmavsimgazebo-simulation
* **Souce the file with the command:**
```
source ubuntu_sim_ros_gazebo.sh
```
*install:*
---*Common dependencies libraries and tools as defined in `ubuntusimcommondeps.sh`*
---*ROS Kinetic (including Gazebo7)*
---*MAVROS*

Go to **/Home**, find **.bashrc** with *Ctrl+H* and enter:
```
export ROS_PACKAGE_PATH=$ROS_PACKAGE_PATH:$(pwd)
export ROS_PACKAGE_PATH=$ROS_PACKAGE_PATH:$(pwd)/Tools/sitl_gazebo
export GAZEBO_MODEL_PATH=~/src/Firmware/Tools/sitl_gazebo/models
export GAZEBO_PLUGIN_PATH=~/src/Firmware/Tools/sitl_gazebo/build
source ~/src/Firmware/Tools/setup_gazebo.bash $(pwd) $(pwd)/build/px4_sitl_default
```
## Running the Simulation
打開terminal，輸入:
```
cd ~/src/Firmware
```
再輸入:
```
make px4_sitl gazebo_plane
```

> **如果出現**
[Err] [Master.cc:96] EXCEPTION: Unable to start server[bind: Address already in use]. There is probably another Gazebo process running.
關掉gazebo後 輸入"killall gzserver" 


此command 可開啟PX4 SITL與Gazebo，在Gazebo中可以看到一台定翼機。

![一](https://i.imgur.com/quWGEzO.png)

Terminal 中出現:
```
[init] shell id: 140735313310464
[init] task name: px4

______  __   __    ___
| ___ \ \ \ / /   /   |
| |_/ /  \ V /   / /| |
|  __/   /   \  / /_| |
| |     / /^\ \ \___  |
\_|     \/   \/     |_/

px4 starting.


pxh>
```
代表PX4 SITL 啟動成功。

![二](https://i.imgur.com/rVgeNVV.jpg)

在此狀況下直接打開Qgroundcontrol，Qgroundcontrol 將直接與Gazebo 中的定翼機連接。

![三](https://i.imgur.com/itZ8e8g.png)

在pxh> 之後可輸入:
```
commander takeoff
```
定翼機將起飛，且在Home Point 上盤旋。

![四](https://i.imgur.com/tanURWa.png)

> 想知道可以使用甚麼command 控制飛機建議參考Commander.cpp中的代碼
> ~/src/Firmware//src/modules/commander/Commander.cpp

知道啟動這些功能後，我們再回頭說明一下:
```
make px4_sitl gazebo_plane
```
基本格式為:
```
make px4_sitl gazebo_[models_name]
```
在~/src/Firmware/Tools/sitl_gazebo/models中，可以查看可以使用的models。
