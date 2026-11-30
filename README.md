# Welcome!

Welcome para intern Crew10 Banyubramanta, ini adalah modul-modul internship untuk mempersiapkan kalian dalam menangani tugas-tugas robotika bawah air.

## Learning Tree
|Materi|Keterangan|
|---|---|
| ROS2 | Framework programming robot inti dari robotika |
| Arsitektur | Flowchart / Arsitektur robot bawah air |
| Behaviour Tree | Sistem untuk menentukan program yang berjalan di robot yang berbentuk tree |
| Gazebo | Program untuk simulasi robot |
| OpenCV & YOLO | sistem untuk computer vision |
| ArduSub | distributed software untuk robot bawah air |

## Daftar Isi
- [Welcome!](#welcome)
  - [Learning Tree](#learning-tree)
  - [Daftar Isi](#daftar-isi)
  - [Prerequisites](#prerequisites)
  - [Install file .iso (Image Ubuntu)](#install-file-iso-image-ubuntu)
  - [Install Rufus](#install-rufus)
    - [Input .iso ke flashdisk](#input-iso-ke-flashdisk)
    - [Restart device dengan kondisi USB plugged in](#restart-device-dengan-kondisi-usb-plugged-in)
  - [Install Ubuntu](#install-ubuntu)
- [Linux](#linux)
  - [Mengenal Linux dan Terminal](#mengenal-linux-dan-terminal)
  - [Basic Linux Command](#basic-linux-command)
- [Git](#git)
  - [Basic git command](#basic-git-command)
- [ble.sh (autocomplete)](#blesh-autocomplete)
- [Terminal Emulators](#terminal-emulators)

## Prerequisites

Karena kita menggunakan framework dan program diatas, kita memerlukan OS **Ubuntu**. Ubuntu yang dipakai yaitu Ubuntu 24.04 (Noble Numbat) dikarenakan kecocokannya dengan versi ROS2 Jazzy yang akan kita pakai nantinya.

Ubuntu yang digunakan bisa Ubuntu biasa (berbasis GNOME), Kubuntu (berbasis KDE), Xubuntu (berbasis XFCE), Lubuntu (low-end friendly - LXQt).

Untuk melakukan install Ubuntu sebenarnya ada berbagai cara, tetapi kita menggunakan **Dual Boot** (wajib). Jadi ada beberapa hal yang diperlukan seperti:

- Device kalian
- Flashdisk / filesystem (omagad sisop) flash lainnya (8GB+)
- Rufus / aplikasi lain yang bisa membuat `.iso` masuk ke USB drive kalian dan menjadi sebuah bootable USB drive.

## Install file .iso (Image Ubuntu)

Kalian bisa memilih distro Ubuntu kalian dulu. (ingat pakai Ubuntu 24.04, file bisa ditaruh dimanapun)

- Ubuntu: https://releases.ubuntu.com/noble/
- Kubuntu: https://kubuntu.org/getkubuntu/
- Lubuntu: https://lubuntu.me/downloads/
- Xubuntu: https://xubuntu.org/download/

## Install Rufus
Kalian bisa install Rufus melalui link ini (versi bebas, disarankan versi 3.13.*): https://rufus.ie/en/

**~~beli flashdisk~~** misal kalian tidak punya, atau ingin langsung install Ubuntu biasa bisa minta ke kita :grinning:

### Input .iso ke flashdisk

1. Insert flashdisk ke device kalian.
2. Buka rufus (bisa installer bisa portable)

![rufus](assets/rufus.png)

3. Select .iso Ubuntu, klik START, Write in ISO image mode

> !!!! FILE FLASHDISK AKAN DIFORMAT, JIKA PENTING BACKUP DULU !!!!

### Restart device dengan kondisi USB plugged in

Setelah membuat bootable USB drive, kalian bisa restart laptop kalian dan masuk ke UEFI (bisa melalui Settings > Startup > Advanced Start-Up), kemudian pilih USB drive kalian untuk di-boot.

Setelah kalian masuk, seharusnya kalian ada di welcome screen Ubuntu.
![welcome](assets/welcome.png)

## Install Ubuntu

Disarankan memakai minimal installation untuk meminimalisir bloatware.

Terdapat 2 pilihan untuk instalasi Ubuntu:

1. Install Ubuntu alongside Windows Boot Manager
2. Membuat partisi

Pilihan 1 merupakan pilihan yang simple, tetapi misal kalian suatu saat ingin menghapus Ubuntu, Windows akan ikut terhapus, jadi sustainabilitynya kurang (emang bakal dihapus tapi?)

Pilihan 2 lumayan rumit, karena kalian harus memecah free disk space kalian menjadi beberapa part, untuk pilihan ini bisa melihat video berikut:
https://www.youtube.com/watch?v=Fjy4gUB_asM

**Disarankan set partisi/ukuran Linux sebesar 80GB+, kalau bisa 100GB+ karena kemungkinan besar materi di perkuliahan kalian (jika FTEIC) akan memakai Linux nantinya, dan ini akan mempermudah kalian sehingga tidak perlu melakukan resize (speaking from experience) (resize 4 kali)**

Kemudian lanjutkan proses instalasi kalian, dan...

**Selesai!** Kalian sekarang bisa switch antara Windows dan Linux setiap kali kalian boot.

# Linux

## Mengenal Linux dan Terminal
Linux adalah sistem operasi (seperti Windows atau macOS). Ubuntu adalah salah satu distribusi (distro) Linux yang paling populer dan dipakai oleh ROS2.

Terminal adalah jendela tempat kita mengetik perintah teks. Program yang membaca dan menjalankan perintah itu disebut shell, dan shell bawaan Ubuntu adalah bash.

Kenapa memakai terminal, padahal ada tampilan grafis?

  - Cepat dan bisa diulang. Satu baris perintah bisa menggantikan banyak klik, dan bisa disimpan dalam script.
  - Wajib untuk robot. Robot sering tidak punya layar. Kita mengaksesnya lewat terminal dari jarak jauh (SSH).
  - Standar di ROS2. Menjalankan node, membuat package, dan build semuanya lewat terminal.

Saat terminal dibuka, akan muncul tampilan seperti ini:

```bash
dackin@Modern14-C5M:~$
```

| bagian | makna |
| --- | --- |
| dackin | Nama user |
| Modern14-C5M | Nama Komputer |
| ~ | Directory saat ini |
| $ | Tanda siap menerima perintah |

contoh command:
```bash
ls -l /home
```

| bagian | makna |
| --- | --- |
| ls | perintah |
| -l | opsi |
| /home | argumen |


## Basic Linux Command
```bash
cd # berpindah directory
ls # list apa aja yang ada di dalam directory

mkdir # membuat folder
touch # membuat file

cp # copy file

mv # memindahkan file 

rm # menghapus file
rm -rf # mengahpus file secara rekursif (secara paksa)

nano # membaca dan mengedit file secara langsung tanpa IDE

apt # install sesuatu di ubuntu

sudo # super do untuk melakukan hal yang luar biasa (biasanya untuk menginstall sesuatu / unlock sesuatu)
```

# Git

Singkatnya, Git merupakan sebuah alat untuk para developer (kita, dan kalian) gunakan untuk saling berkolaborasi. GitHub/GitLab merupakan service yang membuat repository kalian di host di cloud, yang memungkinan kolaborasi yang efektif.

Instalasi Git dapat dilakukan dengan command berikut:

```bash
sudo apt install git gawk make -y
```

## Basic git command
```bash
git clone https://github.com/BanyubramantaITS/Modul_Oprec_Crew10.git # clone repository github ke local

git pull # mengambil update dari github ke local

git switch # berpindah branch

git status # mengecek perubahan apa saja yang sudah dilakukan

git add . # menambahkan perubahan
git commit # menambahkan perubahan fix versi
git push # mengupload perubahan ke github

```
![gito](assets/gito.png)


Sebelum itu, kalian bisa melihat tutorial Git/GitHub agar kalian bisa memahami cara menggunakan Git untuk di Banyubramanta nantinya di link berikut:
[W3Schools - Git Tutorial](https://www.w3schools.com/git/)

Link diatas mencakup bagian yang paling dipakai di Git, yang tentunya nanti kalian akan paling banyak pakai juga. Tetapi ada beberapa note, yaitu:

- Pakai git pull --rebase, jangan git pull biasa: commit history lebih clean
- **Jangan pakai -f untuk melakukan apapun. -f berarti force, yang akan melakukan command yang kalian pakai dengan paksa: menghilangkan commit history**
- Penggunaan submodules
  - Misalkan kalian sedang mengerjakan sesuatu, dan kemudian kode kalian butuh kode orang lain. Kalian git clone ke repo kalian.
  - Misal memakai git clone, kalau di push tidak akan masuk. Sehingga ada namanya git submodules.
  - Submodules berguna untuk membuat suatu repository menjadi subrepository di repository lain.
  - Memakai git submodule memungkinan kalian untuk membuat kode orang lain menjadi bagian dari kode kalian, dan bisa diclone oleh orang lain.
  - Untuk penjelasan lebih lengkap terkait submodules ada di [sini](https://git-scm.com/book/en/v2/Git-Tools-Submodules).

# ble.sh (autocomplete)

Karena kalian akan membuka terminal setiap hari, pasti mau fitur autocomplete kan? Nah karena itu makanya ada ble.sh. Kalian bisa memakai ini misal terminal kalian sekarang menggunakan BASH. Misal kalian memakai zsh, bisa skip bagian ini karena seharusnya sudah ada autocompletion.

Untuk cek terminal sekarang bisa memakai `neofetch`.

Command installasi:

```bash
cd ~
git clone --recursive --depth 1 --shallow-submodules https://github.com/akinomyoga/ble.sh.git
make -C ble.sh install PREFIX=~/.local
echo 'source ~/.local/share/blesh/ble.sh' >> ~/.bashrc
source ~/.bashrc
```

# Terminal Emulators

Sebenarnya ada banyak terminal emulator yang bisa kalian pakai, tetapi untuk di mini PC Banyu nanti pakai **Terminator** karena dia paling ringan diantara emulator yang lain, dan tidak menggunakan GPU. Terminal emulator sendiri kita gunakan untuk bisa membuka banyak terminal dalam satu session/window, sehingga lebih mudah untuk melihat output program yang dijalankan secara simultaneous.

Berikut beberapa contoh terminal emulator beserta kelebihan/kelemahannya:

| Terminal Emulator          | Kelebihan                                           | Kelemahan                         |
|----------------------------|-----------------------------------------------------|-----------------------------------|
| Terminator                 | Usage CPU + RAM yang ringan.                        | Tampilan yang kurang memukau.     |
| Tilix                      | Dukungan layout yang fleksibel.                     | Lebih berat dari Terminator.      |
| Kitty                      | Penggunaan GPU untuk melakukan rendering, tampilan yang bagus setelah dikonfigurasi.           | Konfigurasi awal yang rumit, dan RAM usage tinggi.   |
| Alacritty                  | Performa sangat cepat, tampilan yang bagus. (GPU-accerelated, OpenGL)    | Kurangnya dukungan tab native, RAM usage tinggi.    |

contoh kitty:
![kitty](assets/kitty.png)

Sekarang kalian bisa melanjutkan ke [ROS2](/ROS2/README.md)
