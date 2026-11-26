
---

# LAPORAN PRAKTIKUM SISTEM TERDISTRIBUSI DAN TERDESENTRALISASI



**Modul 8: Arsitektur Microservices untuk Sistem Terdistribusi**

**Identitas Mahasiswa:**

* **Nama:** Avatar Dava Wahyuputra
* **NIM:** 255410008
* **Program Studi:** Informatika – Universitas Teknologi Digital Indonesia


* **Dosen Pengampu:** Dr. Bambang Purnomosidi D. P.



---

## 1. Tujuan Praktikum dan tugas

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

<img width="224" height="33" alt="Screenshot 2026-11-24 011705" src="https://github.com/user-attachments/assets/f62f6151-455b-4186-a431-03ad754b00c8" />

penjelasan:
Gambar tersebut menampilkan pengecekan versi Python bawaan sistem dan utilitas uv di terminal Linux (cerberuzz58@Whyuputra:~$). Perintah python3 --version menunjukkan bahwa Python utama yang terpasang di sistem adalah Python 3.12.3, sedangkan perintah uv --version memperlihatkan bahwa uv versi 0.13.7 (untuk arsitektur x86_64-unknown-linux-gnu) sudah tersedia dan siap digunakan untuk mengelola versi Python maupun virtual environment seperti CPython 3.14.4 pada gambar sebelumnya.

* Pembuatan dan aktivasi *virtual environment* (`.venv`).
<img width="357" height="59" alt="Screenshot 2026-11-24 011839" src="https://github.com/user-attachments/assets/7926335c-845e-4490-b15e-0e6d3aa188de" />

penjelasan:
Gambar tersebut menampilkan proses pembuatan dan aktivasi virtual environment Python pada direktori ~/praktikum/modul-08 menggunakan manajer paket uv. Melalui perintah uv venv --python 3.14, sistem menyiapkan lingkungan virtual baru pada folder .venv berbasis CPython 3.14.4, sekaligus menimpa folder .venv lama setelah diberikan konfirmasi yes. Pada baris terakhir, perintah source .venv/bin/activate dijalankan untuk mengaktifkan virtual environment tersebut agar siap digunakan untuk menginstal pustaka maupun menjalankan skrip Python secara terisolasi

* Instalasi pustaka `fastapi[standard]` dan `sqlmodel`.
<img width="302" height="292" alt="Screenshot 2026-11-24 012014" src="https://github.com/user-attachments/assets/8da94fba-6a2b-4993-9cb1-f0a026b34d21" />

penjelasan:
menunjukkan virtual environment (modul-08) sudah aktif di direktori ~/praktikum/modul-08 dan perintah uv pip install "fastapi[standard]" sqlmodel berhasil memasang 61 paket ke dalam lingkungan tersebut.   Ringkasan utama dari output terminal:Paket inti terpasang: fastapi==0.165.0 beserta dependensi standarnya (seperti uvicorn==0.54.0, pydantic==2.14.4, httpx==0.28.1, email-validator==2.4.0, python-multipart==0.0.34, dan fastapi-cli==0.0.34) serta sqlmodel==0.0.50 bersama sqlalchemy==2.1.9.Kecepatan instalasi: uv menyelesaikan resolve 61 paket dalam 1,32 detik, menyiapkan 4 paket dalam 1,59 detik, dan menginstal 61 paket dalam 151 milidetik.   



### 3.2. Pembuatan Database Awal (`departemen-sdm.db`)

* Pembuatan database SQLite `departemen-sdm.db` dan tabel `sdm` (`id`, `npp`, `nama`).

<img width="287" height="296" alt="Screenshot 2026-11-24 012314" src="https://github.com/user-attachments/assets/f2f095a4-79bd-4f1b-809f-7ea9262bc680" />

penjelasan:
Gambar tersebut menampilkan isi berkas database.py di lingkungan (modul-08) yang mendefinisikan tabel Produk dengan kolom id, kode, nama, tersedia, dan harga menggunakan SQLModel serta tipe kolom CHAR(6) dan VARCHAR(50) dari SQLAlchemy. Kode ini menghubungkan aplikasi ke database SQLite lokal (sqlite:///produk.db), membuat tabel melalui SQLModel.metadata.create_all(engine), dan menyiapkan lima contoh data produk awal (PRD001 hingga PRD005). Selanjutnya, di dalam blok Session(engine), skrip memeriksa apakah data sudah ada agar tidak terjadi duplikasi saat dijalankan berulang, menyimpan data baru bila kosong dengan add_all() dan commit(), lalu mengambil seluruh isi tabel untuk ditampilkan ke layar.

* Pengisian 4 data awal produk menggunakan perintah SQL `INSERT` dan verifikasi dengan `SELECT`.
<img width="264" height="155" alt="Screenshot 2026-11-24 012428" src="https://github.com/user-attachments/assets/0877f7e9-bc80-4ef0-98b0-31d12295e9b7" />

<img width="263" height="50" alt="Screenshot 2026-11-24 012500" src="https://github.com/user-attachments/assets/17f0f537-435b-49ad-9543-ef15a2521115" />

<img width="465" height="497" alt="Screenshot 2026-11-24 015825" src="https://github.com/user-attachments/assets/7ec93cb6-04d3-44ea-bc24-50532d68f523" />

penjelasan:
Gambar tersebut menampilkan isi berkas service.py yang sedang dibuka pada editor teks GNU nano 7.2, berisi implementasi layanan web menggunakan FastAPI dan SQLModel. Kode tersebut mengimpor model Produk beserta objek koneksi engine dari berkas database.py, kemudian mendefinisikan fungsi generator get_session() untuk mengelola siklus sesi database secara otomatis pada setiap permintaan. Setelah menginisialisasi instance app = FastAPI(), skrip menyediakan endpoint @app.get("/produk/") dengan response_model=List[Produk] yang menjalankan kueri select(Produk) untuk mengambil seluruh data produk dari database dan mengembalikannya sebagai respons API.

### 3.3. Implementasi dan Pengujian Service (`service.py`)

* Penulisan kode program `service.py` menggunakan FastAPI dan SQLModel untuk *endpoint* `GET /sdm/`.
<img width="425" height="296" alt="Screenshot 2026-11-24 015908" src="https://github.com/user-attachments/assets/da149896-d0f8-4763-a0d9-8412034af340" />

penjelasan;

Gambar tersebut menampilkan proses menjalankan aplikasi FastAPI dalam mode pengembangan menggunakan perintah fastapi dev service.py di dalam virtual environment (modul-08) pada direktori ~/praktikum/modul-08. Saat modul service dimuat, kode dari database.py turut tereksekusi sehingga muncul pesan bahwa data produk (id=1 Laptop hingga id=5 Headset) sudah tersedia dan tidak ditambahkan ulang, kemudian server Uvicorn aktif di [http://127.0.0.1:8000](http://127.0.0.1:8000) dengan dokumentasi interaktif di /docs serta fitur auto-reload menggunakan WatchFiles hingga proses aplikasi selesai diinisialisasi (Application startup complete).  



* Pengujian *endpoint* melalui *browser* (`http://localhost:8000/sdm/`) dan perintah `curl`.
<img width="486" height="405" alt="Screenshot 2026-11-24 015934" src="https://github.com/user-attachments/assets/4de1cea3-3b60-40c8-bc45-269559c5faa8" />



## 5. Kesimpulan
Penyiapan Lingkungan Virtual (uv & Python): Menggunakan uv (versi 0.13.7) untuk membuat dan mengaktifkan virtual environment berbasis CPython 3.14.4 di direktori ~/praktikum/modul-08 (terpisah dari Python sistem 3.12.3), serta memasang dan memverifikasi paket inti seperti fastapi (0.165.0), sqlmodel (0.0.50), sqlalchemy (2.1.9), dan uvicorn (0.54.0).

Pemodelan & Pengisian Basis Data (database.py): Mendefinisikan skema tabel Produk menggunakan SQLModel dan SQLAlchemy (id, kode, nama, tersedia, harga), menghubungkannya ke database lokal SQLite (sqlite:///produk.db), serta mengisi 5 data awal (PRD001–PRD005) secara idempoten agar tidak terjadi duplikasi data.

Pembuatan Layanan API (service.py): Membangun aplikasi FastAPI yang mengelola siklus sesi database via dependency injection (Depends(get_session)) dan menyediakan endpoint GET /produk/ untuk membaca serta mengembalikan seluruh data produk dalam format JSON.

Eksekusi & Pengujian Interaktif: Menjalankan server pengembangan dengan perintah fastapi dev service.py pada [http://127.0.0.1:8000](http://127.0.0.1:8000) dengan fitur auto-reload, lalu memverifikasi ketersediaan endpoint GET /produk/ dan skema model Produk melalui dokumentasi interaktif Swagger UI (/docs).
