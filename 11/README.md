

# LAPORAN PRAKTIKUM SISTEM TERDISTRIBUSI DAN TERDESENTRALISASI
**MODUL 11: SISTEM TERDESENTRALISASI, BLOCKCHAIN, DAN WEB 3.0**

**Identitas Praktikan:**
* **Nama:** [Avatar Dava Wahyuputra]
* **NIM:** [255410008]
* **Program Studi:** Informatika – Universitas Teknologi Digital Indonesia[cite: 1]
* **Dosen Pengampu:** Dr. Bambang Purnomosidi D. P.[cite: 1]

---

## I. TUJUAN PRAKTIKUM
1. Memahami konsep dan keterkaitan antara sistem terdesentralisasi, teknologi *blockchain*, dan visi Web 3.0[cite: 1].
2. Memahami mekanisme kerja algoritma *hashing* (SHA-256) dalam mengunci integritas data pada blok *blockchain*[cite: 1, 2].
3. Mampu membangun dan mensimulasikan struktur *blockchain* sederhana (`UtdiBlockchain`) menggunakan bahasa pemrograman Python[cite: 2, 3, 4].
4. Mampu mengonfigurasi dompet kripto (*wallet*) MetaMask dan melakukan transaksi uji coba pada jaringan *testnet* Ethereum (Sepolia)[cite: 7, 17, 18].

---

## II. DASAR TEORI
*(Ringkas secara singkat poin-poin teori dari modul sebagai pengantar)*
1. **Sistem Terdesentralisasi, Blockchain, dan Web 3.0:** Penjelasan mengenai perbedaan antara konsep arsitektur terdesentralisasi, *blockchain* sebagai salah satu teknologi implementasinya, serta Web 3.0 sebagai visi evolusi internet berbasis kepemilikan data oleh pengguna[cite: 1].
2. **Fungsi Hash Kriptografi:** Penjelasan tentang *hash* (SHA-256), *genesis block*, dan *nonce* dalam menjaga rantai blok agar tidak mudah dimanipulasi[cite: 1, 2, 3].
3. **Jenis Blockchain & Ethereum:** Perbedaan *public*, *private*, dan *consortium blockchain*, serta peran Ethereum dan jaringan *testnet* (Sepolia)[cite: 6, 17].

---

## III. ALAT DAN BAHAN
* **Perangkat Lunak:**
  * Python 3 (beserta modul bawaan `hashlib` dan `time`)[cite: 2]
  * Web Browser (Firefox / Chrome / Brave / Edge)[cite: 8]
  * Ekstensi Wallet MetaMask[cite: 7, 8]
* **Layanan Web:**
  * Chainlink Faucet (`[https://faucets.chain.link/](https://faucets.chain.link/)`) untuk mendapatkan token *testnet* Ethereum Sepolia[cite: 18]

---

## IV. PEMBAHASAN DAN HASIL PRAKTIKUM

### A. Simulasi Hashing (SHA-256)
* **Langkah Kerja & Kode Program:** Menampilkan potongan kode interaktif Python menggunakan modul `hashlib` untuk menghasilkan nilai *hash* dari string `"UTDI"` dan `"Fakultas Teknologi Informasi"`[cite: 2].

  <img width="468" height="364" alt="Screenshot 2026-12-16 215836" src="https://github.com/user-attachments/assets/cc1cc396-f0d3-4fbc-8fb0-c6a058f30bf2" />


* **Hasil Eksekusi (Screenshot):** *(Lampirkan tangkapan layar terminal Anda saat menjalankan script).*
* **Penyelesaian Tugas 1:**
  * Paparkan simpulan mengenai karakteristik hasil proses *hash* (misalnya: panjang karakter output yang selalu tetap 64 karakter heksadesimal/256-bit meskipun panjang input berbeda, sifat deterministik, serta perubahan kecil pada input menghasilkan nilai *hash* yang sangat berbeda / *avalanche effect*).

     Hasil proses hashing menggunakan algoritma SHA-256 pada string "UTDI" dan "Fakultas Teknologi Informasi" menunjukkan bahwa setiap keluaran hash selalu memiliki panjang yang tetap (64 karakter heksadesimal / 256-bit) meskipun panjang teks masukannya berbeda, bersifat deterministik (input yang sama selalu menghasilkan hash yang identik), bersifat satu arah (one-way) sehingga tidak dapat dikembalikan ke teks aslinya, serta sangat sensitif terhadap perubahan sekecil apa pun pada input (avalanche effect) sehingga sangat efektif untuk menjaga integritas data pada blockchain

### B. Implementasi Blockchain Sederhana (`UtdiBlockchain`)
* **Hasil Eksekusi Program:** *(Lampirkan tangkapan layar output terminal saat menjalankan `blockchain_demo_01.py` yang menampilkan Blok #0 hingga Blok #2)*[cite: 4, 5, 6].

* **Penyelesaian Tugas 2 (Penjelasan Source Code):**

  1. **`CoreBlockchain.py`:** Jelaskan struktur kelas `CoreBlockchain`, fungsi atribut (`idx`, `timestamp`, `data`, `previous_hash`, `nonce`, `hash`), serta cara kerja metode `count_hash()` dalam menggabungkan seluruh isi blok dan mengenkripsinya dengan SHA-256[cite: 2, 3].
  
    <img width="468" height="364" alt="Screenshot 2026-12-16 215836" src="https://github.com/user-attachments/assets/734c7d17-2c49-4c4a-bc01-c1eb0543aa64" />

     penjelasan:
      Inisialisasi: Membuat objek informatika_blockchain = UtdiBlockchain.UtdiBlockchain(), yang secara otomatis langsung menghasilkan Blok #0 (Blok Genesis)
  
  2. **`UtdiBlockchain.py`:** Jelaskan inisialisasi rantai (`self.chain`), pembuatan blok awal melalui `init_genesis_block()` dengan `previous_hash = "0"`, serta proses penambahan blok baru pada `add_block()` yang mengaitkan `previous_hash` dengan `last_block.hash`[cite: 3, 4].
    <img width="443" height="402" alt="Screenshot 2026-12-16 220101" src="https://github.com/user-attachments/assets/6b2dcf0e-ed53-4dad-bd1d-d7b09bb56848" />

  penjelasan
    Penambahan Transaksi: Memanggil metode .add_block() sebanyak dua kali untuk mencatat transaksi "Bambang transfer ke Zaky sebesar 5 koin" (Blok #1) dan "Zaky transfer ke Didik sebesar 10 koin" (Blok #2).

  4. **`blockchain_demo_01.py`:** Jelaskan alur instansiasi objek `UtdiBlockchain`, penambahan data transaksi ke dalam blok, dan perulangan (`for`) untuk mencetak seluruh isi *chain*[cite: 4, 5].
    <img width="471" height="329" alt="Screenshot 2026-12-16 220235" src="https://github.com/user-attachments/assets/3fa61fd5-61aa-45d4-a456-51aa6dd4e8f2" />

    penjelasan:
      Menampilkan Rantai: Menggunakan perulangan for untuk menelusuri setiap blok di dalam informatika_blockchain.chain dan mencetak nomor blok, isi data, Hash Sebelumnya, serta Hash Sekarang. Pada hasil keluaran terlihat bahwa nilai Hash Sebelumnya pada Blok #1 sama persis dengan Hash Sekarang milik Blok #0, dan Hash Sebelumnya pada Blok #2 sama persis dengan Hash Sekarang milik Blok #1
  
### C. Konfigurasi Wallet MetaMask dan Uji Coba Testnet Sepolia

* **Langkah Instalasi & Pembuatan Akun:** *(Sertakan dokumentasi/screenshot singkat hasil instalasi ekstensi MetaMask dan pembuatan wallet baru)*[cite: 8, 12, 14].

<img width="466" height="461" alt="Screenshot 2026-12-16 220508" src="https://github.com/user-attachments/assets/3eec476a-ca88-499b-9a7d-ad32111f46e4" />

<img width="473" height="453" alt="Screenshot 2026-12-16 220628" src="https://github.com/user-attachments/assets/94047163-affb-4dd7-8476-eba2dac4ca79" />

<img width="462" height="471" alt="Screenshot 2026-12-16 221012" src="https://github.com/user-attachments/assets/620f1181-e691-4a94-bcfd-2b7f860611b2" />

<img width="248" height="206" alt="Screenshot 2026-12-16 221035" src="https://github.com/user-attachments/assets/4e8a103b-136a-4440-b1b4-00831fdfad0d" />

<img width="317" height="323" alt="Screenshot 2026-12-16 221201" src="https://github.com/user-attachments/assets/3c506833-df02-498b-84df-faae0d928ecc" />

* **Aktivasi Jaringan Sepolia & Klaim Faucet:**
  * *(Sertakan screenshot saat mengubah jaringan ke testnet Sepolia)*[cite: 17, 18].

    <img width="458" height="260" alt="Screenshot 2026-12-16 221339" src="https://github.com/user-attachments/assets/4bcef645-8b4c-461a-b2b4-9a70286218bb" />

  * *(Sertakan screenshot proses klaim token melalui `faucets.chain.link` hingga muncul notifikasi **Finished / Success** beserta Transaction Hash dan saldo token di MetaMask Anda)*[cite: 18, 22, 23].

    <img width="560" height="474" alt="Screenshot 2026-12-17 082955" src="https://github.com/user-attachments/assets/edc76610-61b7-42fd-91f2-dc7fa3c0b666" />

    <img width="629" height="248" alt="Screenshot 2026-12-17 083032" src="https://github.com/user-attachments/assets/86542343-7b97-4271-aa01-470891df7f25" />

    <img width="251" height="61" alt="Screenshot 2026-12-17 083225" src="https://github.com/user-attachments/assets/102ab8a1-cfc2-4e1b-b9a6-72cec8247474" />


---

## V. JAWABAN TUGAS TAMBAHAN (TUGAS 3)
1. **Penjelasan Istilah Ekosistem Web 3.0 & Blockchain:**
  a. DApps (Decentralized Applications): Aplikasi perangkat lunak yang berjalan di atas jaringan komputer terdesentralisasi (blockchain atau P2P), bukan di satu server terpusat milik perusahaan tertentu. Di Ethereum, logika backend DApps dijalankan oleh smart contract, sehingga aplikasi bersifat transparan, tahan sensor, dan tidak memiliki titik kegagalan tunggal (single point of failure).

  b. NFT (Non-Fungible Token): Aset digital berbasis blockchain yang bersifat unik dan tidak dapat dipertukarkan secara setara satu sama lain (berbeda dengan uang kripto biasa seperti 1 ETH yang nilainya sama dengan 1 ETH lainnya). NFT digunakan untuk merepresentasikan bukti kepemilikan digital atas suatu karya seni, tiket, item gim, atau dokumen tertentu.
  
  c. DEX (Decentralized Exchange): Bursa atau platform pertukaran aset kripto yang beroperasi tanpa perantara otoritas terpusat (seperti bank atau perusahaan bursa). Transaksi dilakukan secara langsung antar pengguna (peer-to-peer) menggunakan smart contract, sehingga pengguna tetap memegang kendali penuh atas dompet dan asetnya (contoh: Uniswap).
  
  d. Tokenization: Proses mengubah hak kepemilikan atas suatu aset—baik aset dunia nyata (properti, emas, surat berharga) maupun aset digital—menjadi bentuk token di atas jaringan blockchain. Tokenisasi memungkinkan aset tersebut menjadi lebih mudah dibagi (fractional ownership), dilacak, dan diperdagangkan secara global.
  
  e. Stablecoins: Jenis mata uang kripto yang dirancang untuk memiliki nilai tukar yang stabil dengan cara mematoknya (pegging) pada aset cadangan yang relatif stabil, seperti mata uang fiat (misalnya Dolar AS) atau komoditas emas. Contohnya adalah USDC dan USDT, yang berfungsi meminimalkan volatilitas harga dalam transaksi maupun ekosistem DeFi.

  2.Jika anda akan membangun DApps di Ethereum, peranti pengembangan apa yang akan anda gunakan? Jelaskan mengapa anda memilih peranti pengembangan tersebut selengkap mungkin
  Jika akan membangun DApps di jaringan Ethereum, kombinasi peranti pengembangan yang paling direkomendasikan dan akan digunakan adalah Hardhat, Solidity, Remix IDE (untuk prototipe awal), dan Ethers.js (serta MetaMask untuk koneksi wallet).
Alasan pemilihan:
Hardhat (Framework Utama):
Menyediakan Hardhat Network, yaitu jaringan Ethereum lokal bawaan yang memungkinkan pengembang melakukan kompilasi, deployment, dan pengujian smart contract secara cepat tanpa harus menghabiskan token atau menunggu konfirmasi testnet setiap saat.
Memiliki fitur debugging yang sangat baik, termasuk dukungan pesan error (stack trace) dan console.log() langsung di dalam kode Solidity.
Ekosistem plugin yang luas (misalnya integrasi dengan OpenZeppelin, Etherscan verification, dan unit testing berbasis Mocha/Chai).
Solidity: Merupakan bahasa pemrograman standar industri dan paling matang untuk menulis smart contract di atas Ethereum Virtual Machine (EVM), dengan dukungan dokumentasi yang lengkap.
Ethers.js (Library Frontend): Berfungsi sebagai jembatan yang menghubungkan antarmuka web (frontend seperti React/Next.js) dengan smart contract di blockchain melalui dompet pengguna seperti MetaMask. Ukurannya ringan, modular, memiliki arsitektur yang rapi, dan sangat mudah digunakan dibandingkan pustaka yang lebih lama.
Remix IDE (Pendukung Awal): Sangat berguna untuk membuat prototipe cepat, mempelajari sintaks Solidity, dan melakukan uji coba deployment langsung dari peramban web tanpa perlu konfigurasi lingkungan lokal yang rumit.
---

## VI. KESIMPULAN
*(Tuliskan poin-poin rangkuman yang Anda peroleh setelah menyelesaikan seluruh rangkaian praktikum dari Modul 11, mulai dari cara kerja hash, keterkaitan antarblok pada blockchain, hingga penggunaan wallet pada jaringan testnet Ethereum).*
Berdasarkan praktikum Modul 11, sistem terdesentralisasi merupakan konsep arsitektur yang mendelegasikan kontrol dan pengambilan keputusan ke sekumpulan node, blockchain menjadi salah satu teknologi implementasinya melalui rantai blok yang saling terkait dan dikunci menggunakan hash SHA-256 pada UtdiBlockchain, sedangkan Web 3.0 merepresentasikan visi generasi internet berbasis desentralisasi dan kepemilikan data oleh pengguna. Selain itu, konfigurasi wallet MetaMask serta pengisian token uji coba melalui faucet pada jaringan testnet Ethereum Sepolia memberikan bekal praktis awal untuk berinteraksi dengan ekosistem jaringan blockchain sebelum melangkah ke pengembangan smart contract.

---
