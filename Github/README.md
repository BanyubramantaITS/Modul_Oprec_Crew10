# GitHub Team Workflow

Modul resmi **Magang Banyubramanta — Divisi Programming** untuk mempelajari alur kerja kolaborasi tim menggunakan **Git** dan **GitHub** — mulai dari membuat *repository*, manajemen tugas, strategi *branching*, penulisan *commit*, *Pull Request*, *code review*, hingga *merge* dan penyelesaian konflik.

---

## Daftar Isi

- [1. Pengenalan Git & GitHub](#1-pengenalan-git--github)
  - [Perbedaan Git dan GitHub](#perbedaan-git-dan-github)
  - [Mengapa Tim Robotika Wajib Memakai GitHub Workflow](#mengapa-tim-robotika-wajib-memakai-github-workflow)
  - [Istilah Penting dalam Git & GitHub](#istilah-penting-dalam-git--github)
- [2. Persiapan Awal & Membuat Repository di Web GitHub](#2-persiapan-awal--membuat-repository-di-web-github)
  - [Konfigurasi Identitas Git Lokal & Autentikasi GitHub](#konfigurasi-identitas-git-lokal--autentikasi-github)
  - [Membuat Repository Baru di Web GitHub](#membuat-repository-baru-di-web-github)
  - [Mengatur Akses Tim (Collaborators & Organization)](#mengatur-akses-tim-collaborators--organization)
  - [Mengambil Repository ke Komputer Lokal (Clone)](#mengambil-repository-ke-komputer-lokal-clone)
- [3. Manajemen Tugas Tim dengan GitHub Issues & Projects](#3-manajemen-tugas-tim-dengan-github-issues--projects)
  - [Konsep GitHub Issues](#konsep-github-issues)
  - [Cara Membuat Issue yang Baik](#cara-membuat-issue-yang-baik)
  - [Fitur Manajemen Tugas pada Issue](#fitur-manajemen-tugas-pada-issue)
  - [Memantau Progres dengan GitHub Projects](#memantau-progres-dengan-github-projects)
- [4. Branching Strategy & Aturan Main Branch](#4-branching-strategy--aturan-main-branch)
  - [Mengapa Dilarang Push Langsung ke Main](#mengapa-dilarang-push-langsung-ke-main)
  - [Konsep Feature Branch Workflow](#konsep-feature-branch-workflow)
  - [Branch Protection Rules di Web GitHub](#branch-protection-rules-di-web-github)
  - [Konvensi Penamaan Branch](#konvensi-penamaan-branch)
  - [Dua Cara Membuat Branch](#dua-cara-membuat-branch)
- [5. Mengerjakan Tugas, Commit yang Baik, & Push ke GitHub](#5-mengerjakan-tugas-commit-yang-baik--push-ke-github)
  - [Alur Kerja Harian di Lokal](#alur-kerja-harian-di-lokal)
  - [Panduan Conventional Commits](#panduan-conventional-commits)
  - [Mengecek Perubahan dengan git diff](#mengecek-perubahan-dengan-git-diff)
  - [Menjaga Branch Tetap Sinkron dengan Main](#menjaga-branch-tetap-sinkron-dengan-main)
- [6. Pull Request (PR) di Web GitHub](#6-pull-request-pr-di-web-github)
  - [Pengertian Pull Request & Draft PR](#pengertian-pull-request--draft-pr)
  - [Langkah Membuat Pull Request yang Informatif](#langkah-membuat-pull-request-yang-informatif)
- [7. Code Review di Web GitHub](#7-code-review-di-web-github)
  - [Mengapa Code Review Penting](#mengapa-code-review-penting)
  - [Panduan untuk Reviewer](#panduan-untuk-reviewer)
  - [Panduan untuk Author (Pembuat PR)](#panduan-untuk-author-pembuat-pr)
  - [Etika Code Review Tim](#etika-code-review-tim)
- [8. Merge, Menangani Merge Conflict, & Cleanup](#8-merge-menangani-merge-conflict--cleanup)
  - [Tiga Opsi Merge di Web GitHub](#tiga-opsi-merge-di-web-github)
  - [Menangani Merge Conflict](#menangani-merge-conflict)
  - [Cleanup Setelah Merge](#cleanup-setelah-merge)
- [9. Ringkasan Alur Kerja Tim (Cheat Sheet)](#9-ringkasan-alur-kerja-tim-cheat-sheet)
  - [Diagram Alur Kolaborasi Penuh](#diagram-alur-kolaborasi-penuh)
  - [Cheat Sheet Perintah Git Sehari-hari](#cheat-sheet-perintah-git-sehari-hari)
- [10. Tugas Praktik Simulasi Tim](#10-tugas-praktik-simulasi-tim)
  - [Skenario & Langkah Pengerjaan](#skenario--langkah-pengerjaan)
  - [Kriteria Penilaian](#kriteria-penilaian)
- [Referensi](#referensi)

---

## 1. Pengenalan Git & GitHub

Saat mengerjakan proyek perangkat lunak sendirian, mungkin terasa cukup menyimpan folder proyek bernama `program_v1`, `program_v2_fix`, hingga `program_final_beneran`. Namun, cara tersebut akan langsung berantakan ketika 3 hingga 10 orang mengedit kode yang sama secara bersamaan. Untuk itulah kita menggunakan **Git** dan **GitHub**.

### Perbedaan Git dan GitHub

Banyak pemula mengira Git dan GitHub adalah hal yang sama. Keduanya saling melengkapi, tetapi memiliki fungsi yang berbeda:

| Aspek | Git | GitHub |
|---|---|---|
| **Jenis** | *Version Control System* (VCS) terdistribusi | Platform *hosting* & kolaborasi berbasis web |
| **Lokasi Berjalan** | Di komputer lokal (offline, lewat terminal/IDE) | Di *cloud* / server web (`github.com`) |
| **Fungsi Utama** | Mencatat riwayat perubahan file, membuat *branch*, dan menggabungkan versi kode | Menyimpan salinan *repository* pusat, mengelola *Issues*, *Pull Request*, dan *Code Review* |
| **Ketergantungan** | Dapat digunakan tanpa internet | Membutuhkan internet untuk sinkronisasi dan kolaborasi |

Singkatnya: **Git** adalah mesin pencatat riwayat kode di laptop kamu, sedangkan **GitHub** adalah markas besar di internet tempat seluruh tim menyatukan hasil kerja Git mereka.

### Mengapa Tim Robotika Wajib Memakai GitHub Workflow

Di tim robotika bawah air seperti **Banyubramanta**, pengembangan *software* berjalan paralel antar sub-tim—misalnya satu anggota mengerjakan *computer vision* (deteksi *gate*), anggota lain mengkalibrasi *depth sensor* dan kontrol *thruster*, dan anggota lainnya mengembangkan *Behaviour Tree* serta simulasi Gazebo.

Tanpa alur kerja GitHub yang disiplin, masalah berikut sangat mudah terjadi:

1. **Mencegah kode saling menimpa:** Dua orang yang mengedit file yang sama tidak akan saling menimpa hasil kerja secara diam-diam seperti saat berkirim file lewat ZIP atau flashdisk.
2. **Riwayat perubahan terlacak jelas:** Setiap baris perubahan tercatat siapa yang mengubah, kapan diubah, dan apa alasannya.
3. **Mempermudah *debugging* saat uji coba kolam/lomba:** Jika robot tiba-tiba bermasalah setelah pembaruan tertentu, tim bisa melacak *commit* mana yang menyebabkan *bug* atau mengembalikan kode ke versi stabil sebelumnya.
4. **Pembagian kerja paralel yang aman:** Setiap sub-tim dapat mengembangkan fitur baru secara terpisah tanpa merusak kode utama yang sedang dipakai untuk pengujian robot.

### Istilah Penting dalam Git & GitHub

Sebelum masuk ke praktik, pahami terlebih dahulu istilah-istilah inti berikut:

| Istilah | Penjelasan |
|---|---|
| **Repository (Repo)** | Folder proyek yang seluruh riwayat perubahannya dilacak oleh Git (ditandai dengan folder tersembunyi `.git`). |
| **Local vs Remote (`origin`)** | **Local** adalah salinan repo di komputer kamu. **Remote** adalah salinan repo di server GitHub. Secara *default*, nama alias remote utama yang mengarah ke repo GitHub disebut `origin`. |
| **Clone** | Mengunduh salinan penuh *repository* dari GitHub ke komputer lokal untuk pertama kali, lengkap dengan riwayat *commit*-nya. |
| **Commit** | Titik simpan (*snapshot*) perubahan kode di lokal yang disertai pesan penjelasan mengenai apa yang diubah. |
| **Branch** | Jalur pengembangan terpisah dari kode utama, sehingga kamu bebas bereksperimen atau membuat fitur baru tanpa mengganggu kode stabil. |
| **Pull Request (PR)** | Pengajuan resmi di web GitHub untuk menggabungkan perubahan dari suatu *branch* ke *branch* lain (biasanya `main`) agar direview oleh rekan tim terlebih dahulu. |
| **Merge** | Proses menggabungkan riwayat perubahan dari satu *branch* ke *branch* tujuan setelah disetujui. |
| **Fork** | Membuat salinan *repository* milik orang lain/organisasi ke akun GitHub pribadi kita sendiri (umum dipakai saat berkontribusi ke proyek *open source*). |
| **Issue** | Tiket catatan di GitHub untuk melacak laporan *bug*, rencana fitur baru, diskusi teknis, atau daftar tugas tim. |

---

## 2. Persiapan Awal & Membuat Repository di Web GitHub

### Konfigurasi Identitas Git Lokal & Autentikasi GitHub

Sebelum membuat *commit* pertama, beri tahu Git siapa identitas kamu. Nama dan email ini akan menempel pada setiap *commit* yang kamu buat.

```bash
git config --global user.name "Nama Lengkap Kamu"
git config --global user.email "email.github@contoh.com"
```

> [!TIP]
> Gunakan email yang sama dengan akun GitHub kamu (atau email *noreply* dari pengaturan GitHub) agar setiap *commit* otomatis terhubung ke profil GitHub kamu dan muncul di grafik kontribusi.

Untuk memastikan konfigurasi sudah tersimpan, jalankan:

```bash
git config --list
```

Selanjutnya, agar kamu bisa melakukan `git push` dan `git pull` ke *repository* GitHub (terutama yang bersifat *Private*), GitHub mewajibkan autentikasi (login kata sandi biasa sudah tidak didukung di terminal). Ada dua metode yang umum dipakai:

1. **SSH Key (Direkomendasikan untuk laptop pribadi):**
   - Kamu membuat sepasang kunci kriptografi (*public key* dan *private key*) di komputer lokal dengan `ssh-keygen`, lalu menempelkan isi *public key* (`~/.ssh/id_ed25519.pub`) ke menu **Settings -> SSH and GPG keys** di web GitHub.
   - Kelebihannya: setelah terpasang, kamu tidak perlu mengetik token berulang kali setiap kali `push` atau `pull`.
2. **Personal Access Token (PAT) via HTTPS:**
   - Dibuat di web GitHub melalui **Settings -> Developer settings -> Personal access tokens**.
   - Ketika terminal meminta *password* saat `git push` menggunakan URL HTTPS, masukkan token tersebut (bukan *password* akun GitHub).

### Membuat Repository Baru di Web GitHub

Untuk membuat *repository* baru dari awal di web GitHub:

1. Login ke [github.com](https://github.com), klik ikon **`+`** di pojok kanan atas, lalu pilih **New repository**.
2. Isi pengaturan *repository* dengan teliti:
   - **Repository name:** Gunakan penamaan yang konsisten, huruf kecil, dan dipisahkan tanda hubung (`kebab-case`), misalnya `banyubramanta-vision` atau `auv-control-ros2`. Hindari spasi.
   - **Description:** Tulis ringkasan singkat fungsi *repository* tersebut.
   - **Visibility (Public vs Private):**
     - **Public:** Siapa saja di internet dapat melihat isi kode (cocok untuk modul belajar terbuka atau proyek *open source*).
     - **Private:** Hanya pemilik dan anggota yang diundang yang bisa melihat dan mengakses kode (wajib dipilih untuk kode inti kompetisi robot tim).
   - **Add a README file:** Centang opsi ini agar repo langsung memiliki file pembuka `README.md` dan *branch* awal `main`.
   - **Add `.gitignore`:** Pilih template bahasa pemrograman utama proyek (misalnya `Python` atau `C++`), atau buat sendiri secara manual.
   - **Choose a license:** Pilih lisensi jika proyek bersifat *open source* (misalnya `MIT License` yang ringan dan permisif). Untuk repo internal tim yang tertutup, bagian ini boleh dibiarkan *None*.
3. Klik **Create repository**.

#### Peran Penting File `.gitignore`

File `.gitignore` berisi daftar nama file atau folder yang **tidak boleh ikut dilacak dan di-push** ke GitHub. Di proyek robotika (seperti ROS 2 dan Python), proses kompilasi menghasilkan ribuan file sementara berukuran besar yang hanya cocok untuk mesin lokal masing-masing.

Berikut contoh isi `.gitignore` yang aman untuk proyek ROS 2 / Python / C++ tim Banyubramanta:

```gitignore
# Folder hasil build workspace ROS 2 (colcon)
build/
install/
log/

# Cache Python
__pycache__/
*.py[cod]
*.egg-info/
.venv/
venv/

# File rahasia / environment variable
.env
*.key
*.pem

# Pengaturan editor & OS
.vscode/
.idea/
.DS_Store
Thumbs.db

# File biner & model ukuran raksasa (kecuali memang dikelola khusus)
*.bag
*.db3
```

> [!WARNING]
> Jangan pernah meng-commit file `.env`, API key, token, atau *password* ke dalam repository—bahkan di repository *Private* sekalipun. Jika terlanjur ter-push, riwayat Git tetap menyimpannya dan kredensial tersebut harus segera diganti/dicabut.

### Mengatur Akses Tim (Collaborators & Organization)

Agar rekan tim bisa ikut bekerja di *repository* yang sama, pemilik repo harus memberi akses:

1. **Pada Repository Personal:**
   - Buka halaman repo di GitHub -> klik tab **Settings** -> pilih **Collaborators** (di menu samping kiri) -> klik **Add people**.
   - Masukkan *username* atau email GitHub anggota tim, lalu minta mereka menerima undangan (*Accept invitation*) yang masuk ke email atau notifikasi GitHub mereka.
2. **Pada GitHub Organization (seperti akun organisasi tim Banyubramanta):**
   - Anggota dikelompokkan dalam **Teams** (misalnya `divisi-programming`, `subteam-vision`, `subteam-control`).
   - Pengurus dapat mengatur hak akses per tim secara terpusat:
     - **Read:** Hanya bisa melihat dan *clone* kode serta membuka *Issue*.
     - **Write:** Bisa membuat *branch*, *push*, dan membuka *Pull Request* (level standar untuk anggota aktif).
     - **Maintain / Admin:** Bisa mengelola pengaturan repo, *branch protection*, dan menerima *Pull Request* penting.

### Mengambil Repository ke Komputer Lokal (Clone)

Setelah memiliki akses ke *repository*, salin URL repo dari tombol hijau **`<> Code`** di halaman utama repo (pilih tab **SSH** jika sudah setup SSH key, atau **HTTPS** jika menggunakan token):

```bash
# Menggunakan SSH (contoh)
git clone git@github.com:banyubramanta/nama-repo.git

# Atau menggunakan HTTPS (contoh)
git clone https://github.com/banyubramanta/nama-repo.git
```

Setelah selesai, masuk ke direktori hasil *clone* dan pastikan remote `origin` sudah mengarah ke GitHub:

```bash
cd nama-repo
git remote -v
```

---

## 3. Manajemen Tugas Tim dengan GitHub Issues & Projects

Sebelum mulai menulis kode, tim yang rapi selalu mendata pekerjaan terlebih dahulu. Di GitHub, manajemen tugas dilakukan menggunakan **Issues** dan **Projects**.

### Konsep GitHub Issues

**GitHub Issues** adalah papan catatan tugas terpusat di dalam suatu *repository*. Setiap fitur baru, perbaikan *bug*, maupun tugas riset sebaiknya dicatat sebagai satu Issue tersendiri.

Dengan memakai Issues:
- Tidak ada tugas yang terlupa atau tertumpuk di riwayat chat grup.
- Setiap pekerjaan memiliki nomor unik (misalnya `#12`) yang bisa langsung ditautkan ke *branch* dan *Pull Request*.
- Seluruh anggota tim tahu siapa sedang mengerjakan apa.

### Cara Membuat Issue yang Baik

Buka tab **Issues** pada *repository* di web GitHub, lalu klik **New issue**. Pastikan Issue memuat komponen berikut:

1. **Judul yang jelas dan spesifik** (hindari judul samar seperti *"Error kamera"* atau *"Bantu benerin kode"*).
2. **Deskripsi masalah atau tujuan:** Jelaskan konteks singkat, apa yang diharapkan terjadi, dan (jika berupa *bug*) langkah-langkah untuk mereproduksi error beserta pesan errornya.
3. **Acceptance Criteria (Checklist `- [ ]`):** Daftar syarat agar tugas tersebut dianggap selesai.

Contoh penulisan isi Issue yang rapi:

```markdown
### Deskripsi
Node `depth_reader` terkadang menghasilkan nilai lonjakan (spike) ekstrem saat robot berputar cepat. Perlu ditambahkan moving average filter agar pembacaan kedalaman lebih stabil.

### Acceptance Criteria
- [ ] Menambahkan parameter ukuran window filter (default: 5 sampel).
- [ ] Data kedalaman yang dipublikasikan ke topic `/depth/filtered` stabil saat diuji dengan bagfile simulasi.
- [ ] Menambahkan unit test sederhana untuk kasus input kosong/nol.
```

### Fitur Manajemen Tugas pada Issue

Di *sidebar* sebelah kanan halaman Issue, terdapat fitur pengelolaan yang wajib dimanfaatkan tim:

- **Assignees:** Menunjuk satu atau beberapa anggota yang bertanggung jawab mengerjakan Issue tersebut agar tidak dikerjakan ganda oleh orang lain.
- **Labels:** Tag berwarna untuk mengategorikan jenis tugas. Label standar yang umum dipakai:
  - `bug` — sesuatu yang tidak berjalan semestinya.
  - `enhancement` — fitur baru atau peningkatan fungsi yang sudah ada.
  - `documentation` — perbaikan atau penambahan dokumentasi (`README.md`, komentar, panduan).
  - `good first issue` — tugas ringan yang ramah untuk anggota baru/intern.
- **Milestones:** Pengelompokan Issue berdasarkan target *deadline* tertentu, misalnya `Sprint 1 - Pool Test` atau `Persiapan KRI 2026`. Dari *Milestone*, tim bisa melihat persentase progres penyelesaian tugas secara langsung.

### Memantau Progres dengan GitHub Projects

Jika Issues adalah daftar kartu tugasnya, **GitHub Projects** adalah papan **Kanban** visual untuk melihat alur progres seluruh tim dalam satu layar.

Umumnya papan Kanban tim dibagi menjadi 4 kolom status:

| Kolom | Makna |
|---|---|
| **To Do** | Tugas sudah didefinisikan dan siap diambil oleh anggota tim. |
| **In Progress** | Tugas sedang dikerjakan oleh *Assignee* pada *branch*-nya masing-masing. |
| **In Review** | Kode sudah selesai dan *Pull Request* sudah dibuka untuk direview oleh tim. |
| **Done** | *Pull Request* sudah disetujui dan di-*merge* ke `main`; Issue otomatis tertutup. |

---

## 4. Branching Strategy & Aturan Main Branch

### Mengapa Dilarang Push Langsung ke Main

Aturan emas nomor satu dalam kolaborasi tim Banyubramanta adalah:

> **DILARANG KERAS melakukan `commit` atau `push` langsung ke branch `main`!**

Alasan di balik aturan ketat ini:
1. **`main` adalah versi siap pakai:** Saat jadwal uji kolam atau simulasi mendadak, siapa pun harus bisa melakukan `git pull origin main` dan yakin kodenya dapat di-*build* serta dijalankan tanpa error.
2. **Menghindari efek domino:** Satu *commit* yang belum selesai atau masih rusak di `main` akan langsung mengganggu pekerjaan seluruh anggota tim lain yang mengambil kode dari `main`.
3. **Wajib melewati *Code Review*:** Semua kode yang masuk ke `main` harus diperiksa minimal satu rekan tim lain untuk meminimalkan *bug* dan menjaga standar kode.

### Konsep Feature Branch Workflow

Kita menggunakan **Feature Branch Workflow**:
- Branch **`main`** selalu berada dalam kondisi bersih, stabil, dan teruji.
- Setiap kali ingin mengerjakan 1 tugas atau 1 Issue, buatlah **1 *branch* baru** yang bercabang dari kondisi terbaru `main`.
- Seluruh proses *coding*, uji coba, dan revisi dilakukan di dalam *branch* tersebut.
- Setelah selesai, *branch* digabungkan kembali ke `main` melalui mekanisme **Pull Request**, bukan *push* langsung.

### Branch Protection Rules di Web GitHub

Agar aturan larangan *push* langsung ke `main` tidak sekadar menjadi imbauan lisan, aktifkan pengaman otomatis di web GitHub melalui menu **Settings -> Branches -> Add branch protection rule** (atau **Rulesets**):

1. Pada **Branch name pattern**, isi `main`.
2. Centang **Require a pull request before merging**:
   - Centang **Require approvals** dan atur minimal **1** (atau 2 untuk repo kritis) *reviewer* harus menyetujui PR sebelum tombol *Merge* aktif.
   - Centang **Dismiss stale pull request approvals when new commits are pushed** (opsional, agar persetujuan lama otomatis batal jika ada perubahan kode baru setelah di-*approve*).
3. Pastikan opsi *bypass* tidak diberikan sembarangan agar `git push origin main` otomatis ditolak oleh server GitHub.

### Konvensi Penamaan Branch

Nama *branch* harus singkat, huruf kecil semua, menggunakan tanda hubung (`-`), dan diawali prefiks (*prefix*) yang menjelaskan jenis pekerjaannya:

| Prefiks | Kegunaan | Contoh Nama Branch |
|---|---|---|
| `feat/` | Menambah fitur atau kemampuan baru | `feat/gate-detection`, `feat/pid-depth-controller` |
| `fix/` | Memperbaiki *bug* atau error | `fix/sonar-timeout`, `fix/camera-disconnect` |
| `docs/` | Menulis atau memperbarui dokumentasi | `docs/readme-setup`, `docs/api-guide` |
| `refactor/` | Merapikan struktur kode tanpa mengubah fungsi utama | `refactor/thruster-mapper`, `refactor/cleanup-imports` |

> [!NOTE]
> Hindari nama *branch* yang tidak informatif seperti `coba-coba`, `branch-budi`, atau `fix-lagi`. Nama yang deskriptif langsung memberi tahu rekan tim apa isi *branch* tersebut bahkan sebelum membuka kodenya.

### Dua Cara Membuat Branch

Ada dua cara yang sama-sama baik untuk membuat *branch* kerja:

#### Cara 1: Langsung dari Halaman Issue di Web GitHub (Direkomendasikan)

1. Buka halaman **Issue** yang ingin kamu kerjakan di web GitHub.
2. Pada *sidebar* kanan, cari bagian **Development**, lalu klik **Create a branch**.
3. Sesuaikan nama *branch* mengikuti konvensi tim (misalnya `feat/depth-filter`), pastikan sumbernya dari `main`, lalu klik **Create branch**.
4. GitHub akan menampilkan dua perintah untuk mengambil *branch* tersebut ke komputer lokal kamu:

```bash
git fetch origin
git switch feat/depth-filter
```

Keuntungan cara ini: *branch* otomatis terhubung (*linked*) dengan Issue terkait di GitHub.

#### Cara 2: Melalui Terminal Lokal

Pastikan terlebih dahulu kamu berada di `main` dan sudah menarik versi paling baru dari GitHub:

```bash
git switch main
git pull origin main
git switch -c feat/depth-filter
```

*(Catatan: pada Git versi lama, perintah `git switch -c` setara dengan `git checkout -b`.)*

---

## 5. Mengerjakan Tugas, Commit yang Baik, & Push ke GitHub

Setelah berada di *branch* fitur milikmu sendiri, barulah kamu mulai menulis kode dan mengujinya di lokal.

### Alur Kerja Harian di Lokal

Siklus kerja harian seorang *programmer* di dalam *branch*-nya adalah:

1. **Cek posisi branch dan status file:**
   ```bash
   git status
   ```
   Pastikan nama *branch* di baris pertama (`On branch ...`) bukan `main`.
2. **Periksa ulang perubahan baris kode:**
   ```bash
   git diff
   ```
3. **Pilih file yang akan masuk ke dalam *commit* (staging):**
   ```bash
   # Menambahkan file tertentu (lebih aman dan terkontrol)
   git add src/depth_filter.py

   # Atau menambahkan seluruh file yang berubah (pastikan .gitignore sudah rapi)
   git add .
   ```
4. **Simpan perubahan dengan pesan *commit* yang jelas:**
   ```bash
   git commit -m "feat: tambah filter noise sensor kedalaman"
   ```
5. **Kirim (*push*) *branch* lokal ke GitHub:**
   ```bash
   # Saat pertama kali push branch baru ke origin
   git push -u origin feat/depth-filter

   # Untuk push berikutnya di branch yang sama, cukup:
   git push
   ```
   Opsi `-u` (`--set-upstream`) menghubungkan *branch* lokal dengan *branch* di `origin`, sehingga ke depannya cukup mengetik `git push` atau `git pull`.

### Panduan Conventional Commits

Pesan *commit* yang rapi membuat *reviewer* memahami maksud setiap perubahan tanpa harus membaca ratusan baris kode terlebih dahulu. Tim menggunakan format **Conventional Commits**:

```text
<type>: <deskripsi singkat dalam kalimat perintah>
```

Daftar `<type>` yang paling sering dipakai:

| Type | Kapan Digunakan | Contoh Pesan Commit |
|---|---|---|
| `feat` | Menambah fitur baru | `feat: tambah filter noise sensor kedalaman` |
| `fix` | Memperbaiki *bug* | `fix: cegah division by zero pada kalkulasi thrust` |
| `docs` | Mengubah dokumentasi saja | `docs: perbarui panduan instalasi ROS 2` |
| `refactor` | Merapikan kode tanpa mengubah perilaku | `refactor: pisahkan fungsi kalibrasi ke modul terpisah` |
| `test` | Menambah atau memperbaiki *unit test* | `test: tambah test validasi input depth sensor` |
| `chore` | Tugas pemeliharaan, config, atau `.gitignore` | `chore: tambahkan folder log ke gitignore` |

**Perbandingan pesan commit:**
- Kurang baik: `update`, `benerin bug`, `progress malam`, `asdf`
- Baik: `fix: perbaiki timeout pembacaan port serial IMU`

> [!TIP]
> Usahakan membuat **commit kecil yang fokus** (satu *commit* untuk satu perubahan logis), bukan menumpuk puluhan file berbeda dari pekerjaan seminggu ke dalam satu *commit* raksasa.

### Mengecek Perubahan dengan `git diff`

Biasakan memeriksa *diff* sebelum menjalankan `git commit` agar baris *debugging* sementara (seperti `print("tes123")`) atau perubahan tidak sengaja tidak ikut terkirim:

- `git diff` — melihat perubahan yang belum di-`git add`.
- `git diff --staged` — melihat perubahan yang sudah di-`git add` dan siap di-`commit`.

### Menjaga Branch Tetap Sinkron dengan Main

Saat kamu mengerjakan fitur selama beberapa hari, rekan tim lain mungkin sudah me-*merge* pekerjaan mereka ke `main`. Agar *branch* kamu tidak tertinggal jauh (dan meminimalkan risiko *merge conflict* besar di akhir), tarik pembaruan `main` secara berkala:

```bash
# Cek kondisi terbaru di remote tanpa langsung mengubah file kerja
git fetch origin

# Gabungkan pembaruan terbaru dari origin/main ke branch kamu saat ini
git pull origin main
```

---

## 6. Pull Request (PR) di Web GitHub

Ketika tugas pada *branch* sudah selesai dan diuji di lokal, langkah berikutnya adalah membuka **Pull Request (PR)** di web GitHub.

### Pengertian Pull Request & Draft PR

**Pull Request** adalah permintaan resmi kepada tim untuk meninjau (*review*) kode di *branch* kamu dan menggabungkannya ke *branch* tujuan (`main`). PR menjadi ruang diskusi teknis sebelum kode menjadi bagian permanen dari proyek.

Jika pekerjaan kamu **belum selesai**, tetapi kamu ingin meminta masukan awal mengenai struktur kode atau memastikan arah desainnya sudah benar, gunakan **Draft Pull Request** (*Create draft pull request* pada dropdown tombol hijau **Create pull request**). Draft PR menandakan kepada tim bahwa kode masih *work in progress* (WIP) dan **belum boleh di-merge**. Saat sudah siap, kamu tinggal menekan tombol **Ready for review**.

### Langkah Membuat Pull Request yang Informatif

Setelah kamu melakukan `git push` ke GitHub, biasanya akan muncul banner kuning bertuliskan **Compare & pull request** di halaman utama *repository* (atau buka tab **Pull requests -> New pull request**).

Perhatikan poin-poin berikut sebelum menekan tombol **Create pull request**:

1. **Pastikan arah merge sudah benar:**
   Cek bagian atas form PR:
   ```text
   base: main  <--  compare: feat/depth-filter
   ```
   Artinya perubahan dari `feat/depth-filter` (`compare`) akan digabungkan **masuk ke** `main` (`base`). Jangan sampai terbalik.

2. **Tulis Judul & Deskripsi PR yang Informatif:**
   Judul PR dapat mengikuti gaya *Conventional Commits* (misalnya `feat: tambah moving average filter untuk depth sensor`). Pada bagian deskripsi, jelaskan:
   - **Apa yang diubah:** Ringkasan file/komponen yang disentuh.
   - **Kenapa diubah:** Konteks masalah atau tujuan fitur.
   - **Cara menguji & bukti hasil:** Perintah yang dijalankan untuk mengetes, serta *screenshot* / log terminal / video simulasi jika ada.

3. **Linking Issue Secara Otomatis:**
   Sertakan kata kunci penutup Issue pada deskripsi PR diikuti tanda `#` dan nomor Issue, misalnya:
   - `Closes #12`
   - `Fixes #12`
   - `Resolves #12`

   Dengan menulis `Closes #12`, GitHub akan otomatis menutup Issue `#12` begitu PR ini berhasil di-*merge* ke `main`.

4. **Atur Metadata di Sidebar Kanan PR:**
   - **Reviewers:** Pilih minimal 1–2 rekan tim (atau senior/mentor divisi) yang bertugas memeriksa kode kamu.
   - **Assignees:** Pilih dirimu sendiri (pemilik PR).
   - **Labels:** Beri label yang sesuai dengan jenis perubahan (misal `enhancement` atau `bug`).

---

## 7. Code Review di Web GitHub

### Mengapa Code Review Penting

*Code Review* bukanlah ajang mencari-cari kesalahan pribadi, melainkan mekanisme pengaman kualitas tim. Manfaat utamanya:
- Menangkap *bug* logika atau *edge case* yang terlewat oleh pembuat kode.
- Memastikan gaya kode konsisten, bersih, dan mudah dipahami anggota lain.
- Menjadi sarana **transfer ilmu**: anggota baru belajar praktik terbaik dari senior, dan seluruh tim memahami perubahan apa saja yang masuk ke robot.

### Panduan untuk Reviewer

Saat kamu ditunjuk menjadi *Reviewer* pada sebuah PR:

1. Buka halaman PR, baca deskripsi dan Issue terkait agar paham konteks tujuannya, lalu pindah ke tab **Files changed**.
2. Pahami tampilan *diff* baris per baris:
   - Baris berwarna **merah (`-`)** adalah kode lama yang dihapus.
   - Baris berwarna **hijau (`+`)** adalah kode baru yang ditambahkan.
3. **Memberikan Inline Comment:**
   - Arahkan kursor ke nomor baris kode tertentu dan klik ikon **`+`** berwarna biru untuk memberi komentar langsung pada baris tersebut.
   - Kamu juga bisa menggunakan fitur **Suggest a change** (ikon `±` pada toolbar komentar) untuk menulis usulan kode pengganti secara langsung agar *Author* tinggal menekan tombol *Commit suggestion*.
4. **Mengirim Keputusan Review:**
   Klik tombol hijau **Review changes** di kanan atas tab *Files changed*, lalu pilih salah satu dari 3 status berikut:
   - **Comment:** Memberikan masukan atau pertanyaan umum tanpa secara eksplisit menyetujui atau menolak PR.
   - **Approve:** Kode sudah baik, sesuai kriteria, dan siap di-*merge* ke `main`.
   - **Request changes:** Terdapat masalah/bug atau perbaikan wajib yang harus diselesaikan *Author* terlebih dahulu sebelum PR boleh di-*merge*.

### Panduan untuk Author (Pembuat PR)

Saat PR kamu mendapat komentar atau status *Request changes*:

1. Baca komentar dengan tenang dan tanggapi secara profesional (berikan alasan teknis jika ada keputusan desain yang perlu dijelaskan).
2. Lakukan perbaikan kode di komputer lokal **pada branch yang sama** (jangan membuat *branch* baru atau PR baru!).
3. Jalankan `git add`, `git commit`, dan `git push` kembali ke *branch* tersebut. Halaman PR di web GitHub akan **otomatis ter-update** dengan *commit* terbaru kamu.
4. Setelah perbaikan sesuai masukan *reviewer*, balas komentarnya dan klik tombol **Resolve conversation** untuk menandai diskusi pada baris tersebut sudah beres.
5. Jika status sebelumnya *Request changes*, klik ikon *Re-request review* di sebelah nama *reviewer* agar mereka memeriksa ulang dan memberikan **Approve**.

### Etika Code Review Tim

Agar suasana kolaborasi tetap sehat dan produktif di Magang Banyubramanta:
- **Kritik kodenya, bukan orangnya:** Gunakan kalimat objektif seperti *"Fungsi ini berisiko division by zero jika input 0, bagaimana kalau ditambahkan pengecekan?"* daripada *"Kodinganmu ngawur."*
- **Spesifik dan konstruktif:** Jangan hanya berkomentar *"Ini jelek"*, sertakan alasan mengapa bermasalah dan beri contoh opsi perbaikannya.
- **Tanyakan bila ragu:** Gunakan kalimat pertanyaan jika tidak yakin maksud suatu logika.
- **Apresiasi kode yang bagus:** Tidak ada salahnya memberi komentar positif saat rekan tim menulis solusi yang sangat rapi atau efisien.

---

## 8. Merge, Menangani Merge Conflict, & Cleanup

Setelah PR mendapatkan *Approve* dan seluruh cek (serta diskusi) selesai, tombol **Merge** di bagian bawah halaman PR akan menyala hijau dan siap diklik.

### Tiga Opsi Merge di Web GitHub

GitHub menyediakan 3 metode penggabungan yang bisa dipilih melalui menu *dropdown* di samping tombol Merge:

| Opsi Merge | Cara Kerja | Kapan Dipakai |
|---|---|---|
| **Create a merge commit** | Memindahkan semua *commit* dari *branch* PR ke `main` sekaligus membuat 1 *merge commit* baru sebagai penanda titik penggabungan. | Saat ingin menyimpan seluruh riwayat detail tiap *commit* di *branch* fitur apa adanya. |
| **Squash and merge** | Menggabungkan seluruh *commit* di *branch* PR (termasuk *commit* kecil hasil revisi *code review*) menjadi **1 *commit* tunggal yang bersih** di `main`. | **Paling sering direkomendasikan tim** agar riwayat `main` rapi (1 PR = 1 fitur/perbaikan = 1 commit). |
| **Rebase and merge** | Memindahkan ulang *commit*-*commit* dari *branch* PR ke ujung `main` secara linear tanpa membuat *merge commit*. | Saat ingin riwayat *commit* tetap terpisah per langkah tetapi dalam garis lurus tanpa percabangan. |

### Menangani Merge Conflict

#### Mengapa Merge Conflict Terjadi?
*Merge conflict* terjadi ketika dua orang mengubah **baris yang sama pada file yang sama** di dua *branch* berbeda (atau satu orang menghapus file sementara orang lain mengeditnya), sehingga Git tidak berani memutuskan perubahan mana yang harus dipertahankan.

#### Penanda Conflict pada File
Ketika *conflict* muncul, Git menyisipkan penanda khusus di dalam file yang bermasalah:

```text
<<<<<<< HEAD (atau nama branch kamu)
depth_limit = 5.0  # kode versi branch kamu
=======
depth_limit = 3.5  # kode versi branch main
>>>>>>> main
```

- Bagian antara `<<<<<<<` dan `=======` adalah kode dari *branch* saat ini (atau *branch* fitur).
- Bagian antara `=======` dan `>>>>>>>` adalah kode dari *branch* masuk (misalnya `main`).

#### Cara Menyelesaikan Merge Conflict

**Opsi A: Lewat Web GitHub (Untuk Kasus Sederhana)**
Jika di halaman PR tombol Merge terkunci dengan peringatan *"This branch has conflicts that must be resolved"*, klik tombol **Resolve conflicts**:
1. Cari penanda `<<<<<<<`, `=======`, `>>>>>>>` di editor web GitHub.
2. Pilih kode mana yang benar (atau gabungkan keduanya), lalu **hapus seluruh baris penanda conflict** (`<<<<<<<`, `=======`, `>>>>>>>`).
3. Klik **Mark as resolved** di kanan atas, lalu klik **Commit merge**.

**Opsi B: Lewat Terminal Lokal (Direkomendasikan untuk Kasus Kompleks agar Bisa Diuji Ulang)**
1. Pastikan kamu berada di *branch* fitur kamu dan tarik pembaruan `main`:
   ```bash
   git switch feat/depth-filter
   git pull origin main
   ```
2. Git akan memberitahu file mana saja yang mengalami `CONFLICT`. Buka file tersebut di editor (seperti VS Code), perbaiki kode yang bentrok, dan hapus semua penanda `<<<<<<<`, `=======`, `>>>>>>>`.
3. **Jalankan ulang program/test** untuk memastikan hasil penggabungan berjalan normal dan tidak syntax error!
4. Simpan perubahan dan *push* kembali ke GitHub:
   ```bash
   git add <file-yang-sudah-diperbaiki>
   git commit -m "chore: selesaikan merge conflict dengan main"
   git push
   ```
   Setelah itu, PR di web GitHub akan kembali bersih dan siap di-*merge*.

### Cleanup Setelah Merge

Pekerjaan tidak berhenti saat PR di-*merge*! Lakukan pembersihan agar *repository* lokal dan GitHub tidak dipenuhi puluhan *branch* usang:

1. **Di Web GitHub:** Setelah menekan *Confirm merge*, langsung klik tombol **Delete branch** yang muncul di halaman PR.
2. **Di Komputer Lokal:** Kembali ke `main`, tarik kode terbaru hasil *merge*, lalu hapus *branch* lokal bekas PR:
   ```bash
   git switch main
   git pull origin main
   git branch -d feat/depth-filter
   ```
   *(Opsional)* Untuk menghapus referensi *branch* remote yang sudah dihapus di GitHub agar daftar lokal tetap bersih, jalankan `git fetch --prune`.

---

## 9. Ringkasan Alur Kerja Tim (Cheat Sheet)

### Diagram Alur Kolaborasi Penuh

Berikut siklus lengkap kolaborasi tim dari awal tugas hingga pembersihan *branch*:

```text
+---------------+     +---------------+     +--------------------+     +---------------+
|  Buat / Ambil | --> | Create Branch | --> |  Coding & Testing  | --> |  git add &    |
|  GitHub Issue |     | (dari main)   |     |  di Branch Fitur   |     |  git commit   |
+---------------+     +---------------+     +--------------------+     +---------------+
                                                                               |
                                                                               v
+---------------+     +---------------+     +--------------------+     +---------------+
| Delete Branch | <-- | Approve &     | <-- | Code Review di PR  | <-- |  git push &   |
| & Pull Main   |     | Merge ke main |     | (Fix jika ada)     |     |  Open PR      |
+---------------+     +---------------+     +--------------------+     +---------------+
```

Atau dalam bentuk diagram alur *flowchart*:

```mermaid
flowchart LR
    A[Buat / Ambil Issue] --> B[Create Branch dari main]
    B --> C[Code, Test & Commit]
    C --> D[Push Branch ke Origin]
    D --> E[Open Pull Request]
    E --> F{Code Review}
    F -- Request Changes --> G[Perbaiki, Commit & Push Ulang]
    G --> F
    F -- Approve --> H[Merge ke main]
    H --> I[Delete Branch & Pull main]
```

### Cheat Sheet Perintah Git Sehari-hari

| Perintah | Fungsi | Contoh Penggunaan |
|---|---|---|
| `git clone <url>` | Mengunduh *repository* dari GitHub ke lokal | `git clone git@github.com:org/repo.git` |
| `git status` | Melihat *branch* aktif dan status file yang diubah | `git status` |
| `git diff` | Melihat detail perubahan baris kode sebelum *commit* | `git diff` |
| `git fetch origin` | Mengambil info pembaruan *remote* tanpa mengubah file lokal | `git fetch origin` |
| `git pull origin main` | Menarik dan menggabungkan *update* terbaru `main` dari GitHub | `git pull origin main` |
| `git switch <branch>` | Berpindah ke *branch* yang sudah ada | `git switch main` |
| `git switch -c <branch>` | Membuat *branch* baru dan langsung pindah ke sana | `git switch -c feat/imu-calib` |
| `git add <file>` | Menandai file untuk masuk ke *commit* berikutnya | `git add src/imu.py` |
| `git commit -m "<pesan>"` | Menyimpan *snapshot* perubahan dengan pesan *commit* | `git commit -m "fix: koreksi offset yaw"` |
| `git push -u origin <branch>` | Mengirim *branch* baru pertama kali ke GitHub | `git push -u origin feat/imu-calib` |
| `git push` | Mengirim *commit* terbaru pada *branch* yang sudah terhubung | `git push` |
| `git branch -d <branch>` | Menghapus *branch* lokal yang sudah di-*merge* | `git branch -d feat/imu-calib` |

---

## 10. Tugas Praktik Simulasi Tim

Untuk memastikan kalian benar-benar menguasai alur kerja kolaborasi GitHub sebelum mengerjakan kode robot sesungguhnya, kerjakan simulasi mini berikut secara **berpasangan atau berkelompok (2–3 orang)**.

### Skenario & Langkah Pengerjaan

1. **Setup Repository & Proteksi Branch (Oleh 1 Orang sebagai *Repo Owner*):**
   - Buat sebuah *repository* baru di GitHub dengan nama `banyubramanta-git-latihan-<nama-kelompok>` lengkap dengan inisialisasi `README.md` dan file `.gitignore` (sertakan pola umum seperti `__pycache__/`, `build/`, `install/`, `log/`, `.env`).
   - Undang anggota kelompok lain melalui **Settings -> Collaborators**.
   - Aktifkan **Branch Protection Rules** pada branch `main` (wajib melalui *Pull Request* dan minimal 1 *approval* sebelum *merge*).
   - Seluruh anggota melakukan `git clone` ke komputer masing-masing.

2. **Buat Daftar Tugas dengan GitHub Issues:**
   - Buat minimal **2 Issue** terpisah di *repository* tersebut (misalnya: *Issue #1: Tambah profil biodata anggota A* dan *Issue #2: Tambah script Python sederhana / catatan modul anggota B*).
   - Lengkapi setiap Issue dengan **deskripsi**, *checklist* (*acceptance criteria*), **Assignee**, dan **Label** yang sesuai (misalnya `documentation` atau `enhancement`).

3. **Kerjakan di Branch Terpisah & Commit Rapi:**
   - Setiap anggota membuat *branch* masing-masing sesuai konvensi (contoh: `feat/profil-budi`, `feat/script-kalkulator`).
   - Kerjakan tugas pada *branch* masing-masing, cek dengan `git status` dan `git diff`, lalu buat *commit* menggunakan format **Conventional Commits** sebelum melakukan `git push`.

4. **Buka Pull Request & Lakukan Code Review Nyata:**
   - Buka **Pull Request** menuju `main` yang terhubung dengan Issue menggunakan kata kunci penutup (contoh: `Closes #1`).
   - Tugaskan anggota lain di kelompok sebagai **Reviewer**.
   - **Simulasi Revisi Review:** *Reviewer* wajib membuka tab *Files changed*, memberikan minimal **1 komentar konstruktif** atau **Request changes** pada baris tertentu (misalnya meminta perbaikan format Markdown, komentar kode, atau penamaan variabel).
   - *Author* memperbaiki kode di *branch* yang sama, melakukan `commit` dan `push` ulang, menyelesaikan diskusi (*Resolve conversation*), lalu meminta review ulang hingga mendapat status **Approve**.

5. **Merge & Cleanup:**
   - Lakukan **Squash and merge** ke `main`, lalu pastikan Issue terkait otomatis tertutup.
   - Hapus *branch* bekas PR di web GitHub (**Delete branch**).
   - Seluruh anggota melakukan sinkronisasi di terminal lokal (`git switch main`, `git pull origin main`, dan `git branch -d <nama-branch>`).

---

## Referensi

- [GitHub Docs — GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow)
- [GitHub Docs — GitHub Issues](https://docs.github.com/en/issues)
- [GitHub Docs — Pull Requests](https://docs.github.com/en/pull-requests)
- [Conventional Commits Specification](https://www.conventionalcommits.org/)
