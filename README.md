# Welcome!
 
Welcome para intern Crew10 Banyubramanta, ini adalah modul-modul internship untuk mempersiapkan kalian dalam menangani tugas-tugas robotika bawah air..
 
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
    - [Part 1: Navigasi](#part-1-navigasi)
    - [Part 2: Mengelola File dan Folder](#part-2-mengelola-file-dan-folder)
    - [Part 3: Melihat dan Mengedit Isi File](#part-3-melihat-dan-mengedit-isi-file)
    - [Part 4: Mencari File dan Teks](#part-4-mencari-file-dan-teks)
    - [Part 5: Pipe dan Redirect](#part-5-pipe-dan-redirect)
    - [Part 6: Install Software (apt)](#part-6-install-software-apt)
    - [Part 7: Permission](#part-7-permission)
    - [Part 8: Proses dan Resource](#part-8-proses-dan-resource)
    - [Part 9: Jaringan dan Remote](#part-9-jaringan-dan-remote)
    - [Part 10: Environment Variable dan .bashrc](#part-10-environment-variable-dan-bashrc)
    - [Ringkasan Command Linux](#ringkasan-command-linux)
- [Git](#git)
  - [Konsep Dasar Git](#konsep-dasar-git)
  - [Konfigurasi Awal](#konfigurasi-awal)
  - [Basic git command](#basic-git-command)
  - [Melihat Riwayat dan Perubahan](#melihat-riwayat-dan-perubahan)
  - [Branch](#branch)
  - [Alur Kerja Tim](#alur-kerja-tim)
  - [Merge Conflict](#merge-conflict)
  - [Membatalkan Perubahan](#membatalkan-perubahan)
  - [.gitignore](#gitignore)
  - [Stash](#stash)
  - [Submodules](#submodules)
  - [Catatan Penting](#catatan-penting)
- [ble.sh (autocomplete)](#blesh-autocomplete)
- [Terminal Emulators](#terminal-emulators)
- [Tugas](#tugas)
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
 
Bagian ini dibagi menjadi beberapa part supaya bisa kalian pelajari satu per satu. Tidak perlu menghafal semuanya sekaligus. Yang penting kalian tahu perintah itu **ada**, dan tahu cara mencarinya lagi saat butuh.
 
Beberapa tips yang akan sangat membantu sebelum mulai:
 
| Tips | Fungsi |
|---|---|
| `Tab` | Autocomplete nama file/folder/perintah. Tekan dua kali untuk melihat pilihan |
| `↑` / `↓` | Memanggil kembali perintah yang pernah diketik |
| `Ctrl + C` | Menghentikan program yang sedang berjalan (sangat sering dipakai di ROS2) |
| `Ctrl + L` | Membersihkan layar terminal (sama dengan `clear`) |
| `Ctrl + Shift + C` / `V` | Copy / paste di terminal (`Ctrl + C` biasa berarti stop) |
| `perintah --help` | Menampilkan cara pakai suatu perintah |
| `man perintah` | Manual lengkap suatu perintah (keluar dengan `q`) |
 
### Part 1: Navigasi
 
Hal pertama yang harus dikuasai: tahu kita sedang di mana, dan cara berpindah tempat.
 
```bash
pwd          # menampilkan lokasi (directory) kita sekarang
ls           # melihat isi directory
ls -l        # tampilan detail (permission, ukuran, tanggal)
ls -a        # termasuk file tersembunyi (diawali tanda titik)
ls -lah      # gabungan: detail + file tersembunyi + ukuran mudah dibaca
 
cd folder    # masuk ke folder
cd ..        # naik satu level
cd ~         # pergi ke home directory (/home/namauser)
cd -         # kembali ke directory sebelumnya
cd /         # pergi ke root directory
```
 
**Path absolut vs relatif**
 
- Path absolut selalu diawali `/`, contoh `/home/dackin/Documents`. Artinya sama dari mana pun kita berada.
- Path relatif dihitung dari lokasi kita sekarang, contoh `Documents/catatan.txt`.
- `.` berarti directory ini, `..` berarti directory di atasnya.
**Struktur folder penting di Linux**
 
| Folder | Isi |
|---|---|
| `/` | Root, titik awal seluruh sistem |
| `/home/namauser` | Home kalian (dokumen, project, dll) |
| `/etc` | File konfigurasi sistem |
| `/usr` | Program dan library yang terpasang |
| `/opt` | Software tambahan, contohnya ROS2 nanti ada di `/opt/ros/jazzy` |
| `/dev` | Representasi perangkat keras, contohnya Pixhawk biasanya muncul sebagai `/dev/ttyACM0` |
| `/tmp` | File sementara |
 
### Part 2: Mengelola File dan Folder
 
```bash
mkdir nama_folder        # membuat folder
mkdir -p a/b/c           # membuat folder bertingkat sekaligus
touch file.txt           # membuat file kosong
 
cp file.txt salinan.txt  # copy file
cp -r folder1 folder2    # copy folder (harus pakai -r)
 
mv file.txt folder/      # memindahkan file
mv lama.txt baru.txt     # mengganti nama file (mv juga dipakai untuk rename)
 
rm file.txt              # menghapus file
rm -r folder             # menghapus folder beserta isinya
rmdir folder_kosong      # menghapus folder yang kosong
```
 
Kalian bisa memakai **wildcard** `*` untuk mewakili banyak file, contohnya `rm *.log` untuk menghapus semua file berakhiran `.log`.
 
> **PERINGATAN:** Linux tidak punya Recycle Bin di terminal. File yang dihapus dengan `rm` **hilang permanen**. Biasakan menjalankan `ls` dengan pola yang sama sebelum `rm` (contoh: `ls *.log` dulu, baru `rm *.log`). Jangan pernah menjalankan `rm -rf` yang kalian copy dari internet tanpa paham maksudnya. `-r` berarti rekursif, dan `-f` berarti paksa tanpa konfirmasi.
 
### Part 3: Melihat dan Mengedit Isi File
 
```bash
cat file.txt           # menampilkan seluruh isi file
less file.txt          # membaca file panjang halaman per halaman (keluar dengan q)
head -n 20 file.txt    # menampilkan 20 baris pertama
tail -n 20 file.txt    # menampilkan 20 baris terakhir
tail -f file.log       # mengikuti isi file yang terus bertambah (live)
wc -l file.txt         # menghitung jumlah baris
echo "halo"            # menampilkan teks di terminal
```
 
Untuk mengedit file langsung di terminal, kita pakai `nano`:
 
```bash
nano file.txt
```
 
| Tombol di nano | Fungsi |
|---|---|
| `Ctrl + O` lalu `Enter` | Menyimpan file |
| `Ctrl + X` | Keluar |
| `Ctrl + W` | Mencari teks |
 
### Part 4: Mencari File dan Teks
 
```bash
find . -name "*.py"            # mencari file berakhiran .py mulai dari directory ini
find ~ -type d -name "ros*"    # mencari folder (type d) yang namanya diawali ros
grep "kata" file.txt           # mencari baris yang mengandung "kata" di dalam file
grep -i "kata" file.txt        # sama, tapi tidak peduli huruf besar/kecil
grep -rn "kata" .              # mencari di semua file dalam folder (r), tampilkan nomor baris (n)
which python3                  # melihat lokasi sebuah program
```
 
`find` dipakai untuk mencari **nama file**, sedangkan `grep` dipakai untuk mencari **isi file**.
 
### Part 5: Pipe dan Redirect
 
Ini salah satu fitur paling kuat di terminal: menyambungkan perintah-perintah kecil menjadi satu rangkaian.
 
| Simbol | Arti | Contoh |
|---|---|---|
| `\|` (pipe) | Output perintah kiri menjadi input perintah kanan | `ls -l \| grep ".py"` |
| `>` | Menulis output ke file (**menimpa** isi lama) | `ls > daftar.txt` |
| `>>` | Menambahkan output ke akhir file | `echo "baris baru" >> catatan.txt` |
| `2>` | Menulis pesan error ke file | `perintah 2> error.txt` |
| `&&` | Menjalankan perintah kanan hanya jika kiri berhasil | `cd ~ && ls` |
 
Contoh lain yang sering dipakai:
 
```bash
history | grep git        # mencari perintah git yang pernah diketik
ps aux | grep python      # mencari proses python yang sedang berjalan
```
 
Nanti di ROS2 kalian akan sering menulis seperti `ros2 topic list > topics.txt` untuk menyimpan hasil perintah ke file.
 
### Part 6: Install Software (apt)
 
`apt` adalah package manager di Ubuntu, yaitu cara resmi untuk meng-install, memperbarui, dan menghapus program.
 
```bash
sudo apt update             # memperbarui DAFTAR paket (belum meng-install apa pun)
sudo apt upgrade -y         # meng-upgrade paket yang sudah terpasang
sudo apt install nama -y    # meng-install paket
sudo apt remove nama        # menghapus paket
sudo apt autoremove         # membersihkan paket sisa yang tidak dipakai
apt search kata             # mencari paket
```
 
- Biasakan menjalankan `sudo apt update` sebelum `sudo apt install`, supaya daftar paketnya terbaru.
- `-y` berarti otomatis menjawab "yes" saat ditanya konfirmasi.
- `sudo` artinya menjalankan perintah sebagai administrator (root). Terminal akan meminta password, dan **password tidak akan muncul saat diketik**, jadi itu normal.
- Jangan menambahkan `sudo` ke semua perintah. Pakai hanya kalau memang diminta (instalasi, mengubah file sistem).
ROS2 juga di-install lewat `apt`, jadi bagian ini akan kalian pakai lagi di materi ROS2.
 
### Part 7: Permission
 
Setiap file di Linux punya aturan siapa yang boleh membaca, menulis, dan menjalankannya. Coba `ls -l`:
 
```bash
-rwxr-xr-- 1 dackin dackin 1204 Nov 30 10:00 run.sh
```
 
| Bagian | Arti |
|---|---|
| `-` (karakter pertama) | Jenis: `-` file biasa, `d` folder |
| `rwx` (pertama) | Hak milik **user** pemilik: read, write, execute |
| `r-x` (kedua) | Hak **group** |
| `r--` (ketiga) | Hak **others** (semua orang lain) |
| `dackin dackin` | Pemilik file dan group-nya |
 
```bash
chmod +x run.sh                  # memberi izin execute (supaya bisa dijalankan)
./run.sh                         # menjalankan script di directory ini
chmod 755 run.sh                 # cara lain: angka (7 = rwx, 5 = r-x)
sudo chown namauser file.txt     # mengganti pemilik file
```
 
**Contoh kasus nyata:** saat mengakses Pixhawk lewat USB kalian bisa mendapat error `Permission denied` pada `/dev/ttyACM0`. Penyebabnya user kalian belum masuk group `dialout`. Solusinya:
 
```bash
sudo usermod -aG dialout $USER
```
 
Lalu **logout dan login kembali** agar berlaku. Jangan "menyelesaikan" masalah permission dengan `chmod 777`, karena itu membuka akses ke semua orang.
 
### Part 8: Proses dan Resource
 
Program yang sedang berjalan disebut **proses**. Setiap proses punya nomor unik (PID).
 
```bash
top                       # memantau proses dan pemakaian CPU/RAM (keluar dengan q)
sudo apt install htop     # versi top yang tampilannya lebih enak
htop
 
ps aux                    # daftar semua proses
ps aux | grep nama        # mencari proses tertentu
kill PID                  # menghentikan proses berdasarkan nomor PID
kill -9 PID               # menghentikan paksa (cara terakhir)
pkill nama                # menghentikan proses berdasarkan nama
```
 
Untuk program yang berjalan di terminal, cara paling mudah menghentikannya adalah `Ctrl + C`.
 
Mengecek sumber daya dan perangkat:
 
```bash
df -h          # sisa kapasitas disk
free -h        # pemakaian RAM
du -sh folder  # ukuran suatu folder
lsusb          # daftar perangkat USB yang terdeteksi (kamera, Pixhawk, dll)
ls /dev/tty*   # daftar port serial
```
 
### Part 9: Jaringan dan Remote
 
Robot kita biasanya tidak punya layar, jadi kita mengaksesnya dari laptop lewat jaringan.
 
```bash
ip a                              # melihat alamat IP dan interface jaringan
hostname -I                       # menampilkan alamat IP saja
ping 8.8.8.8                      # mengecek koneksi (hentikan dengan Ctrl + C)
 
ssh user@ip-mini-pc               # masuk ke terminal komputer lain dari jarak jauh
exit                              # keluar dari sesi ssh
 
scp file.txt user@ip-mini-pc:~/   # mengirim file ke komputer lain
scp -r folder user@ip-mini-pc:~/  # mengirim folder
scp user@ip-mini-pc:~/file.txt .  # mengambil file dari komputer lain
 
wget https://contoh.com/file.zip  # mengunduh file
curl https://contoh.com           # mengambil isi suatu alamat
```
 
Ganti `user` dan `ip-mini-pc` dengan nama user dan IP komputer tujuan. Kedua komputer harus berada di jaringan yang sama.
 
### Part 10: Environment Variable dan .bashrc
 
**Environment variable** adalah nilai yang diingat oleh shell, dan dipakai oleh banyak program.
 
```bash
echo $HOME           # menampilkan isi variable HOME
echo $PATH           # daftar folder tempat terminal mencari program
export NAMA=nilai    # membuat variable (hanya berlaku di terminal ini)
env                  # melihat semua variable
```
 
File `~/.bashrc` dijalankan **setiap kali kalian membuka terminal baru**. Isinya bisa kita tambah supaya pengaturan tidak perlu diketik ulang:
 
```bash
nano ~/.bashrc          # edit, tambahkan baris di paling bawah
source ~/.bashrc        # memuat ulang tanpa menutup terminal
alias ll='ls -lah'      # contoh alias: ketik ll sebagai pengganti ls -lah
```
 
Ini akan sangat penting di ROS2. Setiap terminal baru harus menjalankan `source` ke setup ROS2 supaya perintah `ros2` dikenali. Daripada mengetiknya manual, kita tambahkan sekali ke `.bashrc`:
 
```bash
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
```
 
Perhatikan pemakaian `>>` (bukan `>`) supaya isi `.bashrc` tidak terhapus. Perintah ini baru dijalankan setelah ROS2 ter-install di materi ROS2.
 
### Ringkasan Command Linux
 
| Tujuan | Command |
|---|---|
| Lihat lokasi sekarang | `pwd` |
| Lihat isi folder | `ls -lah` |
| Pindah folder | `cd` |
| Buat folder / file | `mkdir -p` / `touch` |
| Copy / pindah / hapus | `cp -r` / `mv` / `rm -r` |
| Baca file | `cat`, `less`, `tail -f` |
| Edit file | `nano` |
| Cari file / isi file | `find` / `grep -rn` |
| Sambung perintah | `\|`, `>`, `>>`, `&&` |
| Install software | `sudo apt update`, `sudo apt install` |
| Atur permission | `chmod +x`, `chown` |
| Lihat / hentikan proses | `htop`, `ps aux`, `kill` |
| Cek disk / RAM / USB | `df -h`, `free -h`, `lsusb` |
| Remote | `ssh`, `scp` |
| Muat ulang konfigurasi | `source ~/.bashrc` |
 

# Git 
Singkatnya, Git merupakan sebuah alat untuk para developer (kita, dan kalian) gunakan untuk saling berkolaborasi. GitHub/GitLab merupakan service yang membuat repository kalian di host di cloud, yang memungkinan kolaborasi yang efektif.
 
Instalasi Git dapat dilakukan dengan command berikut:
 
```bash
sudo apt install git gawk make -y
```
 
## Konsep Dasar Git
 
Sebelum mengetik command, pahami dulu bahwa perubahan kalian melewati beberapa "tempat":
 
```
Working Directory --git add--> Staging Area --git commit--> Local Repository --git push--> Remote (GitHub)
 (file yang kalian edit)       (perubahan yang        (riwayat versi di laptop)          (riwayat versi di cloud)
                                akan disimpan)                  <-------- git pull / git fetch --------
```
 
- **Repository (repo)**: folder project yang riwayat perubahannya dicatat oleh Git.
- **Commit**: satu "foto" kondisi project pada satu waktu, lengkap dengan pesan dan penulisnya. Kalian bisa kembali ke commit mana pun.
- **Branch**: jalur pengembangan terpisah. Kita bisa mengerjakan fitur di branch sendiri tanpa mengganggu kode utama (`main`).
- **Remote**: repository yang ada di server (GitHub). Remote default biasanya bernama `origin`.
Perbedaan penting: `git commit` hanya menyimpan di laptop kalian. Teman kalian baru bisa melihatnya setelah `git push`.
 
## Konfigurasi Awal
 
Lakukan sekali saja setelah install Git. Nama dan email ini akan tercatat di setiap commit kalian:
 
```bash
git config --global user.name "Nama Kalian"
git config --global user.email "email@contoh.com"
git config --global init.defaultBranch main
git config --global pull.rebase true     # opsional: membuat git pull otomatis memakai rebase
git config --list                        # melihat konfigurasi
```
 
**Login ke GitHub dari terminal.** GitHub tidak lagi menerima password biasa untuk `git push`. Ada dua cara:
 
1. **SSH key** (disarankan):
```bash
ssh-keygen -t ed25519 -C "email@contoh.com"   # tekan Enter terus untuk setting default
cat ~/.ssh/id_ed25519.pub                      # salin isinya
```
   Tempel isi tersebut di GitHub: *Settings > SSH and GPG keys > New SSH key*. Cek dengan `ssh -T git@github.com`. Setelah itu clone memakai URL berformat `git@github.com:...` (bukan `https://...`).
2. **Personal Access Token**: dibuat di GitHub (*Settings > Developer settings > Personal access tokens*), lalu dipakai sebagai pengganti password saat diminta di terminal.
 
> Jangan pernah membagikan private key (`id_ed25519` tanpa `.pub`) atau token kalian ke siapa pun.
 
## Basic git command
```bash
git clone https://github.com/BanyubramantaITS/Modul_Oprec_Crew10.git # clone repository github ke local
 
git pull --rebase # mengambil update dari github ke local
 
git switch nama-branch # berpindah branch
 
git status # mengecek perubahan apa saja yang sudah dilakukan
 
git add . # menambahkan semua perubahan ke staging (atau git add namafile untuk satu file saja)
git commit -m "pesan commit" # menyimpan perubahan sebagai satu versi (commit)
git push # mengupload perubahan ke github
 
```
![gito](assets/gito.png)
 
Kebiasaan yang baik:
 
- Jalankan `git status` **sebelum** `git add` dan `git commit`, supaya tahu persis apa yang akan masuk.
- Tulis pesan commit yang jelas dan spesifik: `tambah node deteksi QR` jauh lebih berguna daripada `update` atau `fix`.
- Commit kecil dan sering, satu commit untuk satu perubahan yang masuk akal.
- Kalau lupa `-m` di `git commit`, git akan membuka editor teks. Di nano, simpan dengan `Ctrl + O`, `Enter`, lalu keluar dengan `Ctrl + X`.
## Melihat Riwayat dan Perubahan
 
```bash
git log                      # riwayat commit lengkap (keluar dengan q)
git log --oneline            # riwayat ringkas, satu baris per commit
git log --oneline --graph --all   # riwayat dengan gambar percabangan branch
 
git diff                     # perubahan yang BELUM di-add
git diff --staged            # perubahan yang SUDAH di-add (akan masuk commit)
git show <hash>              # isi satu commit tertentu
 
git remote -v                # melihat alamat remote (GitHub)
git fetch                    # mengambil info terbaru dari GitHub tanpa menggabungkannya
```
 
`git fetch` hanya mengunduh, sedangkan `git pull` adalah `git fetch` ditambah menggabungkan ke branch kalian.
 
## Branch
 
```bash
git branch                   # melihat daftar branch (yang ada tanda * adalah yang aktif)
git switch -c nama-branch    # membuat branch baru sekaligus pindah ke sana
git switch main              # kembali ke main
git merge nama-branch        # menggabungkan nama-branch ke branch yang sedang aktif
git branch -d nama-branch    # menghapus branch yang sudah digabung
git push -u origin nama-branch   # push branch baru ke GitHub (pertama kali)
```
 
Setelah `git push -u origin nama-branch` pertama kali, selanjutnya kalian cukup `git push`.
 
## Alur Kerja Tim
 
Alur yang disarankan saat mengerjakan sesuatu bersama:
 
1. Pastikan `main` terbaru:
```bash
git switch main
git pull --rebase
```
2. Buat branch baru untuk pekerjaan kalian: `git switch -c nama-fitur`
3. Kerjakan, lalu `git add` dan `git commit -m "..."` secara berkala.
4. Sebelum push, ambil update terbaru dari `main`: `git pull --rebase origin main`
5. Push branch kalian: `git push -u origin nama-fitur`
6. Buka **Pull Request** di GitHub dan minta teman/senior me-review.
7. Setelah di-merge, kembali ke `main`, `git pull --rebase`, lalu hapus branch lama.
Jangan langsung bekerja dan push ke `main` kecuali memang diminta. Detail aturan branch di tim bisa saja berbeda, ikuti arahan dari senior.
 
## Merge Conflict
 
Konflik terjadi ketika dua orang mengubah **baris yang sama**, dan Git tidak tahu mana yang harus dipakai. Jangan panik, ini normal. Git akan menandai file yang konflik seperti ini:
 
```
<<<<<<< HEAD
kode versi kalian
=======
kode versi orang lain
>>>>>>> nama-branch
```
 
Cara menyelesaikannya:
 
1. Buka file yang konflik (`git status` menunjukkan daftarnya).
2. Pilih versi yang benar (atau gabungkan keduanya), lalu **hapus** ketiga baris penanda (`<<<<<<<`, `=======`, `>>>>>>>`).
3. `git add namafile`
4. Lanjutkan prosesnya:
   - Kalau konflik muncul saat `git pull --rebase`: `git rebase --continue`
   - Kalau muncul saat `git merge`: `git commit`
5. Kalau ingin membatalkan dan kembali seperti semula: `git rebase --abort` atau `git merge --abort`.
## Membatalkan Perubahan
 
| Situasi | Command |
|---|---|
| Membuang perubahan di file yang belum di-add (**permanen**) | `git restore namafile` |
| Membatalkan `git add` (file tetap berubah) | `git restore --staged namafile` |
| Mengubah pesan commit terakhir (yang **belum** di-push) | `git commit --amend -m "pesan baru"` |
| Membatalkan commit terakhir, perubahan tetap ada | `git reset --soft HEAD~1` |
| Membatalkan commit yang **sudah** di-push (aman, membuat commit baru) | `git revert <hash>` |
 
> `git restore namafile` tidak bisa di-undo. Dan seperti catatan di bawah: jangan pakai `git reset --hard` atau `git push -f` kecuali kalian paham betul akibatnya dan sudah bertanya ke senior.
 
## .gitignore
 
Tidak semua file layak masuk Git, misalnya hasil build, cache, atau file pribadi. Buat file bernama `.gitignore` di root repo yang berisi daftar yang diabaikan. Contoh untuk workspace ROS2:
 
```
build/
install/
log/
__pycache__/
*.pyc
.vscode/
```
 
Catatan: `.gitignore` tidak berlaku untuk file yang **sudah pernah** di-commit. Untuk itu pakai `git rm --cached namafile` (atau `git rm -r --cached folder`), lalu commit.
 
Jangan pernah meng-commit password, token, atau API key.
 
## Stash
 
Kadang kalian sedang mengerjakan sesuatu yang belum siap di-commit, tapi harus pindah branch. `git stash` menyimpan perubahan sementara:
 
```bash
git stash          # menyimpan perubahan sementara, folder kembali bersih
git stash list     # melihat daftar simpanan
git stash pop      # mengembalikan simpanan terakhir
```
 
## Submodules
 
- Misalkan kalian sedang mengerjakan sesuatu, dan kemudian kode kalian butuh kode orang lain. Kalian git clone ke repo kalian.
- Misal memakai git clone, kalau di push tidak akan masuk. Sehingga ada namanya git submodules.
- Submodules berguna untuk membuat suatu repository menjadi subrepository di repository lain.
- Memakai git submodule memungkinan kalian untuk membuat kode orang lain menjadi bagian dari kode kalian, dan bisa diclone oleh orang lain.
```bash
git submodule add <url-repo> nama-folder          # menambahkan repo orang lain sebagai submodule
git clone --recurse-submodules <url-repo>         # clone repo sekaligus submodule-nya
git submodule update --init --recursive           # mengambil isi submodule kalau lupa --recurse-submodules
```
 
Untuk penjelasan lebih lengkap terkait submodules ada di [sini](https://git-scm.com/book/en/v2/Git-Tools-Submodules).
 
## Catatan Penting
 
Selain modul ini, kalian bisa melihat tutorial Git/GitHub agar kalian bisa memahami cara menggunakan Git untuk di Banyubramanta nantinya di link berikut:
[W3Schools - Git Tutorial](https://www.w3schools.com/git/)
 
Link diatas mencakup bagian yang paling dipakai di Git, yang tentunya nanti kalian akan paling banyak pakai juga. Tetapi ada beberapa note, yaitu:
 
- Pakai git pull --rebase, jangan git pull biasa: commit history lebih clean
- **Jangan pakai -f untuk melakukan apapun. -f berarti force, yang akan melakukan command yang kalian pakai dengan paksa: menghilangkan commit history**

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
 
 
# Tugas
1. Buat repo kalian sendiri dengan format `C10InternshipBanyubramanta_Nama`
2. install ROS2 Jazzy untuk persiapan besok
