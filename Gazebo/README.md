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



#### Link

#### Joint

### Plugin

### Penulisan

#### 1. SDF

#### 2. URDF

#### 3. XACRO

## Praktek

## Tugas

## Refrensi:
https://gazebosim.org/docs/harmonic/
