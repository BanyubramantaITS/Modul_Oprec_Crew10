# ROS2

Modul resmi **Magang Banyubramanta — Divisi Programming** untuk mempelajari dasar hingga implementasi **ROS 2 Jazzy Jalisco**, mulai dari konsep arsitektur, penggunaan *command-line tools*, hingga pemrograman node C++ (`rclcpp`).

## Daftar Isi

- [Definisi](#definisi)
- [Instalasi](#instalasi)
- [Konsep](#konsep)
  - [Pengenalan Turtlesim & rqt](#pengenalan-turtlesim--rqt)
  - [Node](#node)
  - [Topic](#topic)
  - [Service](#service)
  - [Action](#action)
  - [Parameter](#parameter)
  - [Interfaces (Msg, Srv, Action)](#interfaces-msg-srv-action)
  - [Perbandingan Topic, Service, dan Action](#perbandingan-topic-service-dan-action)
- [Implementasi](#implementasi)
  - [Setup Workspace](#setup-workspace)
  - [Topic (Publisher & Subscriber)](#topic-publisher--subscriber)
  - [Service & Custom Interface](#service--custom-interface)
  - [Action](#action-1)
- [Tugas](#tugas)
- [Referensi](#referensi)

---

## Definisi

Sebuah sistem robot terdiri atas banyak bagian yang bekerja secara bersamaan: kamera membaca lingkungan, sensor mengukur kondisi robot, algoritma menentukan keputusan, dan aktuator menggerakkan robot. Jika seluruh fungsi tersebut ditulis dalam satu program besar yang saling bergantung, sistem akan sulit dikembangkan, diuji, dan dipelihara.

Untuk mengatasi hal tersebut, pengembangan robotika modern memecah sistem menjadi program-program kecil yang terstruktur dan saling berkomunikasi. Di sinilah **ROS 2** (*Robot Operating System 2*) berperan.

### Apa Itu ROS dan ROS 2?

**ROS 2** adalah *framework* sekaligus *middleware* **open source** dan **gratis** yang berisi kumpulan *library*, *driver*, algoritma, dan *developer tools* untuk membangun aplikasi robotika yang modular dan *robust*. Meskipun menyandang nama *Operating System*, **ROS 2 bukanlah sistem operasi seperti Ubuntu atau Windows**. ROS 2 berjalan di atas sistem operasi dan menyediakan fondasi komunikasi agar komponen-komponen robot dapat terhubung dengan rapi.

ROS 2 dikembangkan sebagai penerus ROS 1 dengan mempertahankan fleksibilitasnya sekaligus memenuhi kebutuhan sistem robotika modern yang menuntut keandalan dan komunikasi *real-time*. Sesuai filosofi ROS, *"Don't reinvent the wheel. Create something new and do it faster"*, pengembang dapat memanfaatkan banyak paket siap pakai—mulai dari *driver* sensor hingga algoritma navigasi—lalu fokus pada logika utama robot.

### Analogi Modularitas Sistem Robot

Bayangkan sebuah robot bawah air (ROV/AUV) atau robot bergerak yang dipecah menjadi beberapa komponen independen:

- **Node Kamera** — membaca *frame* gambar dari kamera;
- **Node Deteksi Objek** — mengolah gambar dan mengenali target;
- **Node Sensor** — membaca data IMU, *depth sensor*, atau DVL;
- **Node Navigasi** — menentukan arah dan trayektori gerak;
- **Node Kontrol Aktuator / Thruster** — menerjemahkan perintah gerak menjadi sinyal ke *thruster* atau motor;
- **Node Visualisasi** — menampilkan kondisi dan telemetri robot.

Setiap komponen berjalan sebagai proses terpisah tetapi tetap dapat bertukar data melalui ROS 2. Jika salah satu bagian perlu diperbarui atau diganti (misalnya mengganti algoritma deteksi objek), kita tidak perlu menulis ulang keseluruhan sistem.

### Mengapa Menggunakan ROS 2?

ROS 2 membantu tim pengembang untuk:

- Memecah arsitektur robot menjadi komponen modular yang mudah diuji secara terpisah;
- Menghubungkan sensor, algoritma, simulator, dan aktuator secara terstandar;
- Menggunakan ulang *package* yang sudah tersedia di ekosistem ROS 2;
- Menjalankan program **C++** (`rclcpp`), **Python** (`rclpy`), maupun bahasa lain secara bersamaan dan saling berkomunikasi secara *real-time*;
- Melakukan *debugging*, *logging*, dan visualisasi sistem dengan lebih cepat;
- Berkolaborasi secara paralel antaranggota tim pada modul yang berbeda.

#### Ringkasan Kelebihan dan Kekurangan

| Aspek | Poin Utama |
| :--- | :--- |
| **Kelebihan** | - Mendukung eksekusi paralel (*multithreading* & multi-proses) antarprogram.<br>- Mendukung komunikasi lintas bahasa (misalnya node C++ berkomunikasi langsung dengan node Python tanpa menulis ulang kode).<br>- Lapisan komunikasi sudah ditangani oleh ROS 2 sehingga pengembang dapat fokus pada logika kontrol dan algoritma. |
| **Kekurangan** | - Memiliki *learning curve* yang cukup curam bagi pemula karena banyaknya konsep dan konvensi baru.<br>- Untuk beberapa bahasa di luar C++ dan Python, dukungan dokumentasi dan contoh komunitas tidak seluas C++. |

### Tools yang Digunakan

Panduan dalam modul ini menggunakan perangkat lunak utama berikut:

| Perangkat Lunak | Peran / Fungsi |
| :--- | :--- |
| **Ubuntu 24.04 (Noble Numbat) / WSL 2** | Lingkungan sistem operasi Linux untuk menjalankan ROS 2 Jazzy |
| **ROS 2 Jazzy** | *Framework* dan *middleware* utama robotika (versi LTS) |
| **VS Code** | Editor kode dan *development environment* |
| **Turtlesim & rqt** | Simulator 2D ringan dan antarmuka grafis untuk inspeksi ROS 2 |
| **RViz 2** | Alat visualisasi data sensor, koordinat (*frame*), dan model robot |
| **Git & GitHub** | *Version control* serta kolaborasi proyek tim |

---

## Instalasi

Panduan berikut digunakan untuk menginstal **ROS 2 Jazzy Jalisco** pada **Ubuntu 24.04 (Noble Numbat)** (termasuk Lubuntu/Kubuntu/Xubuntu 24.04 atau Ubuntu 24.04 di WSL 2).

### 1. Setup UTF-8 Locale

Pastikan sistem mendukung locale `UTF-8`. Jika belum, jalankan perintah berikut di terminal:

```bash
locale  # cek pengaturan locale saat ini

sudo apt update && sudo apt install locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8

locale  # verifikasi kembali pengaturan locale
```

### 2. Aktivasi Repository Ubuntu Universe

Pastikan repository `universe` aktif agar seluruh dependensi dapat diunduh:

```bash
sudo apt install software-properties-common
sudo add-apt-repository universe
```

### 3. Instalasi `ros2-apt-source`

Paket `ros2-apt-source` mengonfigurasi repository resmi ROS 2 secara otomatis pada sistem APT (variabel `${UBUNTU_CODENAME:-${VERSION_CODENAME}}` otomatis mengarah ke `noble` pada Ubuntu 24.04):

```bash
sudo apt update && sudo apt install curl -y

export ROS_APT_SOURCE_VERSION=$(curl -s https://api.github.com/repos/ros-infrastructure/ros-apt-source/releases/latest | grep -F "tag_name" | awk -F\" '{print $4}')

curl -L -o /tmp/ros2-apt-source.deb "https://github.com/ros-infrastructure/ros-apt-source/releases/download/${ROS_APT_SOURCE_VERSION}/ros2-apt-source_${ROS_APT_SOURCE_VERSION}.$(. /etc/os-release && echo ${UBUNTU_CODENAME:-${VERSION_CODENAME}})_all.deb"

sudo dpkg -i /tmp/ros2-apt-source.deb
```

> **Catatan:** Jika Anda pernah menginstal ROS/ROS 2 sebelumnya, pastikan tidak ada berkas repository ROS lama yang bentrok di `/etc/apt/sources.list.d/` (misalnya `ros2.list` atau `ros2-latest.list`) sebelum menjalankan `apt update`.

### 4. Instalasi `ros-jazzy-desktop`

Perbarui daftar paket lalu instal paket desktop ROS 2 Jazzy (mencakup ROS 2 inti, RViz 2, dan demo):

```bash
sudo apt update
sudo apt upgrade
sudo apt install ros-jazzy-desktop
```

### 5. Setup Environment

Setiap terminal baru perlu mengenali lokasi instalasi ROS 2 menggunakan perintah `source`. Tanpa langkah ini, perintah `ros2` tidak akan dikenali:

```bash
source /opt/ros/jazzy/setup.bash
```

Agar tidak perlu mengetikkan perintah tersebut setiap kali membuka terminal baru, tambahkan ke `~/.bashrc`:

```bash
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

### 6. Verifikasi Instalasi

Uji instalasi dengan menjalankan node demo bawaan `demo_nodes_cpp` pada dua terminal terpisah:

```bash
# Terminal 1
ros2 run demo_nodes_cpp talker
```

```bash
# Terminal 2
ros2 run demo_nodes_cpp listener
```

Jika `talker` mengirimkan pesan `Hello World` dan `listener` menerimanya tanpa error, instalasi ROS 2 Jazzy telah berhasil.

### 7. Instalasi Tools Pendukung Latihan

Pasang simulator **Turtlesim**, antarmuka grafis **rqt**, serta *build tool* **colcon** (`python3-colcon-common-extensions` atau `ros-dev-tools`) yang akan digunakan pada bab Konsep dan Implementasi:

```bash
sudo apt update
sudo apt install ros-jazzy-turtlesim
sudo apt install '~nros-jazzy-rqt*'
sudo apt install python3-colcon-common-extensions
```

Verifikasi bahwa `turtlesim` sudah terpasang dengan benar:

```bash
ros2 pkg executables turtlesim
```

Keluaran perintah tersebut akan menampilkan `draw_square`, `mimic`, `turtle_teleop_key`, dan `turtlesim_node`.

---

## Konsep

Bagian ini membahas konsep inti ROS 2 beserta perintah *Command-Line Interface* (CLI) dan praktik langsung menggunakan **Turtlesim**.

> **Catatan:** Jika Anda belum menambahkan `source /opt/ros/jazzy/setup.bash` ke `~/.bashrc`, jalankan perintah tersebut di setiap terminal baru sebelum memakai perintah `ros2`.

### Pengenalan Turtlesim & rqt

**Turtlesim** adalah simulator 2D ringan berisi seekor kura-kura yang dirancang khusus untuk mempelajari mekanisme komunikasi ROS 2 tanpa memerlukan perangkat keras robot. **rqt** adalah antarmuka grafis modular untuk memantau dan menguji sistem ROS 2 (seperti melihat graf node, memanggil service, dan mengecek parameter).

Jalankan simulator di **Terminal 1**:

```bash
ros2 run turtlesim turtlesim_node
```

Sebuah jendela biru dengan seekor kura-kura di tengah akan muncul. Selanjutnya, jalankan kendali keyboard di **Terminal 2**:

```bash
ros2 run turtlesim turtle_teleop_key
```

Pastikan fokus jendela berada pada **Terminal 2**, lalu tekan tombol panah pada keyboard untuk menggerakkan kura-kura. Kedua program tersebut adalah dua node terpisah yang saling berkomunikasi lewat ROS 2.

Untuk membuka antarmuka grafis `rqt`, jalankan perintah berikut di terminal terpisah:

```bash
rqt
```

Pada pemakaian pertama, Anda dapat membuka plugin seperti *Plugins > Services > Service Caller* (tekan tombol *refresh* jika daftar kosong) untuk memanggil service secara grafis, atau *Plugins > Introspection > Node Graph* untuk melihat koneksi antar-node dan topic.

### Node

**Konsep.** **Node** adalah proses kecil dalam jaringan ROS 2 yang menjalankan satu tugas spesifik—misalnya membaca data LIDAR, mengolah citra kamera, atau mengendalikan motor. Pemecahan sistem menjadi banyak node membuat kesalahan lebih mudah dilacak, kode dapat dipakai ulang, dan tiap node dapat ditulis menggunakan bahasa yang berbeda (C++ maupun Python).

Setiap node dapat mengirim maupun menerima data melalui **Topic**, **Service**, **Action**, dan **Parameter**.

![Node](../assets/Nodes-TopicandService.gif)

**Menjalankan node.** Satu *executable* dapat berisi satu atau lebih node. Format umumnya adalah `ros2 run <nama_package> <nama_executable>`:

```bash
ros2 run turtlesim turtlesim_node
```

**Melihat daftar node aktif:**

```bash
ros2 node list
```

Saat `turtlesim_node` dan `turtle_teleop_key` berjalan bersamaan, keluaran perintah ini adalah `/turtlesim` dan `/teleop_turtle`.

**Remapping.** *Remapping* memungkinkan kita mengganti properti bawaan sebuah node (seperti nama node, nama topic, atau nama service) saat dijalankan tanpa mengubah kode sumbernya. Contoh mengganti nama node menjadi `/my_turtle`:

```bash
ros2 run turtlesim turtlesim_node --ros-args --remap __node:=my_turtle
```

Jika dicek kembali dengan `ros2 node list`, nama node akan berubah menjadi `/my_turtle`. Teknik ini juga berguna untuk mengarahkan ulang topic agar satu *teleop* dapat mengendalikan kura-kura kedua.

**Memeriksa informasi node.** Gunakan `ros2 node info` untuk melihat seluruh antarmuka yang dimiliki suatu node:

```bash
ros2 node info /my_turtle
```

Keluaran dikelompokkan menjadi:

- **Subscribers:** topic yang diterima oleh node;
- **Publishers:** topic yang dikirim oleh node;
- **Service Servers / Service Clients:** service yang disediakan atau dipanggil oleh node;
- **Action Servers / Action Clients:** action yang disediakan atau dipanggil oleh node.

### Topic

**Konsep.** **Topic** adalah jalur komunikasi bernama yang menggunakan pola **Publish–Subscribe**. Sebuah node *publisher* mengirimkan pesan ke sebuah topic, dan node *subscriber* yang berlangganan (*subscribe*) ke topic yang sama akan menerimanya.

Komunikasi topic bersifat **searah** (*one-way*) dan berjalan terus-menerus (*stream*), tanpa mekanisme balasan langsung. Selain itu, topic bersifat **many-to-many**: banyak node dapat mem-*publish* maupun men-*subscribe* pada satu topic yang sama secara bersamaan tanpa harus saling mengenal. Pola ini sangat cocok untuk data kontinu seperti pembacaan sensor, posisi robot, atau perintah kecepatan.

![Topic](../assets/Topic-MultiplePublisherandMultipleSubscriber.gif)

Pada Turtlesim, `turtle_teleop_key` mempublikasikan perintah gerak ke topic `/turtle1/cmd_vel`, sedangkan `turtlesim_node` men-*subscribe* topic tersebut untuk menggerakkan kura-kura.

**Perintah CLI Topic:**

- **Melihat daftar topic** (opsi `-t` menampilkan tipe pesannya):
  ```bash
  ros2 topic list
  ros2 topic list -t
  ```
- **Mengintip data yang mengalir di topic:**
  ```bash
  ros2 topic echo /turtle1/cmd_vel
  ```
  Saat tombol panah ditekan di terminal *teleop*, nilai kecepatan linear dan angular akan langsung tampil di sini.
- **Melihat info publisher dan subscriber pada suatu topic:**
  ```bash
  ros2 topic info /turtle1/cmd_vel
  ```
- **Melihat struktur tipe pesan topic:**
  Setiap topic hanya membawa satu tipe pesan dengan format `package/msg/NamaPesan`. Untuk memeriksa isi `geometry_msgs/msg/Twist`:
  ```bash
  ros2 interface show geometry_msgs/msg/Twist
  ```
  Pesan `Twist` berisi dua vektor 3D: `linear` (`x`, `y`, `z`) untuk kecepatan translasi dan `angular` (`x`, `y`, `z`) untuk kecepatan rotasi. Pada Turtlesim 2D, komponen yang digunakan adalah `linear.x` (maju/mundur) dan `angular.z` (berputar).
- **Mempublikasikan data langsung dari terminal:**
  Format umum: `ros2 topic pub <topic> <tipe> '<data_YAML>'` (perhatikan spasi setelah tanda titik dua pada format YAML).
  ```bash
  ros2 topic pub --once /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 2.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 1.8}}"
  ```
  Opsi `--once` mengirim pesan satu kali lalu berhenti. Ganti `--once` dengan `--rate 1` untuk mengirim terus-menerus setiap 1 detik sehingga kura-kura berputar membentuk lingkaran.
- **Mengukur frekuensi publikasi topic:**
  ```bash
  ros2 topic hz /turtle1/pose
  ```
  Turtlesim mempublikasikan posisinya ke `/turtle1/pose` sekitar 60 kali per detik (~60 Hz), yang akan tampil sebagai *average rate*.

#### Hands-on: Menggambar Persegi Lewat Topic

**Tujuan:** Menggerakkan kura-kura membentuk persegi dengan mem-*publish* pesan `Twist` secara bergantian (maju lalu belok), sambil memantau posisinya lewat `/turtle1/pose`.

1. **Terminal 1** — jalankan simulator:
   ```bash
   ros2 run turtlesim turtlesim_node
   ```
2. **Terminal 2** — pantau posisi kura-kura (perhatikan nilai `x`, `y`, dan `theta`):
   ```bash
   ros2 topic echo /turtle1/pose
   ```
3. **Terminal 3** — kirim satu perintah maju lalu satu perintah belok sekitar 90° (`1.57` radian):
   ```bash
   ros2 topic pub --once /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 1.5, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}"
   ros2 topic pub --once /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 1.57}}"
   ```
4. Ulangi pasangan perintah pada langkah 3 sebanyak **4 kali** secara berurutan.

**Hasil yang diharapkan:**
- Kura-kura meninggalkan jejak garis menyerupai persegi.
- Pada Terminal 2, nilai `x` dan `y` berubah saat maju, sedangkan `theta` berubah saat kura-kura berputar.

> **Coba sendiri:** Ubah `linear.x` menjadi `0.8` dan `angular.z` menjadi `2.09` (~120°), lalu ulangi 3 kali. Bentuk apa yang dihasilkan?

### Service

**Konsep.** **Service** menggunakan pola **Request–Response** (permintaan lalu jawaban), mirip pemanggilan fungsi jarak jauh atau protokol HTTP. Node **client** mengirimkan satu *request*, lalu node **server** memprosesnya dan mengembalikan satu *response*.

Berbeda dengan topic yang mengalir terus-menerus, service hanya bekerja ketika dipanggil. Satu service hanya dapat memiliki **satu server**, tetapi boleh dipanggil oleh **banyak client**. Pola ini ideal untuk tugas singkat dan sesekali, seperti mereset simulasi, mengubah parameter mode, atau meminta satu nilai perhitungan.

![Service](../assets/Service-MultipleServiceClient.gif)

**Perintah CLI Service:**

- **Melihat daftar service aktif** (tambahkan `-t` untuk menampilkan tipenya):
  ```bash
  ros2 service list
  ros2 service list -t
  ```
  Di Turtlesim terdapat service seperti `/clear`, `/reset`, `/spawn`, `/kill`, `/turtle1/set_pen`, dan `/turtle1/teleport_absolute`, serta beberapa service internal untuk parameter.
- **Melihat tipe service dan mencari service bertipe tertentu:**
  ```bash
  ros2 service type /clear
  ros2 service find std_srvs/srv/Empty
  ```
  Tipe `std_srvs/srv/Empty` berarti *request* dan *response* tidak membawa data apa pun.
- **Melihat struktur tipe service (`.srv`):**
  File `.srv` dipisahkan oleh `---`: bagian atas adalah *request*, bagian bawah adalah *response*.
  ```bash
  ros2 interface show turtlesim/srv/Spawn
  ```
  Keluaran:
  ```text
  float32 x
  float32 y
  float32 theta
  string name # Optional.
  ---
  string name
  ```
- **Memanggil service dari terminal:**
  Format umum: `ros2 service call <nama_service> <tipe_service> '<argumen_YAML>'`
  ```bash
  ros2 service call /clear std_srvs/srv/Empty
  ros2 service call /spawn turtlesim/srv/Spawn "{x: 2.0, y: 2.0, theta: 0.2, name: ''}"
  ```
  Perintah pertama menghapus seluruh jejak garis di layar, sedangkan perintah kedua memunculkan kura-kura baru (`turtle2` jika `name` dikosongkan) dan mencetak namanya sebagai *response*.

#### Hands-on: Menggambar Garis Merah dan Memunculkan Kura-kura Kedua

**Tujuan:** Mempraktikkan pemanggilan service `set_pen`, `teleport_absolute`, `spawn`, dan `kill`.

1. **Terminal 1** — jalankan simulator:
   ```bash
   ros2 run turtlesim turtlesim_node
   ```
2. **Terminal 2** — ubah warna pena `turtle1` menjadi merah dan tebal (`set_pen`):
   ```bash
   ros2 service call /turtle1/set_pen turtlesim/srv/SetPen "{r: 255, g: 0, b: 0, width: 5}"
   ```
3. Pindahkan `turtle1` ke dua titik secara berurutan (`teleport_absolute`):
   ```bash
   ros2 service call /turtle1/teleport_absolute turtlesim/srv/TeleportAbsolute "{x: 2.0, y: 8.0, theta: 0.0}"
   ros2 service call /turtle1/teleport_absolute turtlesim/srv/TeleportAbsolute "{x: 8.0, y: 8.0, theta: 3.14}"
   ```
4. Munculkan kura-kura kedua dengan nama `turtle_b` di pojok kanan bawah (`spawn`):
   ```bash
   ros2 service call /spawn turtlesim/srv/Spawn "{x: 9.0, y: 2.0, theta: 1.57, name: 'turtle_b'}"
   ```
5. Hapus `turtle_b` (`kill`), lalu bersihkan layar (`clear`):
   ```bash
   ros2 service call /kill turtlesim/srv/Kill "{name: 'turtle_b'}"
   ros2 service call /clear std_srvs/srv/Empty
   ```

**Hasil yang diharapkan:**
- Pena `turtle1` berubah merah tebal dan menggambar garis antar titik teleportasi.
- `turtle_b` muncul di layar dengan *response* `name='turtle_b'`, lalu terhapus saat `/kill` dipanggil.

> **Coba sendiri:** Panggil `/spawn` dengan `name: 'turtle_b'` dua kali berturut-turut tanpa memanggil `/kill` di antaranya. Pesan apa yang muncul pada pemanggilan kedua?

### Action

**Konsep.** **Action** dirancang untuk tugas yang membutuhkan waktu eksekusi lama—seperti navigasi menuju titik tertentu atau pergerakan lengan robot. Seperti service, action memakai model client–server, namun memiliki tiga komponen:

- **Goal:** permintaan tugas dari client (misalnya *"putar hingga sudut 1,57 radian"*);
- **Feedback:** laporan kemajuan berkala dari server selama proses berjalan (misalnya *"sisa sudut 0,8 radian"*);
- **Result:** hasil akhir yang dikirim server setelah tugas selesai.

Keunggulan utama action dibandingkan service adalah client tetap mendapat laporan perkembangan (*feedback*) di tengah proses dan **dapat membatalkan (*cancel*) tugas** sebelum selesai. Di balik layar, action dibangun di atas kombinasi topic dan service (goal, result, dan cancel memakai service; feedback dan status memakai topic).

![Action](../assets/Action-SingleActionClient.gif)

Pada Turtlesim, `/turtlesim` menyediakan action server `/turtle1/rotate_absolute`, sedangkan `/teleop_turtle` bertindak sebagai action client (tombol `G`, `B`, `V`, `C`, `D`, `E`, `R`, `T` mengirim goal rotasi, dan tombol `F` membatalkannya).

**Perintah CLI Action:**

- **Melihat daftar dan info action:**
  ```bash
  ros2 action list
  ros2 action list -t
  ros2 action info /turtle1/rotate_absolute
  ```
- **Melihat struktur tipe action (`.action`):**
  ```bash
  ros2 interface show turtlesim/action/RotateAbsolute
  ```
  Keluaran:
  ```text
  float32 theta
  ---
  float32 delta
  ---
  float32 remaining
  ```
  Urutannya adalah **goal** (`theta`), **result** (`delta`), dan **feedback** (`remaining`).
- **Mengirim goal dari terminal:**
  ```bash
  ros2 action send_goal /turtle1/rotate_absolute turtlesim/action/RotateAbsolute "{theta: 1.57}"
  ```
  Tambahkan `--feedback` untuk melihat pembaruan nilai `remaining` selama kura-kura berputar:
  ```bash
  ros2 action send_goal /turtle1/rotate_absolute turtlesim/action/RotateAbsolute "{theta: -1.57}" --feedback
  ```
  Jika selesai normal, status akhirnya adalah `SUCCEEDED`. Jika dibatalkan di tengah jalan, statusnya menjadi `CANCELED`.

#### Hands-on: Memutar Kura-kura dan Membatalkan Goal

**Tujuan:** Mengamati *feedback* serta *result* dari `rotate_absolute` dan mempraktikkan pembatalan goal.

1. **Terminal 1** — jalankan simulator:
   ```bash
   ros2 run turtlesim turtlesim_node
   ```
2. **Terminal 2** — kirim tiga goal berurutan dengan `--feedback` dan perhatikan nilai `remaining` serta `delta`:
   ```bash
   ros2 action send_goal /turtle1/rotate_absolute turtlesim/action/RotateAbsolute "{theta: 3.0}" --feedback
   ros2 action send_goal /turtle1/rotate_absolute turtlesim/action/RotateAbsolute "{theta: 0.5}" --feedback
   ros2 action send_goal /turtle1/rotate_absolute turtlesim/action/RotateAbsolute "{theta: -2.5}" --feedback
   ```
3. **Terminal 3** — jalankan `turtle_teleop_key` untuk mencoba pembatalan goal:
   ```bash
   ros2 run turtlesim turtle_teleop_key
   ```
   Tekan tombol rotasi (misalnya `R`), lalu segera tekan `F` sebelum kura-kura selesai berputar.

**Hasil yang diharapkan:**
- Pada langkah 2, nilai `remaining` turun mendekati nol selama rotasi dan diakhiri status `SUCCEEDED`.
- Pada langkah 3, putaran berhenti seketika saat tombol `F` ditekan sebagai efek pembatalan (*cancel*).

### Parameter

**Konsep.** **Parameter** adalah nilai konfigurasi yang dimiliki suatu node—seperti warna latar, batas kecepatan, atau nama *frame*—yang dapat dibaca maupun diubah saat node berjalan (*runtime*). Parameter dapat bertipe integer, float, boolean, string, maupun array/list. Secara internal, setiap node memiliki service bawaan (seperti `get_parameters` dan `set_parameters`) untuk mengelola parameternya.

**Perintah CLI Parameter:**

- **Melihat daftar parameter:**
  ```bash
  ros2 param list
  ros2 param list /turtlesim
  ```
  Node `/turtlesim` memiliki parameter `background_r`, `background_g`, `background_b`, serta `use_sim_time`.
- **Membaca nilai parameter:**
  ```bash
  ros2 param get /turtlesim background_r
  ```
  Keluaran akan menampilkan tipe dan nilainya, misalnya `Integer value is: 69`.
- **Mengubah nilai parameter saat runtime:**
  ```bash
  ros2 param set /turtlesim background_r 150
  ```
  Warna latar jendela Turtlesim langsung berubah. Perubahan via `set` bersifat sementara dan kembali ke default saat node dimulai ulang.
- **Menyimpan (dump) dan memuat (load) parameter ke/dari file YAML:**
  ```bash
  ros2 param dump /turtlesim > turtlesim.yaml
  ros2 param load /turtlesim turtlesim.yaml
  ```
- **Memuat file parameter langsung saat node dijalankan:**
  ```bash
  ros2 run turtlesim turtlesim_node --ros-args --params-file turtlesim.yaml
  ```
  Cara ini lazim digunakan pada robot sungguhan agar nilai kalibrasi dan konfigurasi tersimpan rapi di file YAML tanpa mengubah kode program.

### Interfaces (Msg, Srv, Action)

Pada sistem robot nyata, data yang dikirimkan sangat beragam. ROS 2 menyediakan **Interfaces** untuk mendefinisikan struktur data sesuai kebutuhan menggunakan tiga jenis berkas:

1. **Message (`.msg`)** — digunakan oleh **Topic**. Strukturnya mirip `struct` di C yang berisi daftar tipe data dan nama field.
   ```text
   # Point.msg
   float64 x
   float64 y
   float64 z
   ```
2. **Service (`.srv`)** — digunakan oleh **Service**. Terdiri atas dua bagian yang dipisahkan `---`: bagian atas untuk *request*, bagian bawah untuk *response*.
   ```text
   # Trigger.srv
   ---
   bool success
   string message
   ```
3. **Action (`.action`)** — digunakan oleh **Action**. Terdiri atas tiga bagian yang dipisahkan dua garis `---`: bagian atas untuk *goal*, tengah untuk *result*, dan bawah untuk *feedback*.
   ```text
   # Fibonacci.action
   int32 order
   ---
   int32[] sequence
   ---
   int32[] partial_sequence
   ```

Untuk melihat isi definisi interface apa pun yang tersedia di ROS 2 (bawaan maupun buatan sendiri), gunakan perintah `ros2 interface show`:

```bash
ros2 interface show geometry_msgs/msg/Twist
ros2 interface show turtlesim/srv/Spawn
ros2 interface show turtlesim/action/RotateAbsolute
```

### Perbandingan Topic, Service, dan Action

Tabel berikut merangkum kapan harus memilih masing-masing mekanisme komunikasi di ROS 2:

| Aspek | Topic | Service | Action |
| :--- | :--- | :--- | :--- |
| **Pola Komunikasi** | Publish–Subscribe | Request–Response | Goal, Feedback, Result |
| **Arah & Sifat** | Searah, mengalir kontinu (*stream*) | Dua arah, satu kali panggil | Dua arah, tugas berdurasi lama |
| **Jumlah Pengirim/Penerima** | Banyak publisher & banyak subscriber | Satu server, banyak client | Satu server, banyak client |
| **Feedback & Pembatalan** | Tidak ada | Tidak ada | Ada (*feedback* & *cancel*) |
| **Cocok Digunakan Untuk** | Data sensor, posisi, perintah kecepatan | Reset sistem, ubah mode, kalkulasi singkat | Navigasi, pergerakan aktuator bertahap, tugas panjang |
| **Contoh di Turtlesim** | `/turtle1/cmd_vel` | `/spawn` | `/turtle1/rotate_absolute` |
| **Perintah CLI Utama** | `ros2 topic` | `ros2 service` | `ros2 action` |

---

## Implementasi

Meskipun ROS 2 mendukung Python (`rclpy`) dan C++ (`rclcpp`), standar **Divisi Programming Banyubramanta** menggunakan **C++ (`rclcpp`)** untuk performa tinggi dan kendali *real-time*. Seluruh contoh kode pada bagian ini menggunakan `rclcpp`.

### Setup Workspace

**Workspace** adalah direktori utama tempat kita menyimpan, membangun (*build*), dan menjalankan *package* ROS 2 buatan sendiri. Buat struktur workspace standar bernama `ros2_ws`:

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws
```

Saat dibangun dengan `colcon build`, workspace akan memiliki struktur direktori sebagai berikut:

```text
ros2_ws/
├── build/      # Berisi file perantara dan objek hasil kompilasi
├── install/    # Berisi package terinstal serta script setup.bash
├── log/        # Berisi catatan log setiap eksekusi colcon
└── src/        # Berisi seluruh source code package ROS 2
    ├── package1/
    ├── package2/
    └── package3/
```

Untuk melakukan *build* seluruh *package* di workspace (pastikan Anda berada di root folder `~/ros2_ws`):

```bash
colcon build
```

Setelah proses *build* berhasil, lakukan *sourcing* agar terminal mengenali *package* dan *executable* baru di dalam workspace Anda:

```bash
source install/setup.bash
```

> **Tips:** Lakukan `source install/setup.bash` di setiap terminal baru yang akan menjalankan node dari workspace `ros2_ws` (atau tambahkan `source ~/ros2_ws/install/setup.bash` ke `~/.bashrc` setelah workspace selesai dibuat).

### Topic (Publisher & Subscriber)

Masuk ke direktori `~/ros2_ws/src`, lalu buat *package* baru bernama `pubsub`:

```bash
cd ~/ros2_ws/src
ros2 pkg create pubsub --build-type ament_cmake --dependencies rclcpp std_msgs --license Apache-2.0
```

Perintah tersebut akan menghasilkan struktur berikut:

```text
pubsub/
├── CMakeLists.txt
├── LICENSE
├── package.xml
└── src/
```

Tambahkan dua berkas sumber C++ di dalam `pubsub/src/`:

**`src/pub.cpp`**

```cpp
#include <chrono>
#include <functional>
#include <memory>
#include <string>

#include "rclcpp/rclcpp.hpp"
#include "std_msgs/msg/string.hpp"

using namespace std::chrono_literals;

class MinimalPublisher : public rclcpp::Node
{
public:
  MinimalPublisher()
  : Node("minimal_publisher"), count_(0)
  {
    publisher_ = this->create_publisher<std_msgs::msg::String>("topic", 10);
    timer_ = this->create_wall_timer(
      500ms, std::bind(&MinimalPublisher::timer_callback, this));
  }

private:
  void timer_callback()
  {
    auto message = std_msgs::msg::String();
    message.data = "Hello, world! " + std::to_string(count_++);
    RCLCPP_INFO(this->get_logger(), "Publishing: '%s'", message.data.c_str());
    publisher_->publish(message);
  }

  rclcpp::TimerBase::SharedPtr timer_;
  rclcpp::Publisher<std_msgs::msg::String>::SharedPtr publisher_;
  size_t count_;
};

int main(int argc, char * argv[])
{
  rclcpp::init(argc, argv);
  rclcpp::spin(std::make_shared<MinimalPublisher>());
  rclcpp::shutdown();
  return 0;
}
```

**`src/sub.cpp`**

```cpp
#include <memory>

#include "rclcpp/rclcpp.hpp"
#include "std_msgs/msg/string.hpp"

using std::placeholders::_1;

class MinimalSubscriber : public rclcpp::Node
{
public:
  MinimalSubscriber()
  : Node("minimal_subscriber")
  {
    subscription_ = this->create_subscription<std_msgs::msg::String>(
      "topic", 10, std::bind(&MinimalSubscriber::topic_callback, this, _1));
  }

private:
  void topic_callback(const std_msgs::msg::String & msg) const
  {
    RCLCPP_INFO(this->get_logger(), "I heard: '%s'", msg.data.c_str());
  }

  rclcpp::Subscription<std_msgs::msg::String>::SharedPtr subscription_;
};

int main(int argc, char * argv[])
{
  rclcpp::init(argc, argv);
  rclcpp::spin(std::make_shared<MinimalSubscriber>());
  rclcpp::shutdown();
  return 0;
}
```

Lengkapi `pubsub/CMakeLists.txt` agar kedua *executable* dikompilasi dan diinstal dengan benar:

```cmake
cmake_minimum_required(VERSION 3.8)
project(pubsub)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

find_package(ament_cmake REQUIRED)
find_package(rclcpp REQUIRED)
find_package(std_msgs REQUIRED)

add_executable(pub src/pub.cpp)
ament_target_dependencies(pub rclcpp std_msgs)

add_executable(sub src/sub.cpp)
ament_target_dependencies(sub rclcpp std_msgs)

install(TARGETS
  pub
  sub
  DESTINATION lib/${PROJECT_NAME}
)

ament_package()
```

Kembali ke direktori root workspace (`~/ros2_ws`), lakukan *build* dan *sourcing*:

```bash
cd ~/ros2_ws
colcon build
source install/setup.bash
```

Jalankan publisher dan subscriber pada dua terminal terpisah (pastikan keduanya sudah menjalankan `source install/setup.bash`):

```bash
# Terminal 1
ros2 run pubsub pub
```

```bash
# Terminal 2
ros2 run pubsub sub
```

### Service & Custom Interface

Untuk membuat pesan, service, atau action buatan sendiri, praktik terbaik di ROS 2 adalah menempatkannya dalam satu *package* khusus interface.

#### 1. Membuat Package `interfaces`

Buat *package* `interfaces` di dalam `~/ros2_ws/src`:

```bash
cd ~/ros2_ws/src
ros2 pkg create interfaces --build-type ament_cmake --dependencies std_msgs rosidl_default_generators --license Apache-2.0
```

Di dalam `~/ros2_ws/src/interfaces`, buat folder `srv` lalu buat file `srv/Add.srv`:

```srv
int16 a
int16 b
---
int16 sum
```

Pastikan `interfaces/package.xml` memiliki deklarasi *generator* dan *runtime* interface berikut (tambahkan tag yang belum ada):

```xml
<buildtool_depend>rosidl_default_generators</buildtool_depend>
<exec_depend>rosidl_default_runtime</exec_depend>
<member_of_group>rosidl_interface_packages</member_of_group>
```

Perbarui `interfaces/CMakeLists.txt` untuk mendaftarkan `srv/Add.srv`:

```cmake
cmake_minimum_required(VERSION 3.8)
project(interfaces)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

find_package(ament_cmake REQUIRED)
find_package(std_msgs REQUIRED)
find_package(rosidl_default_generators REQUIRED)

rosidl_generate_interfaces(${PROJECT_NAME}
  "srv/Add.srv"
  DEPENDENCIES std_msgs
)

ament_package()
```

Lakukan *build* dan *sourcing* dari root workspace:

```bash
cd ~/ros2_ws
colcon build
source install/setup.bash
```

Anda dapat memverifikasi bahwa interface telah terdaftarkan dengan `ros2 interface show interfaces/srv/Add`.

#### 2. Membuat Package `calculator`

Buat *package* `calculator` di dalam `~/ros2_ws/src` yang bergantung pada `rclcpp` dan `interfaces`:

```bash
cd ~/ros2_ws/src
ros2 pkg create calculator --build-type ament_cmake --dependencies rclcpp interfaces --license Apache-2.0
```

Tambahkan dua berkas sumber berikut ke dalam `calculator/src/`:

**`src/server.cpp`**

```cpp
#include <memory>

#include "rclcpp/rclcpp.hpp"
#include "interfaces/srv/add.hpp"

void add(
  const std::shared_ptr<interfaces::srv::Add::Request> req,
  std::shared_ptr<interfaces::srv::Add::Response> res)
{
  res->sum = req->a + req->b;
  RCLCPP_INFO(
    rclcpp::get_logger("rclcpp"),
    "Requested %d + %d, Responded %d",
    req->a, req->b, res->sum);
}

int main(int argc, char ** argv)
{
  rclcpp::init(argc, argv);

  std::shared_ptr<rclcpp::Node> node = rclcpp::Node::make_shared("add_server");
  rclcpp::Service<interfaces::srv::Add>::SharedPtr server =
    node->create_service<interfaces::srv::Add>("add", &add);

  RCLCPP_INFO(rclcpp::get_logger("rclcpp"), "Ready to add two integers.");

  rclcpp::spin(node);
  rclcpp::shutdown();
  return 0;
}
```

**`src/client.cpp`**

```cpp
#include <chrono>
#include <cstdlib>
#include <memory>

#include "rclcpp/rclcpp.hpp"
#include "interfaces/srv/add.hpp"

using namespace std::chrono_literals;

int main(int argc, char ** argv)
{
  rclcpp::init(argc, argv);

  if (argc != 3) {
    RCLCPP_INFO(rclcpp::get_logger("rclcpp"), "Usage: ros2 run calculator client <a> <b>");
    rclcpp::shutdown();
    return 1;
  }

  std::shared_ptr<rclcpp::Node> node = rclcpp::Node::make_shared("add_client");
  rclcpp::Client<interfaces::srv::Add>::SharedPtr client =
    node->create_client<interfaces::srv::Add>("add");

  auto req = std::make_shared<interfaces::srv::Add::Request>();
  req->a = std::atoi(argv[1]);
  req->b = std::atoi(argv[2]);

  while (!client->wait_for_service(1s)) {
    if (!rclcpp::ok()) {
      RCLCPP_ERROR(node->get_logger(), "Terminated while waiting for service.");
      return -1;
    }
    RCLCPP_INFO(node->get_logger(), "Waiting for service...");
  }

  auto res = client->async_send_request(req);

  if (rclcpp::spin_until_future_complete(node, res) == rclcpp::FutureReturnCode::SUCCESS) {
    RCLCPP_INFO(node->get_logger(), "Sum: %d", res.get()->sum);
  } else {
    RCLCPP_ERROR(node->get_logger(), "Failed to call service.");
  }

  rclcpp::shutdown();
  return 0;
}
```

Lengkapi `calculator/CMakeLists.txt`:

```cmake
cmake_minimum_required(VERSION 3.8)
project(calculator)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

find_package(ament_cmake REQUIRED)
find_package(rclcpp REQUIRED)
find_package(interfaces REQUIRED)

add_executable(server src/server.cpp)
ament_target_dependencies(server rclcpp interfaces)

add_executable(client src/client.cpp)
ament_target_dependencies(client rclcpp interfaces)

install(TARGETS
  server
  client
  DESTINATION lib/${PROJECT_NAME}
)

ament_package()
```

Lakukan *build*, *sourcing*, lalu jalankan `server` dan `client` di dua terminal berbeda:

```bash
cd ~/ros2_ws
colcon build
source install/setup.bash
```

```bash
# Terminal 1
ros2 run calculator server
```

```bash
# Terminal 2
ros2 run calculator client 2 3
```

### Action

#### 1. Menambahkan `Fibonacci.action` ke Package `interfaces`

Di dalam `~/ros2_ws/src/interfaces`, buat folder baru bernama `action`, lalu buat file `action/Fibonacci.action`:

```action
int32 order
---
int32[] sequence
---
int32[] partial_sequence
```

Daftarkan file action tersebut di `interfaces/CMakeLists.txt`:

```cmake
rosidl_generate_interfaces(${PROJECT_NAME}
  "srv/Add.srv"
  "action/Fibonacci.action"  # Tambahkan ini
  DEPENDENCIES std_msgs
)
```

*Build* ulang dan *source* workspace agar header `interfaces/action/fibonacci.hpp` tersedia sebelum mengompilasi *package* `fibonacci`:

```bash
cd ~/ros2_ws
colcon build
source install/setup.bash
```

#### 2. Membuat Package `fibonacci`

Buat *package* `fibonacci` di dalam `~/ros2_ws/src`:

```bash
cd ~/ros2_ws/src
ros2 pkg create fibonacci --build-type ament_cmake --dependencies rclcpp rclcpp_action rclcpp_components interfaces --license Apache-2.0
```

Tambahkan kedua berkas sumber berikut ke dalam `fibonacci/src/`:

**`src/server.cpp`**

```cpp
#include <functional>
#include <memory>
#include <thread>

#include "rclcpp/rclcpp.hpp"
#include "rclcpp_action/rclcpp_action.hpp"
#include "rclcpp_components/register_node_macro.hpp"
#include "interfaces/action/fibonacci.hpp"

namespace action_tutorials_cpp
{
class FibonacciActionServer : public rclcpp::Node
{
public:
  using Fibonacci = interfaces::action::Fibonacci;
  using GoalHandleFibonacci = rclcpp_action::ServerGoalHandle<Fibonacci>;

  explicit FibonacciActionServer(const rclcpp::NodeOptions & options = rclcpp::NodeOptions())
  : Node("fibonacci_action_server", options)
  {
    using namespace std::placeholders;

    this->action_server_ = rclcpp_action::create_server<Fibonacci>(
      this,
      "fibonacci",
      std::bind(&FibonacciActionServer::handle_goal, this, _1, _2),
      std::bind(&FibonacciActionServer::handle_cancel, this, _1),
      std::bind(&FibonacciActionServer::handle_accepted, this, _1));
  }

private:
  rclcpp_action::Server<Fibonacci>::SharedPtr action_server_;

  rclcpp_action::GoalResponse handle_goal(
    const rclcpp_action::GoalUUID & uuid,
    std::shared_ptr<const Fibonacci::Goal> goal)
  {
    RCLCPP_INFO(this->get_logger(), "Received goal request with order %d", goal->order);
    (void)uuid;
    return rclcpp_action::GoalResponse::ACCEPT_AND_EXECUTE;
  }

  rclcpp_action::CancelResponse handle_cancel(
    const std::shared_ptr<GoalHandleFibonacci> goal_handle)
  {
    RCLCPP_INFO(this->get_logger(), "Received request to cancel goal");
    (void)goal_handle;
    return rclcpp_action::CancelResponse::ACCEPT;
  }

  void handle_accepted(const std::shared_ptr<GoalHandleFibonacci> goal_handle)
  {
    using namespace std::placeholders;
    std::thread{std::bind(&FibonacciActionServer::execute, this, _1), goal_handle}.detach();
  }

  void execute(const std::shared_ptr<GoalHandleFibonacci> goal_handle)
  {
    RCLCPP_INFO(this->get_logger(), "Executing goal");
    rclcpp::Rate loop_rate(1);
    const auto goal = goal_handle->get_goal();
    auto feedback = std::make_shared<Fibonacci::Feedback>();
    auto & sequence = feedback->partial_sequence;
    sequence.push_back(0);
    sequence.push_back(1);
    auto result = std::make_shared<Fibonacci::Result>();

    for (int i = 1; (i < goal->order) && rclcpp::ok(); ++i) {
      if (goal_handle->is_canceling()) {
        result->sequence = sequence;
        goal_handle->canceled(result);
        RCLCPP_INFO(this->get_logger(), "Goal canceled");
        return;
      }

      sequence.push_back(sequence[i] + sequence[i - 1]);
      goal_handle->publish_feedback(feedback);
      RCLCPP_INFO(this->get_logger(), "Publish feedback");

      loop_rate.sleep();
    }

    if (rclcpp::ok()) {
      result->sequence = sequence;
      goal_handle->succeed(result);
      RCLCPP_INFO(this->get_logger(), "Goal succeeded");
    }
  }
};

}  // namespace action_tutorials_cpp

RCLCPP_COMPONENTS_REGISTER_NODE(action_tutorials_cpp::FibonacciActionServer)
```

**`src/client.cpp`**

```cpp
#include <functional>
#include <future>
#include <memory>
#include <sstream>
#include <string>

#include "interfaces/action/fibonacci.hpp"

#include "rclcpp/rclcpp.hpp"
#include "rclcpp_action/rclcpp_action.hpp"
#include "rclcpp_components/register_node_macro.hpp"

namespace action_tutorials_cpp
{
class FibonacciActionClient : public rclcpp::Node
{
public:
  using Fibonacci = interfaces::action::Fibonacci;
  using GoalHandleFibonacci = rclcpp_action::ClientGoalHandle<Fibonacci>;

  explicit FibonacciActionClient(const rclcpp::NodeOptions & options)
  : Node("fibonacci_action_client", options)
  {
    this->client_ptr_ = rclcpp_action::create_client<Fibonacci>(
      this,
      "fibonacci");

    this->timer_ = this->create_wall_timer(
      std::chrono::milliseconds(500),
      std::bind(&FibonacciActionClient::send_goal, this));
  }

  void send_goal()
  {
    using namespace std::placeholders;

    this->timer_->cancel();

    if (!this->client_ptr_->wait_for_action_server()) {
      RCLCPP_ERROR(this->get_logger(), "Action server not available after waiting");
      rclcpp::shutdown();
      return;
    }

    auto goal_msg = Fibonacci::Goal();
    goal_msg.order = 10;

    RCLCPP_INFO(this->get_logger(), "Sending goal");

    auto send_goal_options = rclcpp_action::Client<Fibonacci>::SendGoalOptions();
    send_goal_options.goal_response_callback =
      std::bind(&FibonacciActionClient::goal_response_callback, this, _1);
    send_goal_options.feedback_callback =
      std::bind(&FibonacciActionClient::feedback_callback, this, _1, _2);
    send_goal_options.result_callback =
      std::bind(&FibonacciActionClient::result_callback, this, _1);
    this->client_ptr_->async_send_goal(goal_msg, send_goal_options);
  }

private:
  rclcpp_action::Client<Fibonacci>::SharedPtr client_ptr_;
  rclcpp::TimerBase::SharedPtr timer_;

  void goal_response_callback(const GoalHandleFibonacci::SharedPtr & goal_handle)
  {
    if (!goal_handle) {
      RCLCPP_ERROR(this->get_logger(), "Goal was rejected by server");
    } else {
      RCLCPP_INFO(this->get_logger(), "Goal accepted by server, waiting for result");
    }
  }

  void feedback_callback(
    GoalHandleFibonacci::SharedPtr,
    const std::shared_ptr<const Fibonacci::Feedback> feedback)
  {
    std::stringstream ss;
    ss << "Next number in sequence received: ";
    for (auto number : feedback->partial_sequence) {
      ss << number << " ";
    }
    RCLCPP_INFO(this->get_logger(), "%s", ss.str().c_str());
  }

  void result_callback(const GoalHandleFibonacci::WrappedResult & result)
  {
    switch (result.code) {
      case rclcpp_action::ResultCode::SUCCEEDED:
        break;
      case rclcpp_action::ResultCode::ABORTED:
        RCLCPP_ERROR(this->get_logger(), "Goal was aborted");
        return;
      case rclcpp_action::ResultCode::CANCELED:
        RCLCPP_ERROR(this->get_logger(), "Goal was canceled");
        return;
      default:
        RCLCPP_ERROR(this->get_logger(), "Unknown result code");
        return;
    }
    std::stringstream ss;
    ss << "Result received: ";
    for (auto number : result.result->sequence) {
      ss << number << " ";
    }
    RCLCPP_INFO(this->get_logger(), "%s", ss.str().c_str());
    rclcpp::shutdown();
  }
};

}  // namespace action_tutorials_cpp

RCLCPP_COMPONENTS_REGISTER_NODE(action_tutorials_cpp::FibonacciActionClient)
```

Lengkapi `fibonacci/CMakeLists.txt`:

```cmake
cmake_minimum_required(VERSION 3.8)
project(fibonacci)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

find_package(ament_cmake REQUIRED)
find_package(interfaces REQUIRED)
find_package(rclcpp REQUIRED)
find_package(rclcpp_action REQUIRED)
find_package(rclcpp_components REQUIRED)

add_library(action_server SHARED
  src/server.cpp)
target_include_directories(action_server PRIVATE
  $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
  $<INSTALL_INTERFACE:include>)
ament_target_dependencies(action_server
  "interfaces"
  "rclcpp"
  "rclcpp_action"
  "rclcpp_components")
rclcpp_components_register_node(
  action_server
  PLUGIN "action_tutorials_cpp::FibonacciActionServer"
  EXECUTABLE server)
install(TARGETS
  action_server
  ARCHIVE DESTINATION lib
  LIBRARY DESTINATION lib
  RUNTIME DESTINATION bin)

add_library(action_client SHARED
  src/client.cpp)
target_include_directories(action_client PRIVATE
  $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
  $<INSTALL_INTERFACE:include>)
ament_target_dependencies(action_client
  "interfaces"
  "rclcpp"
  "rclcpp_action"
  "rclcpp_components")
rclcpp_components_register_node(
  action_client
  PLUGIN "action_tutorials_cpp::FibonacciActionClient"
  EXECUTABLE client)
install(TARGETS
  action_client
  ARCHIVE DESTINATION lib
  LIBRARY DESTINATION lib
  RUNTIME DESTINATION bin)

ament_package()
```

Lakukan *build*, *sourcing*, lalu jalankan `server` dan `client`:

```bash
cd ~/ros2_ws
colcon build
source install/setup.bash
```

```bash
# Terminal 1
ros2 run fibonacci server
```

```bash
# Terminal 2
ros2 run fibonacci client
```

---

## Tugas

Buatlah sebuah *package* ROS 2 bernama **`controller`** yang berisi sebuah node untuk membaca input dari **joystick Xbox** dan mengirimkan perintah pergerakan **`x`**, **`y`**, **`depth`**, dan **`yaw`** ke topic **`/cmd_vel`**. Peserta dibebaskan menambahkan perintah lain yang relevan dengan sistem AUV/ROV (seperti *pitch*, *roll*, *arming*, atau mode kendali).

Untuk membaca input joystick Xbox di ROS 2 Jazzy, gunakan package **`joy`**:

```bash
sudo apt install ros-jazzy-joy
```

Dokumentasi resmi package `joy` dapat dilihat di [ROS Index — joy](https://index.ros.org/p/joy/#jazzy).

### Ekspektasi Hasil

- Struktur *package* `controller` tersusun rapi sesuai konvensi ROS 2 (`package.xml`, `CMakeLists.txt`, `src/`).
- *Package* dapat di-*build* tanpa error menggunakan `colcon build`.
- Keluaran perintah pada topic `/cmd_vel` dapat dijalankan dan diverifikasi melalui `ros2 topic echo /cmd_vel`.

---

## Referensi

- [ROS 2 Jazzy — Beginner: CLI Tools](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools.html)
- [ROS 2 Jazzy — Beginner: Client Libraries](https://docs.ros.org/en/jazzy/Tutorials/Beginner-Client-Libraries.html)
- [ROS 2 Official Examples](https://github.com/ros2/examples/)
- [ROS Index — joy Package](https://index.ros.org/p/joy/#jazzy)
