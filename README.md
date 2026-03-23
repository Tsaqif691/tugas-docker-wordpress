# Tugas Setup WordPress CMS dengan Docker Compose

## Langkah-langkah Menjalankan Stack
1. Buka terminal dan arahkan ke dalam folder proyek ini.
2. Jalankan perintah `docker-compose up -d` untuk mengunduh image dan menjalankan container.
3. Tunggu hingga proses selesai, lalu verifikasi container yang berjalan dengan perintah `docker ps`.
4. Buka browser dan akses `http://localhost:8000` untuk melakukan instalasi awal WordPress.
5. Untuk mengaktifkan Redis, masuk ke dashboard WordPress, instal/aktifkan plugin **Redis Object Cache**, dan tambahkan konfigurasi host Redis di dalam file `wp-config.php`.

---

## Dokumentasi Screenshot

### 1. Screenshot `docker ps` (3 Containers Running)
![Docker PS](docker-ps.png)

### 2. Screenshot WordPress Installation Page
![Install WordPress](install.png)

### 3. Screenshot WordPress Dashboard
![Dashboard WordPress](dashboard.png)

### 4. Screenshot Redis CLI Ping Test
![Redis Ping Test](redis-ping.png)

---

## Jawaban Pertanyaan

**1. Kenapa perlu volume untuk MySQL?**
Volume diperlukan untuk *data persistence* (penyimpanan data permanen). Container Docker bersifat sementara (ephemeral). Tanpa volume, semua data website (postingan, pengaturan, user) yang disimpan di dalam database MySQL akan hangus dan hilang secara permanen setiap kali container dimatikan atau di-restart.

**2. Apa fungsi depends_on?**
`depends_on` berfungsi untuk menentukan urutan jalannya container. Pada tugas ini, WordPress diberikan instruksi `depends_on: - mysql` untuk memastikan bahwa Docker menyalakan container MySQL (database) terlebih dahulu sebelum menyalakan WordPress. Hal ini penting karena WordPress akan *error* (crash) jika dinyalakan tanpa ada database yang siap.

**3. Bagaimana cara WordPress container connect ke MySQL?**
WordPress dan MySQL dihubungkan menggunakan dua hal:
- **Custom Network:** Keduanya dimasukkan ke dalam jaringan yang sama (misal: `wordpress_network`), sehingga bisa saling mengenali.
- **Environment Variables:** Kredensial database (nama DB, user, password) didefinisikan di `docker-compose.yml`. Karena berada di jaringan yang sama, WordPress cukup menggunakan nama service MySQL sebagai alamat host-nya (yaitu `WORDPRESS_DB_HOST: mysql:3306`).

**4. Apa keuntungan pakai Redis untuk WordPress?**
Redis berfungsi sebagai *Object Cache* yang beroperasi di dalam RAM (memori). Keuntungannya adalah Redis menyimpan hasil *query* database yang sering diminta. Sehingga, saat ada pengunjung yang membuka website, WordPress tidak perlu berulang kali membongkar dan memproses data dari MySQL yang relatif lebih lambat. Hal ini membuat waktu *loading* website menjadi jauh lebih cepat dan meringankan beban kerja database MySQL.