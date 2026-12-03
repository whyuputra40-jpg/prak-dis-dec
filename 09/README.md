
## Kerangka Laporan Praktikum Modul 9

**Judul:** Arsitektur Microservices untuk Sistem Terdistribusi: GraphQL dan gRPC
**Nama : Avatar Dava Wahyuputra**
**NIM:255410008**

### BAB I: PENDAHULUAN

* **1.1 Latar Belakang**
* Konsep dasar arsitektur *microservices* pada sistem terdistribusi (pemisahan *frontend* UI/UX dan *backend* berbasis *service*).


* Perbandingan singkat antara teknologi komunikasi API modern (REST API, GraphQL, dan gRPC) serta alasan penggunaan GraphQL dan gRPC dalam praktikum.




* **1.2 Tujuan Praktikum**
* Mampu menyiapkan lingkungan pengembangan Python terisolasi menggunakan `uv`.


* Mampu membangun *endpoint* GraphQL *server* dan melakukan *query* melalui *browser* maupun skrip *client*.


* Mampu mendefinisikan skema Protocol Buffers (`.proto`), mengompilasinya menjadi *stub*, serta membangun layanan *client-server* berbasis gRPC.





### BAB II: DASAR TEORI

* **2.1 GraphQL**
* Pengertian GraphQL sebagai *query language* untuk API di sisi *server*.


* Perbedaan mekanisme pengambilan data pada GraphQL dibandingkan RESTful API serta penggunaan pustaka `Strawberry` dan `gql`.




* **2.2 gRPC dan Protocol Buffers**
* Konsep gRPC (*gRPC Remote Procedure Calls*) untuk komunikasi antar-node menggunakan serialisasi biner Protocol Buffers.


* Peran file definisi `.proto` dan mekanisme pembuatan *stub* (`service_pb2.py` dan `service_pb2_grpc.py`) untuk *request-response*.




* **2.3 Manajemen Lingkungan Python (`uv`) & ORM (`SQLModel`)**
* Fungsi `uv` untuk manajemen versi Python dan *virtual environment* (`.venv`) pada masing-masing direktori proyek.


* Penggunaan `SQLModel` sebagai jembatan penghubung antara objek Python dengan database SQLite.





### BAB III: PERSIAPAN DAN METODOLOGI PRAKTIKUM

* **3.1 Spesifikasi Perangkat Lunak dan Prasyarat**
* Versi Python (`cpython-3.14.5`), manajer paket `uv`, dan file database SQLite (`departemen-sdm.db`).




* **3.2 Struktur Direktori Proyek**
* Penjelasan pembagian direktori `src/graphql` (`client` & `server`) serta `src/grpc` (`client` & `server`) beserta file-file di dalamnya.




* **3.3 Konfigurasi Virtual Environment**
* Langkah pembuatan `.venv`, aktivasi lingkungan kerja, dan instalasi dependensi dari `requirements.txt` di keempat direktori.





### BAB IV: IMPLEMENTASI DAN HASIL PRAKTIKUM

* **4.1 Praktikum GraphQL**
* **Implementasi Server:** Penjelasan kode `graphql-server.py` (model `Sdm`, koneksi SQLite, *resolver* `get_sdms`, dan skema `Strawberry`).


* **Pengujian via GraphQL Explorer:** Tangkapan layar dan analisis hasil eksekusi *query* pada `http://localhost:8000/graphql`.


* **Implementasi Client:** Penjelasan kode `graphql-client.py` menggunakan pustaka `gql` dan `AIOHTTPTransport`, serta analisis output terminal.




* **4.2 Praktikum gRPC**
* **Definisi & Kompilasi Proto:** Penjelasan struktur `service.proto` (`SdmRequest`, `SdmResponse`, `SdmService`) dan proses kompilasi menggunakan `grpc_tools.protoc`.


* **Implementasi Server:** Penjelasan kode `server.py` (implementasi `SdmServiceServicer`, *query* berdasarkan `id`, penanganan *error* `NOT_FOUND`, dan konfigurasi port `50051`).


* **Implementasi Client:** Penjelasan kode `client.py` serta analisis hasil pengujian untuk data yang ditemukan (`id=1`) dan tidak ditemukan (`id=10000`).





### BAB V: PEMBAHASAN TUGAS

* **5.1 Implementasi GraphQL pada Database Tugas Pertemuan Sebelumnya**
* Struktur tabel SQLite yang digunakan (memuat `PRIMARY KEY` serta tipe data `INT`, `CHAR`, `VARCHAR`, `BOOLEAN`, dan `FLOAT`).


* Kode sumber *endpoint* GraphQL *server* dan *client* untuk mengambil seluruh data, disertai tangkapan layar hasil eksekusi.




* **5.2 Implementasi gRPC pada Database Tugas Pertemuan Sebelumnya**
* Definisi file `service.proto` yang disesuaikan dengan seluruh kolom tabel dan proses kompilasinya.


* Kode sumber gRPC *server* dan *client* untuk mengambil salah satu data berdasarkan kriteria tertentu, disertai tangkapan layar hasil eksekusi.





### BAB VI: PENUTUP

* **6.1 Kesimpulan**
***Kesimpulan**

Berdasarkan praktikum Modul 9, dapat dipahami bahwa GraphQL dan gRPC merupakan teknologi yang dapat digunakan untuk komunikasi data dalam sistem terdistribusi. SQLite digunakan sebagai tempat penyimpanan data karyawan dengan berbagai tipe data, yaitu INTEGER, CHAR, VARCHAR, BOOLEAN, dan FLOAT.

Pada implementasi GraphQL, server berhasil menyediakan endpoint untuk mengambil seluruh data karyawan, kemudian client dapat mengakses dan menampilkan data tersebut. Sementara itu, pada implementasi gRPC, komunikasi dilakukan menggunakan Protocol Buffers melalui file `service.proto`. Client berhasil meminta data karyawan berdasarkan ID, menerima seluruh atribut data, serta mendapatkan respons NOT_FOUND ketika data yang diminta tidak tersedia.

Dengan praktikum ini, dapat disimpulkan bahwa GraphQL dan gRPC dapat digunakan untuk membangun komunikasi antarlayanan dengan mekanisme yang berbeda sesuai kebutuhan sistem.






### DAFTAR PUSTAKA

* Referensi dokumentasi resmi yang tercantum pada modul (Strawberry, `gql`, gRPC, dan panduan `uv`).



