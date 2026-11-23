Berikut adalah kerangka laporan praktikum yang disesuaikan dengan struktur **Modul 8: Arsitektur Microservices untuk Sistem Terdistribusi**:

---

# LAPORAN PRAKTIKUM SISTEM TERDISTRIBUSI DAN TERDESENTRALISASI



**Modul 8: Arsitektur Microservices untuk Sistem Terdistribusi**

**Identitas Mahasiswa:**

* **Nama:** Avatar Dava Wahyuputra
* **NIM:** 255410008
* **Program Studi:** Informatika – Universitas Teknologi Digital Indonesia


* **Dosen Pengampu:** Dr. Bambang Purnomosidi D. P.



---

## 1. Tujuan Praktikum

* Memahami konsep dasar arsitektur *microservices* pada sistem terdistribusi (pemisahan *frontend* dan *backend service* berbasis REST API).


* Mampu menyiapkan lingkungan pengembangan Python menggunakan manajemen paket `uv`.


* Mampu membangun *service* RESTful API sederhana menggunakan pustaka **FastAPI** dan **SQLModel** (ORM) dengan basis data **SQLite**.



## 2. Dasar Teori

*(Uraikan secara singkat teori pendukung yang berkaitan dengan praktikum ini)*

* **Arsitektur Microservices:** Konsep pemisahan aplikasi menjadi layanan-layanan independen yang berkomunikasi melalui jaringan.


* **REST API & FastAPI:** Cara kerja protokol HTTP dalam penyediaan layanan *backend* serta keunggulan *framework* FastAPI.


* **SQLModel & SQLite:** Konsep *Object-Relational Mapping* (ORM) untuk menghubungkan objek Python dengan tabel database relasional SQLite.



## 3. Langkah-Langkah Praktikum (Latihan Modul)

*(Dokumentasikan hasil eksekusi dari materi yang ada di modul beserta tangkapan layar/screenshot)*

### 3.1. Persiapan Lingkungan (`uv` & Virtual Environment)

* Pengecekan versi Python dan *pinning* Python 3.14.4 menggunakan `uv`.



* Pembuatan dan aktivasi *virtual environment* (`.venv`).


* Instalasi pustaka `fastapi[standard]` dan `sqlmodel`.


* *(Sertakan screenshot terminal proses instalasi)*

### 3.2. Pembuatan Database Awal (`departemen-sdm.db`)

* Pembuatan database SQLite `departemen-sdm.db` dan tabel `sdm` (`id`, `npp`, `nama`).


* Pengisian 3 data awal karyawan menggunakan perintah SQL `INSERT` dan verifikasi dengan `SELECT`.


* *(Sertakan screenshot terminal SQLite)*

### 3.3. Implementasi dan Pengujian Service (`service.py`)

* Penulisan kode program `service.py` menggunakan FastAPI dan SQLModel untuk *endpoint* `GET /sdm/`.


* Menjalankan server ASGI menggunakan perintah `uvicorn service:app --reload`.


* Pengujian *endpoint* melalui *browser* (`http://localhost:8000/sdm/`) dan perintah `curl`.


* *(Sertakan kode sumber dan screenshot output JSON)*

---

## 4. Pembahasan Tugas Praktikum

*(Bagian utama laporan yang menjawab 4 poin tugas pada halaman 8 modul)*

### 4.1. Pembuatan Tabel Baru pada SQLite

* **Rancangan Tabel:** Menjelaskan nama database dan tabel baru yang dibuat (berbeda dari tabel `sdm`) yang memuat 1 *Primary Key* serta tipe data `INT`, `CHAR`, `VARCHAR`, `BOOLEAN`, dan `FLOAT`.


* **Implementasi & Hasil:** Perintah SQL `CREATE TABLE` beserta *screenshot* struktur tabel di SQLite.



### 4.2. Pengisian 5 Data Menggunakan Script Python

* **Source Code:** Menampilkan kode Python (menggunakan `SQLModel` / `Session` atau modul `sqlite3`) untuk memasukkan 5 baris data ke dalam tabel baru.


* **Penjelasan & Verifikasi:** Penjelasan alur skrip dan *screenshot* bukti data berhasil masuk ke database SQLite.



### 4.3. Pembuatan RESTful API Endpoint

* **Source Code:** Menampilkan kode lengkap file layanan FastAPI yang mendefinisikan model tabel (`SQLModel`) dan *endpoint* `GET` untuk menampilkan seluruh isi tabel.


* **Penjelasan Kode:** Penjelasan fungsi dekorator `@app.get(...)`, sesi database (`get_session`), dan proses *query* `select(...)`.



### 4.4. Pengujian Endpoint Menggunakan `curl`

* **Eksekusi Server & Pengujian:** Menjalankan server Uvicorn dan mengeksekusi perintah `curl http://localhost:8000/<nama-endpoint>/`.


* **Hasil & Analisis:** Menampilkan *screenshot* hasil respons JSON di terminal serta analisis kesesuaian tipe data (khususnya konversi tipe `BOOLEAN` dan `FLOAT` dalam format JSON).



---

## 5. Kesimpulan

*(Tuliskan rangkuman hasil praktikum berdasarkan tujuan yang telah ditetapkan, seperti keberhasilan integrasi FastAPI, SQLModel, dan SQLite dalam membangun layanan RESTful API)*.

---

Apakah Anda ingin saya bantu buatkan contoh kode atau rancangan tabel untuk bagian **Tugas Praktikum** (nomor 4) sekalian?
