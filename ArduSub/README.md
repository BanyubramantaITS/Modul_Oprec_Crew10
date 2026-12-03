# ArduSub, QGroundControl, dan MAVROS

Di materi Arsitektur kalian sudah tahu bahwa robot kita punya dua "otak": **Pixhawk** yang menjaga robot tetap stabil dan aman, dan **mini PC** yang berpikir dan mengambil keputusan. Di materi ini kita membahas tiga alat yang menghubungkan keduanya:

- **ArduSub**: firmware yang berjalan di Pixhawk.
- **QGroundControl (QGC)**: aplikasi di laptop untuk mengatur dan memantau Pixhawk.
- **MAVROS**: jembatan antara Pixhawk dan ROS2 di mini PC.

Sebaiknya kalian sudah membaca materi **Linux dan Git**, **ROS2**, dan **Arsitektur** lebih dulu.

## Daftar Isi
- [Definisi](#definisi)
  - [Apa Itu ArduSub](#apa-itu-ardusub)
  - [Apa Itu QGroundControl](#apa-itu-qgroundcontrol)
  - [Bagaimana Ketiganya Terhubung](#bagaimana-ketiganya-terhubung)
- [Instalasi](#instalasi)
  - [Install QGroundControl](#install-qgroundcontrol)
  - [Install MAVROS](#install-mavros)
- [Setup ArduSub di QGroundControl](#setup-ardusub-di-qgroundcontrol)
  - [1. Firmware](#1-firmware)
  - [2. Frame](#2-frame)
  - [3. Sensor](#3-sensor)
  - [4. Joystick](#4-joystick)
  - [5. Motor](#5-motor)
  - [6. Safety (Failsafe)](#6-safety-failsafe)
  - [7. Flight Mode](#7-flight-mode)
  - [8. Parameter](#8-parameter)
- [Menjalankan MAVROS](#menjalankan-mavros)
  - [Koneksi ke Pixhawk](#koneksi-ke-pixhawk)
  - [Verifikasi](#verifikasi)
  - [QGC dan MAVROS Bersamaan](#qgc-dan-mavros-bersamaan)
- [Implementasi](#implementasi)
  - [Membaca Telemetri](#membaca-telemetri)
  - [Arming dan Ganti Mode](#arming-dan-ganti-mode)
  - [Menggerakkan Robot dengan RC Override](#menggerakkan-robot-dengan-rc-override)
  - [MAVLink Bridge Node](#mavlink-bridge-node)
- [Tanpa Pixhawk: SITL dan Mock](#tanpa-pixhawk-sitl-dan-mock)
  - [Opsi 1: ArduSub SITL (Pixhawk Virtual)](#opsi-1-ardusub-sitl-pixhawk-virtual)
  - [Opsi 2: Fake Pixhawk (Mock Node)](#opsi-2-fake-pixhawk-mock-node)
  - [Perbandingan](#perbandingan)
- [Troubleshooting](#troubleshooting)
- [Tugas](#tugas)
- [Referensi](#referensi)

## Definisi

### Apa Itu ArduSub
**ArduSub** adalah firmware untuk kendaraan bawah air (ROV/AUV), bagian dari proyek open-source **ArduPilot**. Firmware ini di-*flash* ke dalam memori Pixhawk, dan sejak saat itu Pixhawk menjalankan semua tugas yang kita bahas di materi Arsitektur: membaca sensor, estimasi orientasi, stabilisasi, motor mixing, dan failsafe.

Poin penting:

- Kalian **tidak menulis kode** untuk ArduSub. Perilakunya diatur lewat **parameter** (nilai-nilai pengaturan) yang diubah dari QGC.
- Firmware ada di memori internal Pixhawk, **bukan** di SD card (SD card hanya untuk log).
- Satu Pixhawk bisa diisi firmware berbeda (ArduCopter, ArduPlane, ArduSub, dst). Pastikan yang terpasang memang **ArduSub**.

### Apa Itu QGroundControl
**QGroundControl (QGC)** adalah **Ground Control Station (GCS)**, yaitu aplikasi di laptop operator untuk berkomunikasi dengan Pixhawk lewat MAVLink. Kegunaannya:

| Fungsi | Contoh |
|---|---|
| Setup | Flash firmware, pilih frame, kalibrasi sensor, atur failsafe |
| Monitoring | Melihat orientasi, kedalaman, baterai, pesan error dari Pixhawk |
| Kontrol | Arm/disarm, ganti flight mode, mengendalikan dengan joystick |

QGC dipakai untuk **konfigurasi dan pemantauan**, sedangkan keputusan otomatis (misalnya deteksi gate lalu mendekatinya) dikerjakan oleh ROS2 di mini PC lewat MAVROS.

### Bagaimana Ketiganya Terhubung
Ini bagian yang sering membingungkan. Pixhawk hanya punya satu port USB/serial ke mini PC, dan **satu port serial hanya bisa dipakai satu program pada satu waktu**. Karena itu ada dua situasi:

**1. Saat setup (di darat, pertama kali)**: laptop memakai QGC langsung ke Pixhawk lewat kabel USB.

```
Laptop (QGC) ──USB──► Pixhawk (ArduSub)
```

**2. Saat operasi (robot berjalan)**: Pixhawk terhubung ke mini PC, dan **MAVROS yang memegang port**. MAVROS lalu meneruskan (*forward*) pesan MAVLink ke QGC lewat jaringan (tether/Wi-Fi), sehingga QGC tetap bisa memantau.

```
Pixhawk ──USB/serial──► MAVROS ◄──► node ROS2 lain
                           │
                           └──UDP (jaringan)──► Laptop (QGC)
```

Ingat aturannya: **jangan sambungkan QGC dan MAVROS ke port serial yang sama secara bersamaan.** Salah satunya akan gagal atau error. Cara menyambungkannya dengan benar ada di bagian [QGC dan MAVROS Bersamaan](#qgc-dan-mavros-bersamaan).

## Instalasi

### Install QGroundControl
Instal di **laptop** kalian (Ubuntu 24.04). Langkah ini mengikuti dokumentasi resmi QGC.

**1. Persiapan (sekali saja)**

```bash
sudo usermod -aG dialout "$(id -un)"          # izin akses port serial (tanpa ini muncul Permission denied)
sudo systemctl mask --now ModemManager.service  # ModemManager sering "merebut" port serial USB
sudo apt install -y libfuse2 libxcb-xinerama0 libxkbcommon-x11-0 libxcb-cursor0
```

Setelah itu **logout lalu login kembali** supaya perubahan group `dialout` berlaku (ini sudah kita bahas di materi Linux, Part 7).

**2. Download dan jalankan**

1. Unduh file AppImage dari halaman [Download and Install QGroundControl](https://docs.qgroundcontrol.com/master/en/qgc-user-guide/getting_started/download_and_install.html).
2. Beri izin execute lalu jalankan:

```bash
chmod +x QGroundControl-<arch>.AppImage
./QGroundControl-<arch>.AppImage
```

Ganti `<arch>` sesuai nama file yang kalian unduh (misalnya `x86_64`).

### Install MAVROS
Instal di **mini PC** (atau laptop kalian untuk latihan), setelah ROS2 Jazzy terpasang:

```bash
sudo apt update
sudo apt install ros-jazzy-mavros ros-jazzy-mavros-extras -y
sudo ros2 run mavros install_geographiclib_datasets.sh
```

Perintah terakhir **wajib**. MAVROS memerlukan dataset GeographicLib, dan tanpa itu `mavros_node` akan langsung berhenti saat dijalankan.

Pastikan juga user kalian sudah masuk group `dialout` (lihat langkah instalasi QGC di atas).

## Setup ArduSub di QGroundControl

Bagian ini dilakukan **sekali saat hardware baru**, atau setiap ada perubahan besar (ganti Pixhawk, ganti susunan thruster). Semua langkah dilakukan dari QGC dengan Pixhawk tersambung langsung ke laptop lewat USB.

Buka menu QGC (ikon **Q** di kiri atas), pilih **Vehicle Setup**. Di sebelah kiri ada tab: Summary, Firmware, Frame, Sensors, Joystick, Motors, Safety, Parameters, dan lainnya. Tab yang berwarna **merah** berarti masih perlu dikonfigurasi.

> **Sebelum mulai:** pastikan MAVROS **tidak sedang berjalan**, supaya port serial tidak direbut.

### 1. Firmware
1. **Simpan parameter lama** dulu kalau Pixhawk sudah pernah dipakai (tab Parameters, menu Tools, Save to file).
2. Buka tab **Firmware**, lalu colokkan Pixhawk lewat USB.
3. Pilih **ArduPilot Flight Stack**, lalu pilih **ArduSub** dengan versi **Stable** (versi Beta/Dev hanya untuk pengembang).
4. Tunggu proses upload selesai. Pixhawk akan reboot dan otomatis tersambung ke QGC.
5. Cek versi di tab **Summary**.

> **Catatan Pixhawk 2.4.8:** board ini sering merupakan *clone* dari Pixhawk 1. Biasanya QGC mengenalinya sebagai Pixhawk 1 dan ArduSub bisa dipasang normal, tapi clone kadang bermasalah saat update firmware. Kalau gagal atau Pixhawk tidak bisa tersambung setelah flash, jangan diulang-ulang sembarangan, tanyakan ke senior (kadang perlu memilih varian firmware yang berbeda, misalnya `fmuv3`).

### 2. Frame
**Frame** adalah susunan thruster robot (jumlah dan arah thruster). ArduSub memakai informasi ini untuk **motor mixing**: mengubah perintah "maju" atau "naik" menjadi nilai tiap thruster.

1. Buka tab **Frame**.
2. Pilih frame yang sesuai dengan susunan thruster robot kita (default ArduSub adalah *Vectored* dengan 6 thruster).
3. **Reboot** Pixhawk agar pilihan tersimpan.

Frame yang salah membuat robot bergerak tidak sesuai perintah (maju malah berputar), jadi pastikan sama dengan hardware yang sebenarnya.

### 3. Sensor
Buka tab **Sensors**, lalu kalibrasi:

| Sensor | Kegunaan | Catatan |
|---|---|---|
| Compass | Arah hadap robot (heading) | Jauhkan dari logam/magnet saat kalibrasi |
| Gyroscope | Kecepatan rotasi | Robot diam saat kalibrasi |
| Accelerometer | Orientasi terhadap gravitasi | Ikuti instruksi posisi robot (beberapa sisi) |
| Level Horizon | Menentukan posisi "datar" | Letakkan robot di permukaan datar |
| Pressure | Sensor kedalaman (depth) | Lakukan di permukaan, sebelum diselamkan |

Tab Sensors akan berhenti merah setelah semua selesai. Sensor kedalaman (pressure) wajib ada untuk mode yang menahan kedalaman, dan itu yang membuat robot tidak mudah "turun sendiri".

### 4. Joystick
Joystick/gamepad (misalnya Xbox) tersambung ke **laptop** dan dibaca oleh QGC.

1. Buka tab **Joystick**. Kalau tab merah, lakukan **Calibrate** (ikuti instruksi menggerakkan tiap axis).
2. Atur fungsi tombol (arm/disarm, ganti mode, lampu, dsb). Setiap tombol bisa punya satu fungsi utama dan satu fungsi "shift".
3. Aktifkan joystick di pengaturan, lalu coba gerakkan dan lihat responsnya.

Ini adalah cara kontrol **teleop** paling sederhana tanpa ROS2 sama sekali. Di materi Arsitektur, jalur yang kita bangun lewat Joy Node dan MAVLink Bridge Node adalah versi ROS2 dari hal yang sama.

### 5. Motor
Arah putar tiap motor bergantung pada cara merakit dan memasang kabel, jadi harus diuji.

1. Buka tab **Motors**.
2. Baca instruksi di halaman itu, lalu **arm** robot dengan switch di halaman tersebut.
3. Gerakkan slider tiap motor sedikit dan lihat arah dorongannya. Atau pakai **Auto-Detect Directions** kalau tersedia.
4. Koreksi arah yang terbalik lewat pengaturan di halaman yang sama.
5. Uji dengan joystick: gerakkan axis *vertical* ke atas, thruster yang bertugas vertikal harus mendorong air ke **bawah**.

> **PERINGATAN KESELAMATAN:** thruster berputar cepat dan bisa melukai. Lakukan uji ini dengan robot **tertahan kuat** dan tangan/kabel menjauh dari baling-baling. Jangan menjalankan thruster terlalu lama **di udara** karena thruster didinginkan oleh air.

### 6. Safety (Failsafe)
Failsafe adalah tindakan otomatis Pixhawk ketika terjadi masalah. Atur di tab **Safety**:

| Kejadian | Parameter | Pilihan |
|---|---|---|
| Heartbeat GCS hilang | `FS_GCS_ENABLE` | Disabled, Warn only, Disarm, Depth hold, Surface |
| Kebocoran | `FS_LEAK_ENABLE` | Disabled, Warn only, Surface |
| Tekanan internal tinggi | `FS_PRESS_ENABLE` | Warn only atau lainnya (batas di `FS_PRESS_MAX`) |
| Suhu internal tinggi | `FS_TEMP_ENABLE` | Warn only atau lainnya (batas di `FS_TEMP_MAX`) |
| Baterai rendah | Diatur di halaman Safety | Nama parameter berbeda antar versi firmware |

Timeout failsafe heartbeat GCS diatur oleh `FS_GCS_TIMEOUT` (default 5 detik).

Beberapa catatan:

- Failsafe GCS memantau **heartbeat dari ground station**. Kalau suatu saat robot dioperasikan tanpa QGC (hanya MAVROS), tanyakan ke senior bagaimana tim mengaturnya.
- **Uji failsafe di darat** dengan sengaja memutus koneksi, jangan menunggu kejadian sungguhan di dalam air.
- Nilai default belum tentu cocok dengan robot kita. Setiap parameter di sini perlu disepakati bersama tim.

### 7. Flight Mode
Flight mode menentukan seberapa banyak bantuan yang diberikan ArduSub. Nama mode di MAVROS (yang dipakai saat memanggil service) adalah nama aslinya di firmware:

| Mode (nama di MAVROS) | Fungsi | Membutuhkan |
|---|---|---|
| `MANUAL` | Kendali langsung tanpa stabilisasi | - |
| `STABILIZE` | Orientasi (roll/pitch) distabilkan, kedalaman manual | - |
| `ACRO` | Kendali berbasis kecepatan putar | - |
| `ALT_HOLD` | Stabilize + menahan kedalaman otomatis (di QGC dikenal sebagai Depth Hold) | Sensor kedalaman |
| `POSHOLD` | Menahan posisi | Sumber posisi (mis. DVL/USBL) |
| `GUIDED` | Bergerak ke posisi/kecepatan yang dikirim lewat MAVLink | Posisi dan kedalaman |
| `AUTO` | Menjalankan misi | Posisi dan kedalaman |
| `SURFACE` | Naik ke permukaan | - |

Hal yang perlu diingat: **tidak semua mode tersedia** untuk robot kita. Mode yang butuh data posisi (`POSHOLD`, `GUIDED`, `AUTO`) tidak bisa dipakai kalau tidak ada sensor posisi bawah air. Untuk robot dengan sensor kedalaman saja, mode yang realistis adalah `MANUAL`, `STABILIZE`, `ACRO`, dan `ALT_HOLD`.

### 8. Parameter
Hampir semua pengaturan di atas hanyalah **parameter**. Tab **Parameters** menampilkan semuanya, lengkap dengan kolom pencarian.

- Gunakan **Tools > Save to file** untuk mem-backup parameter, dan **Load from file** untuk memulihkannya.
- **Simpan file parameter robot yang sudah bekerja baik** (misalnya di repo tim). Ini penyelamat saat Pixhawk di-reset atau diganti.
- Sebagian parameter baru berlaku setelah reboot.
- Parameter yang sering disentuh: `FRAME_CONFIG`, `FS_*` (failsafe), dan `RCMAP_*` (pemetaan channel kontrol).

## Menjalankan MAVROS

### Koneksi ke Pixhawk
Colokkan Pixhawk ke mini PC (atau laptop), lalu cek apakah portnya terdeteksi:

```bash
lsusb                    # Pixhawk harus muncul sebagai perangkat USB
ls /dev/ttyACM*          # biasanya /dev/ttyACM0
```

Jalankan MAVROS memakai launch file untuk ArduPilot (`apm.launch`):

```bash
ros2 launch mavros apm.launch fcu_url:=/dev/ttyACM0:115200
```

| Argumen | Arti |
|---|---|
| `fcu_url` | Alamat Pixhawk (Flight Control Unit). Format `/dev/ttyACM0:baudrate` untuk serial/USB. Default `/dev/ttyACM0:57600` |
| `gcs_url` | Ke mana MAVROS meneruskan pesan untuk ground station (QGC). Default kosong (tidak meneruskan) |
| `tgt_system`, `tgt_component` | ID tujuan Pixhawk, default `1` dan `1` |

Untuk koneksi USB angka baudrate biasanya tidak berpengaruh. Kalau memakai port TELEM, baudrate harus sama dengan pengaturan serial di Pixhawk.

### Verifikasi
Di terminal lain:

```bash
ros2 topic list | grep mavros          # topic MAVROS harus bermunculan
ros2 topic echo /mavros/state          # lihat nilai connected
```

Hasil yang diharapkan: `connected: true`, dan field `armed` serta `mode` terisi. Kalau `connected: false`, lihat bagian [Troubleshooting](#troubleshooting).

> **Tips QoS:** topic dari MAVROS memakai QoS tertentu (data sensor biasanya *best effort*). Kalau `ros2 topic echo` tidak menampilkan apa pun padahal topic-nya ada, kemungkinan QoS tidak cocok. Coba tambahkan `--qos-reliability best_effort`.

### QGC dan MAVROS Bersamaan
Ini kebutuhan sehari-hari: MAVROS memegang port ke Pixhawk, sambil QGC di laptop tetap memantau. Caranya dengan menambahkan `gcs_url` agar MAVROS meneruskan pesan MAVLink lewat UDP ke laptop:

```bash
ros2 launch mavros apm.launch \
  fcu_url:=/dev/ttyACM0:115200 \
  gcs_url:=udp://@192.168.2.1
```

Ganti `192.168.2.1` dengan **alamat IP laptop** yang menjalankan QGC (cek dengan `hostname -I` di laptop, lihat materi Linux Part 9). QGC mendengarkan di port UDP 14550 secara default dan akan **tersambung otomatis** begitu pesan masuk.

Syaratnya: mini PC dan laptop berada di jaringan yang sama (misalnya lewat kabel tether atau Wi-Fi), dan firewall laptop tidak memblokir UDP 14550.

Ringkasan pilihan:

| Situasi | Cara |
|---|---|
| Setup awal / flash firmware | QGC langsung USB ke Pixhawk, MAVROS **dimatikan** |
| Operasi normal | MAVROS memegang port, QGC memantau lewat `gcs_url` |
| Banyak program ingin akses Pixhawk | Pakai *MAVLink router* yang membagi satu koneksi ke banyak program (dibahas oleh senior bila dibutuhkan) |

## Implementasi

Semua latihan di bawah dikerjakan dengan Pixhawk tersambung dan MAVROS berjalan.

> **KESELAMATAN:** latihan yang mengaktifkan thruster hanya dikerjakan dengan robot **tertahan** atau di kolam dengan pengawasan senior, dan baling-baling menjauh dari tangan. **Disarm** setelah selesai.

### Membaca Telemetri
Beberapa topic penting yang dipublikasikan MAVROS:

| Topic | Tipe message | Isi |
|---|---|---|
| `/mavros/state` | `mavros_msgs/msg/State` | Status koneksi, apakah armed, mode saat ini |
| `/mavros/imu/data` | `sensor_msgs/msg/Imu` | Orientasi dan percepatan dari IMU |
| `/mavros/battery` | `sensor_msgs/msg/BatteryState` | Tegangan dan arus baterai |
| `/mavros/vfr_hud` | `mavros_msgs/msg/VfrHud` | Ringkasan data (heading, altitude, dsb) |
| `/mavros/rc/out` | `mavros_msgs/msg/RCOut` | PWM yang dikeluarkan Pixhawk ke ESC |

Coba:

```bash
ros2 topic echo /mavros/state
ros2 topic hz /mavros/imu/data
ros2 topic echo /mavros/rc/out
```

Topic `/mavros/rc/out` sangat berguna untuk debugging: kalian bisa melihat **apakah Pixhawk benar-benar mengeluarkan PWM** sebelum menyalahkan thruster atau ESC.

**Tentang data kedalaman (depth).** Tidak ada topic MAVROS khusus untuk kedalaman dalam meter. ArduSub mengirim kedalaman sebagai *altitude relatif ke permukaan air* (bernilai **negatif** saat tenggelam), yang bisa dibaca dari `altitude` di `/mavros/vfr_hud`. Perilakunya bisa berbeda antar versi firmware, jadi **verifikasi** dengan membandingkan nilainya dengan widget Depth di QGC saat sensor dicelupkan. Inilah salah satu alasan sebuah tim bisa membuat *Depth Node* sendiri untuk merapikan data kedalaman.

Kalau topic muncul tapi datanya jarang atau tidak ada, minta Pixhawk mengirim data lebih sering:

```bash
ros2 service call /mavros/set_stream_rate mavros_msgs/srv/StreamRate "{stream_id: 0, message_rate: 10, on_off: true}"
```

### Arming dan Ganti Mode
Pixhawk **harus armed** sebelum thruster merespons. Arming dan pergantian mode dilakukan lewat **service** (ingat materi ROS2 bagian Service):

```bash
# ganti mode
ros2 service call /mavros/set_mode mavros_msgs/srv/SetMode "{base_mode: 0, custom_mode: 'MANUAL'}"

# arm
ros2 service call /mavros/cmd/arming mavros_msgs/srv/CommandBool "{value: true}"

# disarm
ros2 service call /mavros/cmd/arming mavros_msgs/srv/CommandBool "{value: false}"
```

`custom_mode` harus memakai nama mode di tabel [Flight Mode](#7-flight-mode) (misalnya `'ALT_HOLD'`, bukan `'DEPTH_HOLD'`). Pantau hasilnya di `/mavros/state`.

Kalau arming gagal, Pixhawk biasanya mengirim pesan alasan *pre-arm check* yang bisa dilihat di QGC (pesan di bagian atas layar). Penyebab umum: sensor belum dikalibrasi, sensor kedalaman tidak terbaca, atau failsafe sedang aktif.

### Menggerakkan Robot dengan RC Override
Karena ArduSub tidak memakai remote control, perintah gerak dikirim sebagai **RC override**: seolah-olah ada remote virtual dengan beberapa channel. Pemetaan channel default ArduSub:

| Channel | Fungsi |
|---|---|
| 1 | Pitch |
| 2 | Roll |
| 3 | Throttle (vertikal, naik/turun) |
| 4 | Yaw |
| 5 | Forward (maju/mundur) |
| 6 | Lateral (geser kiri/kanan) |
| 7 | Camera pan |
| 8 | Camera tilt |
| 9-10 | Lampu |
| 11 | Video switch |

Nilainya dalam **PWM mikrodetik**: `1500` berarti netral/diam, `1100` sampai `1900` adalah rentang kerjanya. Message yang dipakai adalah `mavros_msgs/msg/OverrideRCIn` di topic `/mavros/rc/override`, yang berisi array 18 channel (nilai `0` berarti channel tidak di-override).

Contoh: gerak maju pelan (channel 5 = 1550), channel lain netral:

```bash
ros2 topic pub -r 10 /mavros/rc/override mavros_msgs/msg/OverrideRCIn \
  "{channels: [1500, 1500, 1500, 1500, 1550, 1500, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]}"
```

Perhatikan `-r 10`: perintah harus **dikirim terus-menerus** (10 kali per detik), bukan sekali. Hentikan dengan `Ctrl + C`, lalu **disarm**.

Alternatifnya adalah message `MANUAL_CONTROL` (nilai ternormalisasi -1000 sampai 1000), tapi ArduSub memiliki keanehan pada rentang sumbu Z (0 sampai 1000), jadi untuk belajar kita pakai RC override dulu. Detail ada di [dokumentasi ArduSub Pilot Control](https://ardupilot.org/sub/docs/pilot-control.html).

### MAVLink Bridge Node
Sekarang kita buat **MAVLink Bridge Node** yang ada di diagram ROS2 materi Arsitektur: node yang membaca `sensor_msgs/Joy` dan mem-publish `mavros_msgs/OverrideRCIn`.

Tambahkan dependensi `rclcpp`, `sensor_msgs`, dan `mavros_msgs` di `package.xml` serta `CMakeLists.txt` (`ament_target_dependencies`), sama seperti saat membuat package di materi ROS2.

```cpp
#include <algorithm>
#include <rclcpp/rclcpp.hpp>
#include <sensor_msgs/msg/joy.hpp>
#include <mavros_msgs/msg/override_rc_in.hpp>

class MavlinkBridge : public rclcpp::Node
{
public:
  MavlinkBridge() : Node("mavlink_bridge_node")
  {
    pub_ = create_publisher<mavros_msgs::msg::OverrideRCIn>("/mavros/rc/override", 10);
    sub_ = create_subscription<sensor_msgs::msg::Joy>(
      "/joy", 10, std::bind(&MavlinkBridge::on_joy, this, std::placeholders::_1));
  }

private:
  // axis joystick (-1.0 sampai 1.0) menjadi PWM (1100 sampai 1900)
  static uint16_t to_pwm(float v)
  {
    v = std::clamp(v, -1.0f, 1.0f);
    return static_cast<uint16_t>(1500 + 400 * v);
  }

  void on_joy(const sensor_msgs::msg::Joy::SharedPtr joy)
  {
    if (joy->axes.size() < 5) return;

    mavros_msgs::msg::OverrideRCIn msg;
    msg.channels.fill(0);              // 0 = channel tidak di-override
    msg.channels[0] = 1500;            // ch1 pitch  (netral)
    msg.channels[1] = 1500;            // ch2 roll   (netral)
    msg.channels[2] = to_pwm(joy->axes[4]);  // ch3 throttle (naik/turun)
    msg.channels[3] = to_pwm(joy->axes[3]);  // ch4 yaw
    msg.channels[4] = to_pwm(joy->axes[1]);  // ch5 forward
    msg.channels[5] = to_pwm(joy->axes[0]);  // ch6 lateral
    pub_->publish(msg);
  }

  rclcpp::Publisher<mavros_msgs::msg::OverrideRCIn>::SharedPtr pub_;
  rclcpp::Subscription<sensor_msgs::msg::Joy>::SharedPtr sub_;
};

int main(int argc, char ** argv)
{
  rclcpp::init(argc, argv);
  rclcpp::spin(std::make_shared<MavlinkBridge>());
  rclcpp::shutdown();
  return 0;
}
```

Catatan penting:

- **Indeks axis joystick berbeda tiap controller.** Jalankan `ros2 run joy joy_node` lalu `ros2 topic echo /joy`, gerakkan tiap stick, dan sesuaikan nomor `axes[...]` di kode.
- Arah (positif/negatif) bisa terbalik. Kalau robot bergerak berlawanan, balik tandanya.
- Node ini **tidak melakukan arming**. Arm dan pilih mode dulu lewat service (atau lewat QGC).
- Contoh ini sengaja sederhana. Belum ada deadzone, tombol darurat, atau pembatas kecepatan, dan itu pekerjaan rumah yang baik untuk dikembangkan.
- Jalankan joystick dengan `ros2 run joy joy_node` (package `joy` sudah ada di materi ROS2).

Alur yang terbentuk sekarang sama persis dengan diagram di materi Arsitektur:

```
Joystick ──► joy_node ──► MAVLink Bridge Node ──► /mavros/rc/override ──► MAVROS ──► Pixhawk ──► ESC ──► Thruster
```

## Tanpa Pixhawk: SITL dan Mock

Tidak semua peserta punya Pixhawk di rumah. Ada dua cara mengerjakan latihan tanpa hardware. Keduanya **tidak memerlukan Gazebo**.

### Opsi 1: ArduSub SITL (Pixhawk Virtual)
**SITL (Software In The Loop)** menjalankan firmware ArduSub yang sama persis dengan di Pixhawk, tapi sebagai program biasa di laptop, lengkap dengan sensor dan fisika yang disimulasikan. QGC dan MAVROS tersambung seperti ke Pixhawk asli, bedanya lewat jaringan lokal (UDP) dan bukan kabel USB.

Gazebo tidak diperlukan karena SITL punya model fisika sederhana sendiri (model `vectored`). Konsekuensinya tidak ada tampilan 3D, tapi pergerakan robot tetap terlihat di QGC (orientasi, heading, kedalaman) dan di konsol MAVProxy.

```
ArduSub SITL ──► MAVProxy ──UDP 14550──► QGC
                    └──────UDP 14551──► MAVROS ──► node ROS2 kalian
```

**Instalasi (sekali saja, memakan waktu dan ruang disk):**

```bash
cd ~
git clone --recurse-submodules https://github.com/ArduPilot/ardupilot.git
cd ardupilot
Tools/environment_install/install-prereqs-ubuntu.sh -y
. ~/.profile
```

Setelah itu **logout dan login** supaya PATH berlaku permanen.

**Menjalankan SITL:**

```bash
cd ~/ardupilot/ArduSub
sim_vehicle.py -v ArduSub --console
```

Build pertama kali butuh beberapa menit. Setelah selesai akan muncul jendela **konsol MAVProxy**, dan SITL mulai mengirim data ke UDP port 14550 dan 14551. Opsi `--map` menambahkan jendela peta kalau diinginkan.

**Menyambungkan QGC dan MAVROS:**

1. Buka **QGC** di laptop yang sama. QGC mendengarkan UDP 14550 secara otomatis, jadi robot virtual akan langsung terdeteksi.
2. Jalankan **MAVROS** di port 14551 (jangan 14550 karena sudah dipakai QGC):

```bash
ros2 launch mavros apm.launch fcu_url:=udp://127.0.0.1:14550@14555
```

3. Cek seperti biasa: `ros2 topic echo /mavros/state` harus menampilkan `connected: true`.

Perintah arming, ganti mode, dan RC override di bagian Implementasi bisa dipakai **persis sama**. Kalian juga bisa mengendalikan SITL langsung dari konsol MAVProxy, misalnya `mode manual`, `arm throttle`, `rc 5 1550` (maju pelan), dan `disarm`.

**Apa yang bisa dan tidak bisa dilakukan SITL:**

| Bisa | Tidak bisa / tidak bermakna |
|---|---|
| Menyambung QGC dan MAVROS | Flash firmware ke board |
| Melihat dan mengubah parameter (frame, failsafe) | Kalibrasi sensor (tidak ada sensor fisik) |
| Arming, ganti mode, RC override | Menguji arah putar motor sungguhan |
| Melihat respons gerak di QGC dan `/mavros/rc/out` | Masalah khas hardware (clone Pixhawk, kabel, ESC) |
| Menguji bridge node dan joystick | Perilaku fisika air yang realistis |

Nilai sensor dan fisikanya disederhanakan, jadi jangan menjadikan SITL patokan untuk menyetel robot sungguhan. SITL cukup untuk **memahami alur**: QGC, MAVROS, topic, service, dan RC override.

> Mode yang butuh sensor tertentu (misalnya `ALT_HOLD`) umumnya bisa dicoba di SITL, tapi tidak semua sensor tersimulasi sama persis dengan hardware. Anggap hasilnya sebagai latihan, bukan jaminan.

### Opsi 2: Fake Pixhawk (Mock Node)
Kalau SITL terlalu berat untuk laptop kalian, kita bisa membuat **Pixhawk palsu** langsung di ROS2: satu node yang menirukan sebagian antarmuka MAVROS. Node ini tidak menjalankan ArduSub sama sekali, jadi hanya cocok untuk melatih bridge node dan memahami topic/service, bukan untuk memahami Pixhawk-nya.

Simpan sebagai `fake_pixhawk.py`:

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node
from mavros_msgs.msg import State, OverrideRCIn, RCOut
from mavros_msgs.srv import CommandBool, SetMode


class FakePixhawk(Node):
    def __init__(self):
        super().__init__('fake_pixhawk')
        self.armed = False
        self.mode = 'MANUAL'
        self.rc = [0] * 18
        self.last_override = self.get_clock().now()

        self.state_pub = self.create_publisher(State, '/mavros/state', 10)
        self.out_pub = self.create_publisher(RCOut, '/mavros/rc/out', 10)
        self.create_subscription(OverrideRCIn, '/mavros/rc/override', self.on_override, 10)
        self.create_service(CommandBool, '/mavros/cmd/arming', self.on_arming)
        self.create_service(SetMode, '/mavros/set_mode', self.on_set_mode)
        self.create_timer(0.1, self.tick)   # 10 Hz

    def on_override(self, msg):
        self.rc = list(msg.channels)
        self.last_override = self.get_clock().now()

    def on_arming(self, req, res):
        self.armed = req.value
        self.get_logger().info(f'armed = {self.armed}')
        res.success = True
        res.result = 0
        return res

    def on_set_mode(self, req, res):
        self.mode = req.custom_mode
        self.get_logger().info(f'mode = {self.mode}')
        res.mode_sent = True
        return res

    def tick(self):
        now = self.get_clock().now()

        state = State()
        state.header.stamp = now.to_msg()
        state.connected = True
        state.armed = self.armed
        state.mode = self.mode
        self.state_pub.publish(state)

        # Hanya mengeluarkan nilai kalau armed dan override masih "segar" (< 1 detik)
        fresh = (now - self.last_override).nanoseconds < 1e9
        out = RCOut()
        out.header.stamp = now.to_msg()
        out.channels = [1500] * 8
        if self.armed and fresh:
            for i in range(6):
                if self.rc[i] != 0:
                    out.channels[i] = self.rc[i]
        self.out_pub.publish(out)


def main():
    rclpy.init()
    rclpy.spin(FakePixhawk())
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```

Jalankan (di terminal yang sudah `source` ROS2 Jazzy):

```bash
python3 fake_pixhawk.py
```

Lalu gunakan perintah di bagian Implementasi persis seperti dengan Pixhawk asli: `ros2 service call /mavros/cmd/arming ...`, `ros2 topic pub /mavros/rc/override ...`, lalu amati `ros2 topic echo /mavros/rc/out`.

Yang **ditirukan** hanya: status connected/armed/mode, arming, ganti mode, dan "PWM keluar" yang menyalin nilai override. Yang **tidak ada**: motor mixing, stabilisasi, sensor, failsafe, dan tidak bisa tersambung ke QGC. Perhatikan juga bahwa "nilai segar kurang dari 1 detik" adalah penyederhanaan buatan kita untuk melatih kebiasaan mengirim override terus-menerus, bukan salinan perilaku firmware yang sebenarnya.

### Perbandingan

| | Pixhawk asli | ArduSub SITL | Fake Pixhawk |
|---|---|---|---|
| Butuh hardware | Ya | Tidak | Tidak |
| Firmware ArduSub asli | Ya | Ya | Tidak |
| Tersambung ke QGC | Ya | Ya | Tidak |
| Berat di laptop | Ringan | Sedang (build dan disk besar) | Sangat ringan |
| Cocok untuk | Setup, kalibrasi, uji sungguhan | Memahami alur QGC, MAVROS, ArduSub | Melatih bridge node dan topic |

## Troubleshooting

| Gejala | Kemungkinan penyebab | Solusi |
|---|---|---|
| `Permission denied` pada `/dev/ttyACM0` | User belum masuk group `dialout` | `sudo usermod -aG dialout $USER`, lalu logout-login |
| Port tidak muncul / hilang-hilang | ModemManager menyerobot port, atau kabel USB buruk | Matikan ModemManager, ganti kabel |
| `mavros_node` langsung mati saat start | Dataset GeographicLib belum terpasang | `sudo ros2 run mavros install_geographiclib_datasets.sh` |
| `connected: false` | Port atau baudrate salah, atau port dipakai program lain (misalnya QGC) | Cek `fcu_url`, tutup QGC yang memakai port yang sama |
| Topic ada tapi `echo` kosong | QoS tidak cocok | `--qos-reliability best_effort` |
| Topic ada tapi data jarang | Stream rate rendah | Panggil service `/mavros/set_stream_rate` |
| QGC tidak tersambung lewat jaringan | IP salah, beda jaringan, atau firewall | Cek `gcs_url`, `ping` antar komputer, izinkan UDP 14550 |
| Arming gagal | Pre-arm check belum terpenuhi | Baca pesan di QGC (kalibrasi, sensor, failsafe) |
| Mode tidak mau berubah | Mode butuh sensor yang tidak ada | Cek tabel [Flight Mode](#7-flight-mode) |
| Robot bergerak tidak sesuai perintah | Frame salah atau arah motor terbalik | Ulangi setup Frame dan Motors |
| Thruster diam padahal armed dan override dikirim | Override berhenti terkirim, atau mode salah | Kirim terus (`-r 10`), cek `/mavros/rc/out` |

## Tugas

Memahami alur **joystick → ROS2 → MAVROS → Pixhawk → ESC → thruster**.

**SITL**


### Tugas Inti (semua jalur)
1. **Menjalankan MAVROS dan memverifikasi koneksi.**
   jalankan SITL, lalu `apm.launch fcu_url:=udp://:14551@`.
   - Tunjukkan `ros2 topic echo /mavros/state` menampilkan `connected: true`.
2. **Arming dan mode:** ganti mode ke `MANUAL`, arm, lalu disarm lewat service. Tunjukkan perubahan `armed` dan `mode` di `/mavros/state`.
3. **RC override:** kirim perintah maju dengan `ros2 topic pub -r 10 /mavros/rc/override ...`, lalu amati hasilnya di `/mavros/rc/out`. Jelaskan apa yang terjadi kalau kalian menghentikan publish.
4. **MAVLink Bridge Node:** buat package berisi bridge node di atas, hubungkan dengan joystick (atau publish `sensor_msgs/Joy` palsu lewat `ros2 topic pub /joy ...` kalau tidak punya joystick), dan lihat hasilnya di `/mavros/rc/out`. Tambahkan minimal satu fitur keselamatan (misalnya deadzone atau batas PWM).

### Pertanyaan 
- Kenapa QGC dan MAVROS tidak boleh sama-sama membuka port serial yang sama?
- Kenapa mode `ALT_HOLD` bisa dipilih kalau sensor kedalaman terpasang, tapi `GUIDED` belum tentu?
- Kenapa perintah RC override harus dikirim terus-menerus?
- Apa yang **tidak** bisa kalian pelajari dari SITL atau Fake Pixhawk dibandingkan hardware asli?

### Ekspektasi Hasil
Kalian bisa menjalankan alur kendali dari joystick sampai nilai PWM keluar, memantau statusnya dari `/mavros/state`, dan menjelaskan peran QGC, MAVROS, dan ArduSub dalam alur itu.

## Referensi
- [ArduSub Documentation (ArduPilot)](https://ardupilot.org/sub/)
- [ArduSub Flight Modes](https://ardupilot.org/sub/docs/modes.html)
- [ArduSub Pilot Control](https://ardupilot.org/sub/docs/pilot-control.html)
- [ArduSub GCS Failsafe](https://ardupilot.org/sub/docs/gcs-failsafe.html)
- [ArduSub Parameter List](https://ardupilot.org/sub/docs/parameters.html)
- [ArduSub Gitbook: Installing ArduSub](https://williangalvani.github.io/ardusub-gitbook/quick-start/installing-ardusub.html)
- [ArduSub Gitbook: Initial Setup](https://williangalvani.github.io/ardusub-gitbook/getting-started/initial-setup.html)
- [ArduSub Gitbook: RC Input and Output](https://williangalvani.github.io/ardusub-gitbook/developers/rc-input-and-output.html)
- [QGroundControl: Download and Install](https://docs.qgroundcontrol.com/master/en/qgc-user-guide/getting_started/download_and_install.html)
- [MAVROS (GitHub)](https://github.com/mavlink/mavros)
- [MAVROS (ROS Index)](https://index.ros.org/p/mavros/)
- [MAVLink: Manual Control Protocol](https://mavlink.io/en/services/manual_control.html)
