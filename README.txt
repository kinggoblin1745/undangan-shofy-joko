PANDUAN LENGKAP ASET — UNDANGAN DIGITAL SHOFY & JOKO
====================================================

IDENTITAS MEMPELAI
Mempelai wanita: Nur Aulia Shofy
Putri dari H. Tata Taryana dan Hj. Fathonah

Mempelai pria: M Joko Syahid
Putra dari Achmad Jazair dan Siti Saroh

ACARA
18 Januari 2027 | Pukul 08.00 WIB – selesai
RT 02 / RW 09, Desa Bakalan, Kecamatan Bugul Kidul, Kota Pasuruan
Google Maps: https://maps.app.goo.gl/13rHVJ6eASoXWTwt5

====================================================
A. PANDUAN UKURAN GAMBAR
====================================================
Semua ukuran di bawah adalah ukuran kanvas yang disarankan dalam pixel (px).
Buat gambar pada ukuran tersebut agar tajam di layar HP. Jika ingin membuat versi
lebih besar, gandakan semua dimensi dengan rasio yang sama.

1. BACKGROUND WEBSITE
   Folder: assets/backgrounds/
   Nama: background-utama.jpg
   Ukuran: 1080 x 1920 px
   Rasio: 9:16 (vertikal)
   Format: JPG atau WebP, kualitas tinggi.
   Buat tanpa tulisan, nama, tanggal, tombol, atau foto pasangan.

   Jika membuat background terpisah untuk tiap bagian:
   - background-cover.jpg       : 1080 x 1920 px
   - background-ayat.jpg        : 1080 x 1920 px
   - background-profil.jpg      : 1080 x 1920 px
   - background-countdown.jpg   : 1080 x 1920 px
   - background-acara.jpg       : 1080 x 1920 px
   Catatan: gunakan satu background utama jika tidak membutuhkan latar berbeda.

2. ORNAMEN BUNGA DAN DAUN TRANSPARAN
   Folder: assets/flowers/
   Format: PNG transparan atau WebP transparan. Jangan gunakan JPG.
   Ukuran kanvas yang disarankan:
   - Rangkaian bunga vertikal kiri/kanan : 500 x 1400 px
   - Bunga sudut kiri/kanan              : 600 x 600 px
   - Bunga gantung                       : 500 x 1000 px
   - Garland/rangkaian bunga horizontal : 1400 x 600 px
   - Ranting/daun memanjang              : 400 x 1200 px
   - Ornamen bunga kecil                 : 512 x 512 px
   - Kelopak/daun kecil                  : 300 x 300 px
   - Taburan bunga kecil                 : 800 x 800 px
   Sisakan area transparan di sekeliling objek. Objek harus terpotong rapi.

3. FOTO PASANGAN TRANSPARAN (DIGUNAKAN WEBSITE)
   Folder: assets/portraits/
   Nama file: couple.png
   Ukuran file yang disediakan: 1483 x 1800 px
   Format: PNG transparan dengan alpha channel.
   Foto ini berisi Shofy dan Joko dalam satu gambar. Website menggunakan
   file yang sama pada halaman pembuka dan bagian Mempelai. Jangan ubah nama
   file atau lokasinya.

4. FRAME FOTO INDIVIDUAL
   Frame individual lama tidak lagi digunakan pada tampilan foto pasangan.
   File frame-shofy.png dan frame-joko.png tetap disimpan sebagai aset cadangan.

5. ORNAMEN KARTU INFORMASI (OPSIONAL)
   - Kartu ayat / kutipan                  : 1080 x 1200 px
   - Kartu akad nikah                      : 1080 x 1400 px
   - Kartu resepsi                         : 1080 x 1400 px
   - Bingkai countdown / save the date     : 1080 x 900 px
   Format: PNG transparan atau WebP transparan.
   Jangan masukkan teks acara ke ornamen kartu; teks akan ditampilkan oleh website.

6. MUSIK
   Folder: assets/
   Nama file: music.mp3
   Format: MP3. Musik mulai setelah pengunjung menekan tombol Buka Undangan.

7. FONT TULISAN BERSAMBUNG
   Folder: fonts/
   Nama file: josephsophia.otf
   Format: OpenType Font (OTF). Jangan ubah nama atau lokasi file.

====================================================
B. CARA MENAMBAHKAN ORNAMEN BUNGA
====================================================
Masukkan setiap gambar bunga/daun ke folder assets/flowers/.
Setiap gambar harus memiliki background transparan.

PENTING: GitHub Pages tidak menyediakan cara bagi JavaScript untuk memindai
folder dan menemukan semua nama file secara otomatis. Karena itu, setiap file
ornamen harus didaftarkan satu kali di assets/flowers/manifest.json.

Contoh isi manifest.json:
[
  {"file":"bunga-kiri.png","position":"left","width":"260px","top":"8%","depth":0.10,"opacity":0.95,"rotate":-8,"duration":"22s"},
  {"file":"bunga-kanan.png","position":"right","width":"240px","top":"42%","depth":0.16,"opacity":0.90,"rotate":7,"duration":"26s"},
  {"file":"bunga-sudut.png","position":"center","width":"150px","top":"76%","depth":0.06,"opacity":1,"rotate":0,"duration":"20s"}
]

Tambahkan satu objek untuk setiap gambar. Pisahkan objek dengan koma.
Jangan menambahkan koma setelah objek terakhir.

ARTI PENGATURAN:
- file     : nama file yang ada di folder assets/flowers/.
- position : posisi horizontal; left, right, atau center.
- width    : lebar tampilan, misalnya 240px atau 24vw.
- top      : posisi vertikal, misalnya 12% atau 500px.
- depth    : kekuatan parallax. Gunakan 0.04–0.20; angka kecil lebih halus.
- opacity  : tingkat terlihat, dari 0 (tidak terlihat) sampai 1 (penuh).
- rotate   : rotasi awal dalam derajat.
- duration : lama satu siklus gerakan melayang. 20s–30s memberi gerakan pelan.

Gunakan nama file sederhana tanpa spasi, misalnya bunga-putih-kiri.png.
Pastikan huruf besar/kecil pada nama file sama persis dengan manifest.json.

====================================================
C. STRUKTUR FOLDER DAN NAMA FILE
====================================================
undangan-shofy-joko/
  index.html
  README.txt
  fonts/
    josephsophia.otf
    README.txt
  assets/
    site-config.json
    music.mp3                 (tambahkan sendiri)
    backgrounds/
      background-utama.jpg    (1080 x 1920 px)
    flowers/
      manifest.json
      bunga-kiri.png          (500 x 1400 px, transparan)
      bunga-kanan.png         (500 x 1400 px, transparan)
      bunga-sudut.png         (600 x 600 px, transparan)
    portraits/
      couple.png              (1483 x 1800 px, transparan)

Nama di dalam tanda kurung hanya panduan ukuran, bukan bagian dari nama file.
File contoh bunga di atas perlu kamu buat sendiri dan daftarkan di manifest.json.

====================================================
D. CARA MEMASANG FILE ASET
====================================================
1. Buat background sendiri dengan ukuran 1080 x 1920 px, lalu simpan sebagai
   assets/backgrounds/background-utama.jpg.
2. Buat ornamen bunga/daun satu per satu sesuai ukuran di bagian A.
3. Ekspor ornamen sebagai PNG transparan atau WebP transparan.
4. Masukkan ornamen ke assets/flowers/ dan daftarkan nama filenya di manifest.json.
5. Simpan foto transparan dengan nama assets/portraits/shofy.png dan joko.png.
6. Simpan musik sebagai assets/music.mp3.
7. Jangan memindahkan fonts/josephsophia.otf atau mengubah namanya.

====================================================
E. UPLOAD KE GITHUB PAGES
====================================================
1. Ekstrak ZIP.
2. Buka repository GitHub kamu.
3. Upload seluruh isi folder undangan-shofy-joko ke root repository.
   Pastikan index.html berada langsung di root repository.
4. Pastikan folder assets dan fonts ikut ter-upload.
5. Buka Settings > Pages.
6. Pilih Deploy from a branch, branch main, folder /(root), lalu Save.
7. Tunggu proses deploy selesai, kemudian buka alamat GitHub Pages.

====================================================
CATATAN PENTING
====================================================
- Sisakan ruang tengah pada background untuk teks dan foto.
- Buat bunga sebagai file terpisah dari background agar dapat bergerak sendiri.
- Jangan menaruh tulisan atau tanggal ke dalam background gambar.
- Pastikan PNG benar-benar transparan, bukan pola kotak-kotak yang ikut tersimpan.
- Untuk layar HP, utamakan komposisi vertikal 9:16.
- Gunakan ukuran dan rasio yang konsisten agar aset tidak tampak gepeng atau terpotong.


====================================================
F. PERBAIKAN PEMUATAN ASET
====================================================
index.html sudah disesuaikan dengan nama dan lokasi aset pada ZIP ini.
Background, foto mempelai, dan ornamen dimuat menggunakan path relatif langsung,
sehingga dapat dibuka dengan klik dua kali (file://) maupun melalui GitHub Pages.
Manifest bunga juga sudah diisi dengan daftar ornamen yang tersedia.
Jangan memindahkan folder assets atau fonts dari struktur ZIP ini.


REVISI NAMA COVER:
- Label Shofy dan Joko dipindahkan ke luar frame, tepat di bawah foto.
- Label memakai font lokal fonts/josephsophia.otf (Joseph Sophia), ukuran besar.

REVISI FINAL ORNAMEN:
Tiga ornamen SVG bawaan (garland atas, shape kiri, shape kanan) sudah dihapus dari HTML.
Aturan CSS juga mematikan .garland dan .side-flower agar shape tersebut tidak muncul kembali.
Ornamen bunga PNG milik pengguna dan manifest bunga tetap dipertahankan.
Nama Shofy/Joko tetap berada di bawah foto dan menggunakan fonts/josephsophia.otf.

REVISI COVER TERBARU:
- Nama Shofy dan Joko di bawah foto cover dihapus.
- Nama lengkap pada bagian profil mempelai tetap dipertahankan.
- File frame-shofy.png dan frame-joko.png tidak diubah.

PERBAIKAN FRAME COVER:
- Menghapus frame CSS berbentuk lengkungan/rounded rectangle.
- Menghapus garis putus-putus CSS di dalam foto.
- Menghapus garis horizontal di sekitar tanggal tepat di bawah foto.
- Frame asli assets/flowers/frame-shofy.png dan frame-joko.png tetap digunakan tanpa diedit.

REVISI LAYER FOTO COVER:
- frame-shofy.png dan frame-joko.png berada di layer belakang (z-index 1).
- Foto transparan Shofy dan Joko berada di layer depan (z-index 2).
- Frame PNG asli tetap digunakan; tidak ada perubahan pada gambar frame.

REVISI BAGIAN MEMPELAI:
- Kartu foto mempelai memakai frame PNG asli frame-shofy.png dan frame-joko.png.
- Frame PNG berada di belakang foto (z-index 1).
- Foto transparan berada di depan frame (z-index 2).
- Border, lengkungan, background, dan clipping CSS pada wadah foto dihilangkan.
- Nama lengkap dan informasi orang tua tetap dipertahankan.

KOREKSI TAMPILAN KARTU MEMPELAI:
- Background kartu ivory dan layout teks kartu dipertahankan.
- Area foto dibuat transparan, tanpa kotak ivory tambahan.
- Frame PNG asli ditempatkan di belakang foto; foto berada di depan.
- Ukuran area foto dikunci agar tidak menimpa nama dan informasi keluarga.


====================================================
CATATAN FOTO PASANGAN TERBARU
====================================================
Website sudah diubah untuk menggunakan satu foto pasangan:
assets/portraits/couple.png

Foto ditampilkan di halaman pembuka dan bagian Mempelai. Detail nama dan
informasi orang tua tetap ditampilkan dalam dua kolom terpisah.
Waktu acara dan countdown menggunakan pukul 08.00 WIB.


FOTO PASANGAN TUNGGAL DAN JAM ACARA
Foto tunggal: assets/portraits/shofy&joko.png
Dipakai di halaman pembuka dan bagian Mempelai; biodata tetap dua kartu terpisah.
Jam acara dan countdown: 10.00 WIB.
