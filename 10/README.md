

### **HALAMAN JUDUL (COVER)**

* **Judul Praktikum:** Modul 10 – Data Terdistribusi (Implementasi Klaster & Sharding dengan YugabyteDB)
* **Mata Kuliah:** Praktikum Sistem Terdistribusi dan Terdesentralisasi
* **Identitas Mahasiswa:** Nama:Avatar Dava Wahyuputra, NIM:255410008, Program Studi (Informatika)
* **Institusi:** Universitas Teknologi Digital Indonesia (UTDI)
* **Tahun Akademik:** 2025/2026



---

### **BAB I: PENDAHULUAN**

* **1.1 Latar Belakang**
* Pentingnya pengelolaan data terdistribusi dalam menjamin skalabilitas (*scalability*) dan ketersediaan tinggi (*high availability*) pada sistem modern.
* Pengenalan singkat YugabyteDB sebagai *distributed SQL database* dan perbedaan rilis versinya (STS vs. LTS).


* **1.2 Tujuan Praktikum**
* Memahami konsep dasar arsitektur data terdistribusi dan mekanisme *sharding*.
* Mampu melakukan instalasi dan konfigurasi lingkungan YugabyteDB pada sistem operasi Linux/WSL.
* Mampu membangun klaster multi-node (3 node) beserta pengaturan *fault tolerance*.
* Mampu membandingkan performa dan perilaku pembacaan data antara *Range Sharding* dan *Hash Sharding*.


* **1.3 Alat dan Bahan**
* Perangkat Keras (Spesifikasi PC/Laptop).
* Perangkat Lunak: OS Linux / WSL, Terminal/Shell, Web Browser, YugabyteDB v2025.2.3.0 (LTS), dan akun GitHub.





---

### **BAB II: DASAR TEORI**

* **2.1 Data Terdistribusi**
* Definisi, arsitektur, serta konsep replikasi (*Replication Factor*) dan toleransi kesalahan (*Fault Tolerance* tingkat zona).


* **2.2 YugabyteDB**
* Gambaran umum YugabyteDB, layanan YSQL dan YCQL, serta konsep pembagian data tabel menjadi *tablet*.


* **2.3 Mekanisme Sharding**
* **Range Sharding:** Pemetaan baris berdasarkan rentang nilai *primary key* secara berurutan (ASC/DESC) dan penggunaan perintah `SPLIT AT VALUES`.
* **Hash Sharding:** Pemetaan baris menggunakan fungsi *hash* pada *primary key* untuk distribusi merata.





---

### **BAB III: PELAKSANAAN PRAKTIKUM DAN PEMBAHASAN**

*(Berisi langkah-langkah pengerjaan beserta tangkapan layar/screenshot dan penjelasan teknis untuk setiap tahap sesuai Tugas 1)*

* **3.1 Pengunduhan dan Instalasi YugabyteDB (Langkah 0 & 1)**
* Pemilihan dan pengunduhan paket YugabyteDB versi LTS (`yugabyte-2025.2.3.0-b149-linux-x86_64.tar.gz`).

  <img width="449" height="240" alt="Screenshot 2026-12-09 233811" src="https://github.com/user-attachments/assets/23c8c125-eb08-4a9e-a2be-6963d4129a39" />

penjelasan:
instalasi YugabyteDB. Awalnya, pengguna memeriksa isi direktori home (~) dan ~/software, lalu membuat folder baru ~/software/dbms menggunakan perintah mkdir -p. Setelah sempat mencoba menjalankan ~/software/dbms/yugabytedb yang gagal karena berkasnya belum ada (No such file or directory), pengguna berpindah ke direktori ~/software/dbms dengan perintah cd dan mulai mengunduh paket arsip YugabyteDB versi 2025.2.9.0-b87 untuk Linux x86_64 menggunakan wget.

* Proses ekstraksi arsip, pemindahan ke direktori instalasi (`~/software/dbms/`), dan pembuatan *symlink*.

  <img width="263" height="102" alt="image" src="https://github.com/user-attachments/assets/2f1d27a1-39a6-4283-93a8-59c4d20d07c6" />

* Eksekusi skrip `./post_install.sh` untuk verifikasi komponen/kriptografi.

<img width="326" height="298" alt="Screenshot 2026-12-09 234757" src="https://github.com/user-attachments/assets/05638a2f-11d0-4cc9-9e40-51ed8839f8ce" />

penjelasan:
menyelesaikan konfigurasi pascainstalasi YugabyteDB. Skrip ini menjalankan serangkaian uji mandiri (self-test / KAT) pada modul OpenSSL FIPS Provider versi 3.1.2 (fips.so) untuk memverifikasi integritas modul serta berbagai algoritma kriptografi seperti HMAC, SHA, AES, RNG, RSA, ECDSA, DSA, dan KDF, yang seluruhnya berstatus Pass hingga ditutup dengan konfirmasi INSTALL PASSED.

* Penyesuaian batas sumber daya sistem (`ulimit`) pada `/etc/security/limits.conf`.

<img width="325" height="409" alt="Screenshot 2026-12-09 234912" src="https://github.com/user-attachments/assets/6f9d838e-9b0d-4360-bd4c-f551924a154f" />

penjelasan:
melihat konfigurasi batas penggunaan sumber daya sistem (resource limits seperti jumlah berkas terbuka nofile dan jumlah proses nproc) bagi pengguna yang login melalui PAM. Seluruh isi berkas yang terlihat masih berupa komentar (diawali tanda #), baik bagian panduan format <domain> <type> <item> <value> maupun contoh aturan di bagian bawah, yang berarti belum ada pembatasan atau penyesuaian khusus yang diaktifkan di dalam berkas tersebut.

* **3.2 Pembuatan dan Konfigurasi Klaster 3-Node (Langkah 2)**

* Inisialisasi Node 1 (`127.0.0.1`, zona `us-east-2a`) beserta pengecekan status awal (*Replication Factor* = 1).

<img width="418" height="141" alt="Screenshot 2026-12-10 180633" src="https://github.com/user-attachments/assets/c3fb033d-814e-43c8-b085-f8766126733b" />

<img width="473" height="147" alt="Screenshot 2026-12-10 181837" src="https://github.com/user-attachments/assets/9ef27a07-c528-479d-86f0-16009abda974" />

penjelasan:
YugabyteDB menggunakan perintah ./yugabyted status --base_dir=${HOME}/var/node1. Pada gambar pertama, node masih berada dalam tahap inisialisasi (Status: Bootstrapping.) dengan YSQL Status: Not Ready, sedangkan pada gambar kedua node sudah aktif sepenuhnya (Status: Running., YSQL Status: Ready) dengan Replication Factor bernilai 1. Informasi koneksi dan direktori yang ditampilkan pun tetap sama, meliputi akses YugabyteDB UI di [http://127.0.0.1:15433](http://127.0.0.1:15433), alamat JDBC (127.0.0.1:5433), perintah klien ysqlsh dan ycqlsh, serta lokasi data dan log di /home/cerberuzz58/var/node1.

* Penambahan Node 2 (`127.0.0.2`, zona `us-east-2b`) dan Node 3 (`127.0.0.3`, zona `us-east-2c`) ke dalam klaster menggunakan parameter `--join 127.0.0.1` hingga *Replication Factor* berubah menjadi 3.

<img width="449" height="141" alt="Screenshot 2026-12-10 181949" src="https://github.com/user-attachments/assets/2f251fdc-83d2-4ea7-a110-d91d576c5489" />

<img width="473" height="155" alt="Screenshot 2026-12-10 182043" src="https://github.com/user-attachments/assets/1aee9684-0f87-4bca-addf-51856d24bdc0" />

penjelasan:
pengecekan status untuk node2 dan node3 yang tergabung dalam klaster YugabyteDB yang sama (ditunjukkan oleh Universe UUID yang identik, yaitu 2906ba53-3fa1-4582-9904-17edd9c8305a). Keduanya berstatus Running. dengan YSQL Status: Ready, berjalan pada alamat IP lokal masing-masing (127.0.0.2 untuk node2 dan 127.0.0.3 untuk node3) serta menyimpan data dan log di direktori /home/cerberuzz58/var/node2 dan /home/cerberuzz58/var/node3. Terlihat pula bahwa setelah node3 bergabung ke dalam klaster, nilai Replication Factor meningkat dari 1 menjadi 3, menandakan klaster tiga node telah aktif dan tereplikasi penuh.

* Konfigurasi penempatan data (`data_placement`) dengan tingkat toleransi kesalahan zona (`--fault_tolerance=zone`).
<img width="473" height="100" alt="Screenshot 2026-12-10 182142" src="https://github.com/user-attachments/assets/378fb065-b570-402e-8cce-10e8df3e639a" />

penjelasan:
mengatur kebijakan penempatan data (data placement) pada klaster YugabyteDB agar mendukung toleransi kesalahan tingkat zona (zone-level fault tolerance). Hasilnya menampilkan Status: Configuration successful. dengan keterangan bahwa klaster utama kini mampu bertahan jika terjadi kegagalan pada maksimal satu availability zone (Primary Cluster can survive at most any 1 availability zone failure)

* Analisis tampilan antarmuka web (YugabyteDB UI di `http://localhost:15433`) yang menampilkan ringkasan klaster, jumlah node, total vCPU, memori, dan distribusi *tablet*.

<img width="959" height="512" alt="Screenshot 2026-12-10 182342" src="https://github.com/user-attachments/assets/cb44fdda-aece-44aa-a9c2-c8f387ba6601" />

penjelasan:
antarmuka web YugabyteDB Universe di localhost:15433 pada tab Overview yang menampilkan kondisi klaster secara keseluruhan. Klaster versi v2025.2.9.0 ini berjalan dengan 3 node aktif (127.0.0.1, 127.0.0.2, dan 127.0.0.3) yang tersebar di tiga availability zone (us-east-2a, us-east-2b, dan us-east-2c) dengan Fault Tolerance tingkat Availability Zone dan Replication Factor 3. Seluruh 13 tablet terpantau sehat tanpa status under-replicated atau unavailable, dengan total kapasitas klaster 8 vCPU, 4,8 GB memori, dan 1006,85 GB penyimpanan, meskipun masih terdapat peringatan bahwa enkripsi dan autentikasi belum diaktifkan serta adanya 3 alert (termasuk transparent hugepages yang nonaktif).

* **3.3 Implementasi dan Analisis Sharding (Langkah 3)**

* **Pengujian Range Sharding:**

* Pembuatan tabel `user_range` (default 1 tablet) dan tabel `users` dengan pemecahan manual (`SPLIT AT VALUES ((3), (6), (9))` menjadi 4 tablet), serta verifikasi jumlah tablet melalui `yb_table_properties()`.

<img width="473" height="162" alt="Screenshot 2026-12-10 182436" src="https://github.com/user-attachments/assets/43da9c2a-e4c9-4f6e-b46a-c7de36261497" />

penjelasan:

membuat tabel baru bernama user_range dengan kolom id bertipe INT, name bertipe VARCHAR(50), serta mendefinisikan PRIMARY KEY (id ASC) (yang menerapkan pengurutan berbasis rentang/range), lalu memasukkan 6 baris data contoh ('user range 1' hingga 'user range 6') menggunakan perintah INSERT INTO hingga menghasilkan konfirmasi INSERT 0 6.

* Analisis rencana eksekusi query (`EXPLAIN (ANALYZE, DIST, COSTS OFF)`) untuk pembacaan seluruh baris, pencarian 1 baris (`WHERE id = 1`), dan pencarian rentang (`WHERE id > 2 AND id < 6`).


<img width="380" height="182" alt="Screenshot 2026-12-10 182708" src="https://github.com/user-attachments/assets/d730cf48-874b-4bac-ad97-84e68d1ae689" />

<img width="474" height="226" alt="Screenshot 2026-12-10 182725" src="https://github.com/user-attachments/assets/33ba160f-58c5-4bf4-a9ea-e7bd348a0f6f" />

<img width="478" height="229" alt="Screenshot 2026-12-10 182756" src="https://github.com/user-attachments/assets/79500610-3238-4dca-8468-7014cc4d2b8e" />

A. Range Sharding
1. Query semua baris (SELECT *)
Database membaca seluruh 6 baris data karena query meminta semua isi tabel.

2. Query satu baris (WHERE id = 1)
Database hanya membaca 1 baris karena pencarian dilakukan berdasarkan primary key.

3. Query rentang (WHERE id > 2 AND id < 6)
Database hanya membaca 3 baris yang memenuhi kondisi, yaitu ID 3, 4, dan 5. Database tidak perlu membaca seluruh data.
B. Hash Sharding
1. Query semua baris (SELECT *)
Database membaca seluruh 6 baris karena query meminta semua data dalam tabel.

2. Query satu baris (WHERE id = 1)
Database hanya membaca 1 baris karena pencarian berdasarkan primary key dapat menggunakan indeks.

3. Query rentang (WHERE id > 2 AND id < 6)
Database membaca seluruh 6 baris untuk mendapatkan 3 baris yang sesuai, yaitu ID 3, 4, dan 5. Hal ini karena Hash Sharding tidak mempertahankan urutan nilai ID.

* **Pengujian Hash Sharding:**

* Pembuatan tabel `user_hash` dengan `PRIMARY KEY (id HASH)` dan pengamatan urutan data hasil `SELECT *`.

<img width="355" height="107" alt="Screenshot 2026-12-10 183157" src="https://github.com/user-attachments/assets/adbc0ac4-ea9b-4887-aa6e-2625f8ee2021" />

* Analisis rencana eksekusi query (`EXPLAIN (ANALYZE, DIST, COSTS OFF)`) untuk pembacaan seluruh baris, 1 baris, dan pencarian rentang (`WHERE id > 2 AND id < 6`).


<img width="434" height="215" alt="Screenshot 2026-12-10 183223" src="https://github.com/user-attachments/assets/bf9f417f-922d-4e56-acc0-bc4f1f282d51" />

<img width="440" height="198" alt="Screenshot 2026-12-10 185913" src="https://github.com/user-attachments/assets/62f77357-cb01-4c24-93df-3a385db5eb10" />

<img width="274" height="212" alt="Screenshot 2026-12-10 185922" src="https://github.com/user-attachments/assets/3bc8dcd0-c0eb-4bde-91cd-267a0ae1385b" />
Apa simpulan dari masing-masing EXPLAIN?
1. Untuk query * (semua baris): data yang dibaca semua baris dan permintaan read
sejumlah tablets.
2. Untuk query satu baris: data yang dibaca 1 baris
3. Untuk query range (lebih dari 1 baris): data yang dibaca meliputi semua baris,
padahal yang diperlukan hanya sesuai range

* **3.4 Penghentian Layanan Klaster / Shutdown (Langkah 4)**
* Proses menghentikan setiap node (`node3`, `node2`, `node1`) secara berurutan menggunakan perintah `yugabyted stop --base_dir=...`.


<img width="472" height="65" alt="Screenshot 2026-12-10 183630" src="https://github.com/user-attachments/assets/486f4cf3-fad2-4827-9b2d-48734e623761" />

penjelasan:
proses penghentian seluruh node pada klaster YugabyteDB setelah keluar dari sesi ysqlsh menggunakan \q. Pengguna menjalankan perintah ./yugabyted stop secara berurutan untuk node3, node2, dan node1 dengan mengarahkan --base_dir ke masing-masing direktori di ${HOME}/var/, dan setiap perintah berhasil menghentikan layanan sesuai berkas konfigurasi yugabyted.conf di tiap node.


---

### **BAB IV: TUGAS SERTIFIKASI YUGABYTE UNIVERSITY**

*(Menjawab Tugas 2 pada modul)*

* **4.1 Informasi Kursus dan Sertifikasi**
* Nama kursus/sertifikasi yang diambil di Yugabyte University (`[https://university.yugabyte.com/](https://university.yugabyte.com/)`).
* Ringkasan materi yang dipelajari selama pengambilan sertifikasi.


* **4.2 Bukti Sertifikat dan Tautan GitHub**
* Lampiran gambar sertifikat kelulusan yang telah diperoleh.
* Tautan (*link*) repositori/profil GitHub tempat sertifikat tersebut ditampilkan serta tangkapan layar halaman GitHub-nya.





---

### **BAB V: PENUTUP**

* **5.1 Kesimpulan**
* Poin-poin kesimpulan mengenai pembentukan klaster terdistribusi di YugabyteDB, mekanisme *fault tolerance* antar-zona, serta kapan waktu yang tepat menggunakan *Range Sharding* maupun *Hash Sharding*.


* **5.2 Saran**
* Kendala yang ditemui selama praktikum (misalnya terkait konfigurasi `ulimit` atau memori di WSL/Linux) beserta saran perbaikannya.



---

### **DAFTAR PUSTAKA**

* Referensi modul praktikum dan dokumentasi resmi YugabyteDB (`docs.yugabyte.com`).



---

Apakah Anda ingin kerangka ini langsung dibuatkan dalam bentuk file dokumen (seperti `.docx` atau `.md`) agar siap diisi, atau butuh bantuan menyusun draf bagian **Pembahasan** dari hasil *EXPLAIN ANALYZE*-nya?
