# Behavior Tree

Behavior Tree merupakan sebuah library yang menjadi framework yang mudah diintegrasikan dengan sistem kita, ROS 2.

## Struktur Workspace

Direktori `BehaviourTree/` adalah ROS 2 colcon workspace yang berisi:

- `src/BehaviorTree.ROS2/` — Git submodule resmi [BehaviorTree/BehaviorTree.ROS2](https://github.com/BehaviorTree/BehaviorTree.ROS2) (`behaviortree_ros2`, `btcpp_ros2_interfaces`, `btcpp_ros2_samples`).
- `src/turtlesim_bt_tutorial/` — Paket tutorial sederhana BehaviorTree.CPP v4 + Turtlesim + Groot2 untuk ROS 2 Jazzy:
  - `basic_bt` (`src/basic_bt.cpp` + `trees/basic_tree.xml`) — Tutorial resmi pertama BehaviorTree.CPP (tanpa ROS/Turtlesim).
  - `turtle_bt` (`src/turtle_bt.cpp` + `trees/patrol_tree.xml`) — Misi *Geofence Patrol & Recovery* dengan 4 wrapper `BehaviorTree.ROS2` pada Turtlesim.

## Instalasi & Build

**1. Inisialisasi Submodule `BehaviorTree.ROS2`**

Jika baru melakukan clone repository ini, jalankan perintah berikut dari root repository (`Modul_Oprec_Crew10/`):

```bash
git submodule update --init --recursive
```

*(Untuk menambahkan submodule secara manual di workspace lain: `cd <WORKSPACE_KALIAN>/src && git submodule add https://github.com/BehaviorTree/BehaviorTree.ROS2`.)*

**2. Install Dependensi ROS 2 (Jazzy)**

Pastikan dependensi sistem sudah terpasang:

```bash
sudo apt update
sudo apt install -y \
  ros-jazzy-behaviortree-cpp \
  ros-jazzy-turtlesim \
  ros-jazzy-generate-parameter-library
```

*(Alternatif build manual `BehaviorTree.CPP` dari source hanya diperlukan jika tidak memakai paket `ros-jazzy-behaviortree-cpp`.)*

**3. Build Workspace**

```bash
source /opt/ros/jazzy/setup.bash
cd BehaviourTree
colcon build --symlink-install
source install/setup.bash
```

*(Dengan `--symlink-install`, perubahan pada file XML di `trees/` dapat langsung dijalankan ulang tanpa compile ulang.)*

**4. Groot2** - [Download](https://www.behaviortree.dev/groot/)

## Menjalankan Tutorial (`turtlesim_bt_tutorial`)

### Step 1 — Dasar BehaviorTree.CPP (`basic_bt`)

Menggunakan contoh resmi pertama dari dokumentasi BehaviorTree.CPP (`Your first Behavior Tree`) tanpa ROS/Turtlesim. Tree menjalankan `<Sequence>` dari `CheckBattery` -> `OpenGripper` -> `ApproachObject` -> `CloseGripper`:

```bash
source install/setup.bash
ros2 run turtlesim_bt_tutorial basic_bt
```

Output yang diharapkan:

```text
[ Battery: OK ]
GripperInterface::open
ApproachObject: approach_object
GripperInterface::close
```

### Step 2 — Turtlesim Geofence Patrol & Recovery (`turtle_bt`)

Satu file `src/turtle_bt.cpp` yang memetakan keempat primitif komunikasi ROS 2 pada `turtlesim` ke wrapper `BehaviorTree.ROS2`:

| Interface Turtlesim | Tipe ROS 2 | Wrapper `BehaviorTree.ROS2` | Peran di Misi |
| --- | --- | --- | --- |
| `/turtle1/pose` | Topic (`turtlesim/msg/Pose`) | `RosTopicSubNode` (`CheckInsideBounds`) | Memeriksa batas geofence dan menulis `{escape_theta}` ke Blackboard |
| `/turtle1/cmd_vel` | Topic (`geometry_msgs/msg/Twist`) | `RosTopicPubNode` (`DriveForward`) | Mengirim perintah kecepatan maju |
| `/turtle1/set_pen` | Service (`turtlesim/srv/SetPen`) | `RosServiceNode` (`SetPenColor`) | Mengubah warna pena (Hijau = patroli, Merah = recovery) |
| `/turtle1/rotate_absolute` | Action (`turtlesim/action/RotateAbsolute`) | `RosActionNode` (`RotateTurtle`) | Memutar turtle secara asinkron menuju `{escape_theta}` (`RUNNING`) |

Jalankan di 2 terminal terpisah (setelah `source install/setup.bash`):

```bash
# Terminal 1 — Jalankan simulator turtlesim
ros2 run turtlesim turtlesim_node

# Terminal 2 — Jalankan Behavior Tree
source install/setup.bash
ros2 run turtlesim_bt_tutorial turtle_bt
```

Turtle akan langsung menggambar jejak hijau menuju tepi geofence (`margin="2.0"`), berhenti rapi di setiap sudut, berputar 90° berlawanan arah jarum jam memakai action `/turtle1/rotate_absolute`, dan menelusuri patroli persegi secara terus-menerus. Jika turtle diteleport keluar batas geofence, `BoundaryRecovery` otomatis memutarnya kembali masuk ke area aman.

Untuk memantau tree dan nilai Blackboard (`{escape_theta}`) secara langsung di **Groot2**, buka mode **Monitor** lalu hubungkan ke `localhost` port `1667`.

### Latihan Singkat

1. **Uji Preemption Reaktif (Tanpa Mengubah Kode):** Saat turtle sedang berpatroli di tengah arena, teleport turtle ke dekat dinding dari terminal ketiga:
   ```bash
   ros2 service call /turtle1/teleport_absolute turtlesim/srv/TeleportAbsolute "{x: 10.2, y: 5.5, theta: 0.0}"
   ```
   Amati mengapa `SafePatrol` langsung dibatalkan sebelum `<Sleep msec="200"/>` selesai (`ReactiveSequence` men-tick ulang kondisi `CheckInsideBounds` setiap siklus).
2. **Tantangan XML-Only (Decorator):** Bungkus `<RotateTurtle>` dengan `<Timeout msec="500">` di `trees/patrol_tree.xml`, lalu jalankan ulang *tanpa* `colcon build` untuk melihat `Timeout` meng-cancel action goal yang sedang berjalan.
3. **Tambah Node Kondisi Baru:** Buat node `RosTopicSubNode<std_msgs::msg::Bool>` baru untuk topic `/emergency_stop`, lalu letakkan di atas `Fallback` dalam `ReactiveSequence` agar `true` langsung menghentikan gerakan dan membatalkan rotasi aktif.

## Referensi Konsep

Apa itu Behavior Tree? Behavior Tree merupakan sebuah struktur yang berbentuk *tree*, yang berisi banyak *node* yang melakukan kontrol terhadap eksekusi task-task, atau dalam kasus kita, eksekusi sebuah *action*.

- https://www.behaviortree.dev/docs/category/tutorials-basic
- https://www.behaviortree.dev/docs/category/tutorials-advanced
- https://www.behaviortree.dev/docs/category/nodes-library
