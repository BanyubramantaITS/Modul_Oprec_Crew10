# Gazebo

Bagaimana cara kita mengetest pergerakan dan algoritma program kita jika robotnya belum jadi?

Di materi ini kalian akan belajar simulasi robotik. Disini kita akan menggunakan gazebo simulation, kenapa gazebo? karena gazebo sudah sangat terintegrasi dengan ROS dan juga mendukung untuk environment bawah air.

Karena kita disini menggunakan **ROS2 Jazzy** jadi kita akan menggunakan **Gazebo Harmonic**.

## Instalasi
install necessary tools
```bash
sudo apt-get update
sudo apt-get install curl lsb-release gnupg
```

install gazebo harmonic
```bash
sudo apt update && sudo apt upgrade
source /opt/ros/jazzy/setup.bash
```

gazebo ros2 package
```bash
sudo apt install ros-jazzy-ros-gz
```

gazebo bridge
```bash
sudo apt install ros-jazzy-gz-ros2-control
```

## Konsep

### World
<img src="../assets/navigation_gate_front.png" alt="world gazebo">

Environment utama, biasanya meliputi area bawah air lengkap dengan buoyancy(daya apung) nya.

### Model
<img src="../assets/vaquita_visual.png">
<img src="../assets/vaquita_collision.png">

#### Link

#### Joint
<img src="../assets/vaquita_joint.png">

### Plugin

### Penulisan

#### 1. SDF

#### 2. URDF

#### 3. XACRO

## Praktek

1. **Terminal 1 Gazebo**
```bash
export GZ_SIM_SYSTEM_PLUGIN_PATH=$HOME/ardupilot_gazebo/build:${GZ_SIM_SYSTEM_PLUGIN_PATH}

cd ~/WS-ROS2-MINI-ROV
source install/setup.bash
ros2 launch banyu_description sim.launch.py
```

2. **Terminal 2 SITL**
```bash
cd ~/ardupilot/ArduSub

sim_vehicle.py -v ArduSub -f vectored --model JSON -L RATBeach --add-param-file=$HOME/repositories/banyubramanta/WS-ROS2-MINI-ROV/src/ROS2_MINI_ROV/banyu_description/config/banyu_ardusub.parm 
```

3. **Terminal 3 MAVROS**
```bash
ros2 launch mavros apm.launch fcu_url:=udp://127.0.0.1:14550@
```

4. **Terminal 4 Teleop Kalian**


## Tugas

## Refrensi:
https://gazebosim.org/docs/harmonic/
