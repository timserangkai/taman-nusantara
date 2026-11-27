![Taman Nusantara](docs/images/banner.png)

# Taman Nusantara

**Jelajahi. Pelajari. Lestarikan — bersama.**

Taman Nusantara adalah platform pariwisata budaya digital 3D yang berjalan sepenuhnya di peramban: pengunjung menjelajahi peta kepulauan Indonesia berbasis poligon geografis riil, berjalan di dunia tiga dimensi berisi 32 model rumah adat, mempelajari filosofi arsitekturnya lewat kuis, dan ikut menentukan perkembangan dunia tersebut lewat musyawarah digital. Tidak ada instalasi, tidak ada akun, tidak ada server yang wajib berjalan — satu halaman web yang dibuka dari perangkat apa pun.

Submisi ini diajukan untuk **Kategori 03: Digital Cultural Tourism Experience**, dengan dukungan fitur untuk Kategori 04 (Cultural Learning) dan Kategori 05 (Cultural Community).

![Peta kepulauan Nusantara](docs/screenshots/01-peta-kepulauan.png)
![Dunia 3D Pendopo Joglo, Jawa Tengah](docs/screenshots/02-pulau-jawa-3d.png)
![Modul belajar: khazanah, inspeksi 360°, dan kuis](docs/screenshots/03-modal-belajar-kuis.png)

---

## Masalah yang Dijawab

Tiga kendala membuat pelestarian budaya melalui media digital sulit berjalan. Pertama, katalog foto dan video 2D menyampaikan bentuk fisik rumah adat dengan buruk — proporsi atap, sistem panggung, dan detail ukiran hanya bisa dipahami kalau orang bisa mengelilingi bangunannya. Kedua, jarak geografis: mengunjungi Wae Rebo, Tana Toraja, atau pegunungan Papua butuh biaya dan waktu yang tidak realistis untuk pelajar. Ketiga, media edukasi budaya yang ada bersifat satu arah — penonton tidak pernah ikut andil, sehingga keterlibatan berhenti di tontonan.

Taman Nusantara menjawab ketiganya dengan pendekatan yang sama: membuat pengunjung menjadi penjelajah yang hadir secara spasial, bukan pembaca yang melirik.

## Cakupan Konten

Dunia ini mencakup tujuh gugus kepulauan — Sumatera, Jawa, Kalimantan, Sulawesi, Nusa Tenggara, Maluku, dan Papua — dengan 16 kawasan provinsi aktif dan 32 model rumah adat. Setiap model dibangun secara prosedural dengan proporsi yang diaudit terhadap referensi arsitektur vernakular: bentuk atap gonjong Rumah Gadang, atap perahu Tongkonan dengan tanduk kerbau, bubungan tinggi Banjar bersudut 45°, hingga kubah raksasa Mbaru Niang. Di luar geometri, setiap bangunan memuat ensiklopedia singkat — pakaian adat, tarian, upacara, senjata tradisional, dan musik daerahnya — dengan sumber referensi yang dicantumkan.

Tiga model (Souraja, Banua Tada, Sasadu) sengaja tercatat dalam audit internal sebagai yang paling jauh dari bentuk aslinya, dan menjadi prioritas perbaikan berikutnya. Kami memilih mencatat kekurangan ini alih-alih mengklaim semua model sempurna.

## Bagaimana Aplikasi Ini Bekerja

Pengalaman dibagi dua mode. Mode pertama adalah peta dua dimensi kepulauan Nusantara, digambar dari array poligon koordinat geografis Indonesia yang sama yang dipakai untuk membangun terrain tiga dimensi — satu sumber data geometri untuk dua representasi, sehingga bentuk pulau di peta dan di dunia 3D selalu konsisten. Mode kedua adalah dunia tiga dimensi per pulau, dengan avatar yang bisa berjalan, berlari, melompat, dan menaiki tangga panggung rumah adat; kamera bisa diputar 360°, diganti antara orang pertama dan ketiga, dan di-zoom.

Perpindahan antar provinsi di dalam pulau tidak dikelola lewat titik koordinat manual, melainkan lewat geofencing: posisi pemain diuji terhadap poligon batas provinsi setiap 90 milidetik, dan saat melewati batas, musik latar berganti ke tangga nada daerah tujuan, breadcrumb diperbarui, dan kamera melakukan cinematic zoom singkat. Inilah yang membuat batas wilayah terasa nyata — pemain melihat pita pembatas dan gapura di tempat yang sama di mana sistem mendeteksi perpindahan.

## Fitur Pembelajaran

Mendekati sebuah rumah adat mengaktifkan modul belajar: deskripsi arsitektur, tab inspeksi 360° di mana model bisa diputar bebas dengan pin penanda filosofi (makna atap, sistem pasak, ornamen), lalu kuis tiga pertanyaan. Hadiah kuis berupa Koin Wastra — dan koin hanya diberikan ketika skor pemain melampaui rekor terbaiknya di bangunan tersebut. Keputusan desain ini menutup celah farming: mengulang kuis yang sama berulang kali tidak menghasilkan apa-apa.

Kompas budaya di sudut layar terus menunjuk rumah adat terdekat yang belum dikunjungi, lengkap dengan jarak dalam meter, sehingga eksplorasi tidak pernah berujung pada kebingungan arah. Widget misi budaya melacak pencapaian secara otomatis dari aktivitas berjalan pemain.

## Komunitas dan Ekonomi Dalam Game

Koin Wastra punya tiga pintu keluar. Pertama, Musyawarah Digital: pemain membayar 50 koin untuk mengusulkan bangunan baru; bila mencapai tiga suara dari warga lain, usulan tersebut dibangun secara prosedural di dunia 3D — tempat yang bisa dikunjungi pemain lain. Kedua, Pasar Budaya: menukar koin dengan suvenir digital. Ketiga, festival berkala: setiap jam dunia nyata, pesta budaya aktif selama lima menit dengan bonus 30 koin, dihitung dari jam dinding sungguhan sehingga tidak bisa di-reset dengan refresh halaman, dan klaim bonus dicatat agar tidak bisa diganda.

Balai Warga menyediakan chat antar pemain. Tanpa konfigurasi apa pun, pesan tersinkron antar tab di perangkat yang sama. Bila kredensial Supabase diisi, chat yang sama menjadi multiplayer lintas perangkat lewat Supabase Realtime — tabel dan kebijakan keamanannya sudah disiapkan.

## Mode Kartu Pos

Pemain bisa membekukan kamera kapan saja, membingkai pemandangan, dan mengambil foto yang menjadi kartu pos: dilengkapi perangko resmi, cap pos berfilateli bertanggal hari pengambilan, watermark nama penjelajah, efek kilatan dan suara rana sintetis. Hasilnya bisa diunduh sebagai PNG — satu artefak yang bisa dibawa keluar dari aplikasi dan dibagikan.

## Keputusan Teknis dan Alasannya

Aplikasi ini ditulis sebagai JavaScript ES Modules tanpa bundler, dengan Three.js dan renderer label CSS2D dibundel lokal (bukan dari CDN) agar berjalan tanpa koneksi pihak ketiga dan tidak rentan sabotase rantai pasok. Monolit awal 7.500 baris telah direfaktorisasi menjadi 34 modul dalam enam domain — core, buildings, props, map, ui, community — yang berkomunikasi lewat callback terpusat, bukan impor silang, sehingga tidak ada ketergantungan melingkar.

Progres pemain disimpan di IndexedDB per profil, dengan tiga tingkat fallback otomatis (localStorage, lalu memori) untuk peramban yang membatasi penyimpanan seperti mode privat Safari. Koin disimpan dengan checksum dan deteksi manipulasi: bila nilai diubah lewat console peramban, saldo dianggap tidak valid dan di-reset. Ini bukan klaim keamanan tingkat server — perlindungan penuh memang butuh backend — tetapi cukup untuk menghentikan manipulasi kasual pada aplikasi sisi-klien.

Kualitas grafis dan kecepatan gerak punya preset (30/60 FPS, empat tingkat kecepatan) agar perangkat kelas bawah tetap bisa menjalankan dunia ini dengan mulus.

## Kualitas dan Audit

Kodebase telah melewati tiga audit internal: audit teknis menyeluruh (15 temuan dengan tingkat keparahan terklasifikasi, dari risiko rantai pasok hingga kebocoran memori), audit keakuratan arsitektur rumah adat Pulau Jawa terhadap referensi keraton dan literatur vernakular, dan audit 32 rumah adat se-Nusantara dengan skor kemiripan per bangunan. Dua belas bug terdokumentasi beserta solusinya — termasuk manipulasi koin, koordinat sentuh yang meleset di layar high-DPI, dan kegagalan IndexedDB di mode privat. Riwayat audit ini disimpan di repositori pengembangan privat dan tersedia bagi panitia bila diminta.

## Menjalankan Aplikasi

Aplikasi adalah statis sepenuhnya. Sajikan foldernya dengan HTTP server apa pun — misalnya `npx serve .` atau `python -m http.server 3000` — lalu buka di peramban. Shortcut pengembang `?island=jawa` melompat langsung ke Pulau Jawa untuk pengujian cepat. Kontrol: WASD/joystick untuk bergerak, Shift berlari, Spasi melompat, V ganti sudut pandang, E membuka modul belajar, F membalik kamera 180°.

---

## Struktur Dokumentasi

Repository ini hanya berisi materi presentasi. Kode sumber lengkap (51 berkas, ~2,3 MB) disimpan di repositori privat terpisah untuk melindungi kekayaan intelektual tim selama masa penilaian.

```text
taman-nusantara/            ← repository publik ini
├── README.md
└── docs/
    ├── images/             banner & diagram
    └── screenshots/        tangkapan layar aplikasi berjalan
```

Struktur internal aplikasi (dokumentatif, tanpa membuka kode):

- **core/** — state terpusat, mesin render, avatar & fisika, material prosedural, terrain
- **buildings/** — komponen arsitektur umum + enam modul rumah adat per pulau
- **props/** — atmosfer, batas wilayah GIS, ornamen budaya, flora
- **map/** — peta kepulauan dua dimensi interaktif
- **ui/** — modals, kartu pos, misi, tutorial, kompas
- **community/** — musyawarah, pasar, balai warga, festival

![Arsitektur sistem](docs/images/arsitektur.png)

## Peta Jalan

Prioritas berikutnya, berurutan berdasarkan audit: perbaikan geometri atap Souraja, Banua Tada, dan Sasadu; penambahan provinsi pada gugus yang belum aktif; penguatan penanganan galat saat boot; dan penyeragaman jumlah model antara dokumentasi dan build terbaru.

## Hak Cipta

Seluruh materi di repository ini — teks, diagram, banner, dan tangkapan layar — adalah karya Tim Serangkai untuk keperluan kompetisi. Penggunaan di luar konteks penilaian memerlukan izin tertulis. Kode sumber tidak dilisensikan untuk redistribusi.
