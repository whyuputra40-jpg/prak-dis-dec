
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
  
<img width="458" height="232" alt="Screenshot 2026-12-02 222359" src="https://github.com/user-attachments/assets/2e0e4c14-dfc6-485c-81b1-8c557d30ced1" />

penjelasan:
  terminal Linux yang menjalankan perintah ls -R src di dalam direktori ~/praktikum/modul-09 untuk menampilkan struktur folder dan file secara rekursif. Di dalam direktori src, terdapat dua subdirektori utama untuk implementasi arsitektur API berbasis Python, yaitu graphql dan grpc, yang masing-masing dibagi lagi menjadi folder client dan server. Bagian graphql berisi skrip graphql-client.py dan graphql-server.py beserta file dependensi requirements.txt dan basis data SQLite departemen-sdm.db pada sisi server. Sementara itu, bagian grpc memiliki struktur serupa dengan tambahan file kontrak skema Protocol Buffers (service.proto) serta kode hasil kompilasinya (service_pb2.py dan service_pb2_grpc.py) di kedua sisi client dan server guna mendukung komunikasi layanan jarak jauh.


* **Pengujian via GraphQL Explorer:** Tangkapan layar dan analisis hasil eksekusi *query* pada `http://localhost:8000/graphql`.

<img width="473" height="90" alt="Screenshot 2026-12-02 223053" src="https://github.com/user-attachments/assets/850c7357-3728-494d-ad61-22ce16f7b809" />

penjelasan:
  proses menjalankan server GraphQL menggunakan perintah uv run uvicorn graphql-server:schema --host 0.0.0.0 --port 8000 di dalam direktori ~/praktikum/modul-09/src/graphql/server dengan lingkungan (server) aktif. Log terminal memperlihatkan bahwa proses server Uvicorn berhasil dimulai (PID 1047), inisialisasi aplikasi selesai, dan server kini aktif mendengarkan permintaan pada alamat [http://0.0.0.0:8000](http://0.0.0.0:8000) sehingga siap menerima query atau mutasi dari client.

* **proses pengujian query GraphQL menggunakan antarmuka interaktif GraphiQL terhadap server GraphQL**

<img width="946" height="476" alt="Screenshot 2026-12-02 223908" src="https://github.com/user-attachments/assets/fbea89c4-f6cb-4dde-a1d2-259934b3ede4" />
  
penjelasan:
  pengujian query GraphQL menggunakan antarmuka interaktif GraphiQL terhadap server GraphQL yang sedang berjalan. Pada panel kiri dikirimkan query untuk mengambil field id, npp, dan nama dari data sdms, lalu server mengembalikan respons JSON pada panel kanan berisi tiga data karyawan (Karyawan 1, Karyawan 2, dan Karyawan 3) beserta id dan npp-nya masing-masing.   
Screenshot 2026-12-02 223053.png
+ 2



* **4.2 Praktikum gRPC**
* **Definisi & Kompilasi Proto:** Penjelasan struktur `service.proto` (`SdmRequest`, `SdmResponse`, `SdmService`) dan proses kompilasi menggunakan `grpc_tools.protoc`.

<img width="473" height="265" alt="Screenshot 2026-12-03 003626" src="https://github.com/user-attachments/assets/fa01c44b-0d8c-4c70-bd5f-a3e75a11ab8d" />

penjelasan:
  Gambar tersebut menampilkan isi file service.proto (cat service.proto) yang mendefinisikan struktur kontrak layanan gRPC sesuai dengan implementasi proyek Anda (package mydb;, SdmRequest dengan int32 id, SdmResponse dengan id, npp, dan nama, serta SdmService dengan RPC GetSdm).

* **Implementasi Server:** Penjelasan kode `server.py` (implementasi `SdmServiceServicer`, *query* berdasarkan `id`, penanganan *error* `NOT_FOUND`, dan konfigurasi port `50051`).

<img width="448" height="329" alt="Screenshot 2026-12-03 003909" src="https://github.com/user-attachments/assets/3c5180d8-7aac-4067-b1e2-c0b57accbcc4" />

penjelasan:
  Gambar tersebut menampilkan tangkapan layar terminal Ubuntu yang menjalankan perintah cat server.py di direktori ~/praktikum/modul-09/src/grpc/server untuk memperlihatkan implementasi server gRPC berbasis Python dan SQLModel. Pada kode tersebut, kelas SdmServiceServicer mengimplementasikan metode GetSdm yang melakukan query ke basis data SQLite (departemen-sdm.db) berdasarkan request.id, menetapkan status error grpc.StatusCode.NOT_FOUND beserta pesan detail jika data tidak ditemukan, serta mengembalikan objek SdmResponse (id, npp, dan nama) apabila data tersedia. Selain itu, fungsi serve() menginisialisasi server gRPC dengan ThreadPoolExecutor, mendaftarkan layanan ke server, dan mengonfigurasinya agar mendengarkan koneksi masuk pada port 50051 ([::]:50051)

* **Implementasi Client:** Penjelasan kode `client.py` serta analisis hasil pengujian untuk data yang ditemukan (`id=1`) dan tidak ditemukan (`id=10000`).

<img width="470" height="38" alt="Screenshot 2026-12-03 002157" src="https://github.com/user-attachments/assets/bcceba4b-4bbc-42ba-a490-a5394d08df18" />

penjelasan:
  Tangkapan layar terminal Ubuntu tersebut menampilkan isi skrip client.py melalui perintah cat client.py serta hasil eksekusinya dengan python client.py terhadap server gRPC di localhost:50051 menggunakan SdmServiceStub. Pada pengujian pertama (id=1), permintaan GetSdm berhasil mengembalikan data yang sesuai (ID=1, NPP=112233, Nama=Karyawan 1), sedangkan pada pengujian kedua (id=10000) pengecualian grpc.RpcError tertangkap dan menampilkan StatusCode.NOT_FOUND - User not found karena data tidak tersedia di server.


### BAB V: PEMBAHASAN TUGAS

* **5.1 Implementasi GraphQL pada Database Tugas Pertemuan Sebelumnya**
* Struktur tabel SQLite yang digunakan (memuat `PRIMARY KEY` serta tipe data `INT`, `CHAR`, `VARCHAR`, `BOOLEAN`, dan `FLOAT`).

<img width="392" height="398" alt="Screenshot 2026-12-03 002538" src="https://github.com/user-attachments/assets/0351b77a-ad66-439a-b363-2bbaab6b8b0f" />


penjelasan:
  Gambar tersebut menampilkan proses pengecekan isi tabel karyawan pada basis data SQLite src/graphql/server/departemen-sdm.db menggunakan skrip singkat Python (python3 - <<'PY') di terminal. Perintah SELECT * FROM karyawan mengambil seluruh baris data dan mencetak tiga record karyawan (Karyawan 1, Karyawan 2, dan Karyawan 3) beserta ID, NPP, status/flag, dan nilai gaji sebelum menutup koneksi basis data.

* Kode sumber *endpoint* GraphQL *server* dan *client* untuk mengambil seluruh data, disertai tangkapan layar hasil eksekusi.

<img width="420" height="435" alt="Screenshot 2026-12-03 002631" src="https://github.com/user-attachments/assets/ba0ef329-bd77-4fde-a834-d18778fb9142" />

<img width="472" height="467" alt="Screenshot 2026-12-03 003106" src="https://github.com/user-attachments/assets/33d0b212-4d09-4696-ab13-761c762fcc7d" />

penjelasan:
  Gambar pertama menampilkan implementasi server GraphQL menggunakan Strawberry dan SQLModel dengan model tabel Karyawan (id, npp, nama, aktif, gaji) yang terhubung ke basis data SQLite departemen-sdm.db, fungsi resolver get_karyawan() untuk mengambil seluruh data, serta tipe KaryawanType dan Query.karyawan untuk mengekspos daftar data tersebut. Gambar kedua memperlihatkan pengujian query karyawan beserta field lengkapnya melalui antarmuka GraphiQL, yang mengembalikan respons JSON berisi tiga data karyawan (Karyawan 1, Karyawan 2, dan Karyawan 3) beserta status aktif dan gaji-nya masing-masing

* **5.2 Implementasi gRPC pada Database Tugas Pertemuan Sebelumnya**
* Definisi file `service.proto` yang disesuaikan dengan seluruh kolom tabel dan proses kompilasinya.
  
<img width="473" height="265" alt="Screenshot 2026-12-03 003626" src="https://github.com/user-attachments/assets/ccbcfded-48ce-461c-9b59-1d76439ba6d8" />

penjelasan:
  service.proto (cat service.proto) yang mendefinisikan kontrak layanan gRPC menggunakan sintaks proto3 dan package mydb. Di dalamnya terdapat definisi pesan SdmRequest dengan field id (int32), pesan SdmResponse yang memuat field id (int32), npp (string), dan nama (string), serta layanan SdmService yang menyediakan metode RPC GetSdm untuk menerima SdmRequest dan mengembalikan SdmResponse.

* Kode sumber gRPC *server* dan *client* untuk mengambil salah satu data berdasarkan kriteria tertentu, disertai tangkapan layar hasil eksekusi.


<img width="475" height="484" alt="Screenshot 2026-12-03 004259" src="https://github.com/user-attachments/assets/611aa26a-94d8-4aaf-9586-377b5f498215" />

<img width="473" height="153" alt="Screenshot 2026-12-03 004329" src="https://github.com/user-attachments/assets/503c78b2-272a-4bf2-b54e-7490407cc61d" />

penjelasan:
  gRPC server dan client untuk mengambil satu data berdasarkan kriteria id (SdmRequest(id=1)), lengkap dengan hasil eksekusi client (ID: 1, NPP: "112233", Nama: "Karyawan 1") pada port 50051. Meski demikian, teks di dalam gambar tersebut masih memiliki beberapa ketidakakuratan sintaks/nama objek jika dibandingkan dengan implementasi asli proyek Anda (seperti Sdm pada server.py dan client.py sebelumnya), sehingga lebih cocok dijadikan ilustrasi alur umum daripada kode mentah siap jalan.

### BAB VI: PENUTUP

* **6.1 Kesimpulan**
***Kesimpulan**

Berdasarkan praktikum Modul 9, dapat dipahami bahwa GraphQL dan gRPC merupakan teknologi yang dapat digunakan untuk komunikasi data dalam sistem terdistribusi. SQLite digunakan sebagai tempat penyimpanan data karyawan dengan berbagai tipe data, yaitu INTEGER, CHAR, VARCHAR, BOOLEAN, dan FLOAT.

Pada implementasi GraphQL, server berhasil menyediakan endpoint untuk mengambil seluruh data karyawan, kemudian client dapat mengakses dan menampilkan data tersebut. Sementara itu, pada implementasi gRPC, komunikasi dilakukan menggunakan Protocol Buffers melalui file `service.proto`. Client berhasil meminta data karyawan berdasarkan ID, menerima seluruh atribut data, serta mendapatkan respons NOT_FOUND ketika data yang diminta tidak tersedia.

Dengan praktikum ini, dapat disimpulkan bahwa GraphQL dan gRPC dapat digunakan untuk membangun komunikasi antarlayanan dengan mekanisme yang berbeda sesuai kebutuhan sistem.




