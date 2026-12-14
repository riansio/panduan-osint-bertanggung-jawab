# Panduan OSINT yang Bertanggung Jawab

Panduan berbahasa Indonesia tentang enam aplikasi/layanan OSINT yang disebut dalam [YouTube Short](https://youtube.com/shorts/0xQe5-zpMpk?si=uh0VXPvW9OWBlnlu), tujuan penggunaan yang wajar, keterbatasannya, dan risiko bila disalahgunakan.

> **Gunakan hanya untuk data milik sendiri, pemeriksaan keamanan yang sah, atau dengan persetujuan yang jelas.** Informasi yang tersedia di internet tetap dapat bersifat pribadi. Jangan mengumpulkan atau menyebarkannya untuk menguntit, mengintimidasi, mempermalukan, menipu, atau merugikan orang lain.

## Daftar alat

| Alat | Kegunaan umum | Hal yang perlu diketahui |
| --- | --- | --- |
| [GetContact](https://www.getcontact.com/) | Menampilkan label/tag yang dikaitkan pengguna dengan nomor telepon pada layanan tersebut. | Bukan pelacak lokasi atau bukti identitas. Tag bisa keliru, usang, dan mengungkap informasi yang orang lain simpan tentang seseorang. Patuhi pengaturan privasi dan ketentuan layanan. |
| [CekRekening.id](https://cekrekening.id/) (Komdigi) | Memeriksa apakah rekening pernah dilaporkan terkait dugaan penipuan. | Laporan bukan putusan hukum dan hasil “tidak ada laporan” bukan jaminan aman. Verifikasi transaksi melalui bank dan kanal resmi; jangan menuduh atau menyebarkan data rekening orang. |
| [Google Lens](https://lens.google/) | Mencari gambar serupa atau halaman publik tempat gambar muncul. | Kemiripan gambar tidak membuktikan identitas atau kepemilikan akun. Gunakan untuk memeriksa gambar milik sendiri, produk, atau dugaan penggunaan ulang dengan menghormati hak cipta dan privasi. |
| [Sherlock](https://github.com/sherlock-project/sherlock) | Proyek sumber terbuka untuk memeriksa apakah nama pengguna yang diberikan muncul pada sejumlah situs publik. | Hasil dapat berupa kecocokan keliru; nama pengguna yang sama tidak membuktikan bahwa akun-akun itu milik orang yang sama. Jangan gunakan untuk membuat profil atau menguntit seseorang. |
| [ExifTool](https://exiftool.org/) | Membaca metadata yang tertanam dalam berkas foto/video, misalnya model perangkat, waktu, atau koordinat GPS jika direkam. | Metadata dapat tidak ada, berubah, atau tidak akurat. Periksa hanya berkas yang Anda miliki atau berwenang kelola. Hapus metadata lokasi sebelum membagikan foto bila tidak ingin membocorkan lokasi. |
| [Have I Been Pwned](https://haveibeenpwned.com/) / [Periksa Data](https://periksadata.com/) | Memeriksa apakah alamat email tercatat dalam insiden kebocoran data. | Gunakan untuk akun sendiri atau dengan izin. Jangan pernah mengirim kata sandi ke situs pemeriksa. Temuan kebocoran bukan bukti bahwa akun masih dapat diakses pihak lain. |

Daftar di atas mengikuti nama dan deskripsi ringkas pada video sumber; fungsi, ketersediaan, dan kebijakan layanan dapat berubah. Tautan menuju situs resmi/proyek masing-masing, bukan rekomendasi untuk menyelidiki orang tertentu.

## Batasan dan praktik aman

- OSINT adalah pengumpulan dan analisis informasi dari sumber terbuka; “terbuka” tidak berarti bebas untuk dikumpulkan, dikaitkan, atau disebarluaskan tanpa batas.
- Tetapkan tujuan yang sah dan sesempit mungkin. Minta persetujuan bila pemeriksaan menyangkut orang lain.
- Jangan menggabungkan potongan data untuk mengungkap alamat, kebiasaan, lokasi langsung, identitas, atau akun pribadi seseorang.
- Jangan melewati kontrol akses, mengelabui orang, mengotomasi pengumpulan yang melanggar aturan layanan, atau mengakses akun/perangkat tanpa izin.
- Anggap hasil sebagai petunjuk yang perlu diverifikasi lewat sumber resmi, bukan fakta final. Hindari publikasi tuduhan berdasarkan kecocokan nama, tag, atau laporan semata.
- Minimalkan penyimpanan: catat hanya yang diperlukan, lindungi berkas, batasi akses, dan hapus saat tidak lagi dibutuhkan.
- Untuk pemeriksaan kebocoran, gunakan alamat email sendiri, jangan masukkan kata sandi, lalu gunakan kata sandi unik, ganti kredensial yang terdampak, aktifkan MFA, dan waspadai phishing.

## Konsekuensi penyalahgunaan

Menggunakan alat-alat ini untuk doxxing, penguntitan, pelecehan, pemerasan, penipuan, pencurian identitas, atau penyebaran data pribadi dapat menyebabkan kerugian nyata bagi korban. Dampaknya mencakup ancaman keselamatan, kerusakan reputasi, kehilangan uang, pengambilalihan akun, serta konsekuensi sosial dan pekerjaan.

Pelaku juga dapat menghadapi pengaduan platform, pemblokiran akun, tuntutan ganti rugi, atau proses hukum. Secara khusus, **Pasal 67 ayat (2) UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi** mengatur pengungkapan dengan sengaja dan melawan hukum atas data pribadi yang bukan milik pelaku: ancaman pidana penjara paling lama **4 tahun dan/atau denda paling banyak Rp4 miliar**. Penerapan pasal bergantung pada terpenuhinya unsur hukum dan fakta kasus—bukan setiap tindakan membagikan informasi otomatis memenuhi unsur tersebut. Aktivitas elektronik juga dapat bersinggungan dengan **UU No. 1 Tahun 2024** (perubahan kedua atas UU ITE), bergantung pada perbuatannya. Ini bukan nasihat hukum; mintalah pendapat profesional untuk kasus tertentu.

Jika menemukan data pribadi yang terekspos, jangan mengunduh atau menyebarkannya. Simpan bukti seminimal mungkin, laporkan melalui kanal resmi platform/organisasi terkait, dan hubungi pihak berwenang bila ada ancaman atau penipuan.

## Publikasikan website secara manual di GitHub Pages

Website berupa berkas statis tanpa proses build atau dependensi. `index.html` berada di root repositori, sehingga siap diterbitkan langsung dari branch:

1. Unggah `index.html` dan `README.md` ke root repositori GitHub.
2. Buka **Settings → Pages** pada repositori.
3. Pada **Build and deployment**, pilih **Deploy from a branch**.
4. Pilih branch `main` dan folder `/(root)`, lalu tekan **Save**.
5. Setelah deployment selesai, situs ini akan tersedia di `https://riansio.github.io/panduan-osint-bertanggung-jawab/`.

Pastikan repositori dan pengaturan Pages dapat diakses publik jika situs ingin dibuka semua orang. Perubahan berikutnya pada `index.html` di root branch tersebut akan diterbitkan oleh GitHub Pages.

## Sumber dan rujukan

- [YouTube Short sumber daftar](https://youtube.com/shorts/0xQe5-zpMpk?si=uh0VXPvW9OWBlnlu)
- [UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi — JDIH BPK](https://peraturan.bpk.go.id/Details/229798/uu-no-27-tahun-2022)
- [UU No. 1 Tahun 2024 tentang Perubahan Kedua atas UU ITE — JDIH BPK](https://peraturan.bpk.go.id/Details/274494/uu-no-1-tahun-2024)

---

Materi ini bersifat edukasi umum, bukan nasihat hukum atau dukungan untuk menyelidiki individu.
