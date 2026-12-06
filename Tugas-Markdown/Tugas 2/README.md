# TUGAS KONSEP JARINGAN

## TUGAS KE - 2: Model Referensi OSI & Arsitektur TCP/IP

| Informasi | Keterangan |
| :--- | :--- |
| Nama | Muhammad Alfin Ramadan |
| NRP | 3125600052 |
| Kelas | 2 D4 IT B |
| Mata Kuliah | Teori Konsep Jaringan |
| Dosen | Pak Ferry |

---

### Pembahasan

#### Level A — Ingatan dan Pemahaman

1. **Alasan berlapis:** Memecah kerumitan sistem menjadi modul agar mudah diperbaiki, diuji, dan memastikan perangkat lintas-vendor dapat saling terhubung.
2. **Layanan vs Antarmuka vs Protokol:**
   * **Layanan:** Fungsi yang diberikan ke *layer* atasnya.
   * **Antarmuka:** Cara *layer* mengakses layanan tersebut di sistem yang sama.
   * **Protokol:** Aturan komunikasi antar-*layer* sejawat di sistem yang berbeda.
3. **7 Lapisan OSI:** *Physical*, *Data Link*, *Network*, *Transport*, *Session*, *Presentation*, *Application*.
4. **4 Lapisan TCP/IP:** *Network Access*, *Internet*, *Transport*, *Application*.
5. **Alasan TCP/IP 5 lapisan:** Untuk memisahkan pembahasan konseptual antara perangkat fisik (kabel/sinyal) dengan pengalamatan lokal (MAC/Frame) untuk kemudahan edukasi.
6. **Perbedaan PDU:** *Frame* (Data Link/L2), *IP Packet* (Network/L3), *TCP Segment* dan *UDP Datagram* (Transport/L4).
7. **Header, Trailer, Payload:**
   * **Header:** Info kontrol di depan.
   * **Trailer:** Info kontrol di belakang (misal deteksi *error*).
   * **Payload:** Muatan data asli.
8. **Enkapsulasi & Dekapsulasi:**
   * **Enkapsulasi:** Pembungkusan data dengan *header* saat turun *layer*.
   * **Dekapsulasi:** Pelepasan *header* saat data naik *layer*.
9. **Multiplexing & Demultiplexing:**
   * **Multiplexing:** Menggabung banyak aliran aplikasi ke satu jaringan.
   * **Demultiplexing:** Memilah paket yang datang ke aplikasi yang tepat sesuai *port*.
10. **OSI bukan spesifikasi:** OSI adalah kerangka teori (model referensi) untuk standardisasi, sementara implementasi protokol nyatanya adalah arsitektur TCP/IP.

---

#### Level B — Penerapan dan Analisis

11. **Pemetaan TCP/IP:** *Application* (HTTP, DNS, TLS), *Transport* (TCP, UDP, QUIC), *Internet* (IPv6, ICMP), *Network Access* (Ethernet, Wi-Fi). *Catatan:* QUIC memakai UDP tapi secara fungsional memberikan layanan *Transport*.
12. **Enkapsulasi DNS:**
    $$\text{Data DNS} \rightarrow \text{UDP Header (Port)} \rightarrow \text{IPv4 Header (IP asal/tujuan)} \rightarrow \text{Ethernet Header (MAC) + Trailer}$$
13. **Enkapsulasi HTTP/3:**
    $$\text{Data HTTP/3} \rightarrow \text{QUIC} \rightarrow \text{UDP} \rightarrow \text{IPv4/v6} \rightarrow \text{Link}$$
    QUIC mengelola koneksi dan keandalan data secara mandiri, sehingga tergolong *transport* meskipun dibungkus oleh UDP.
14. **Paket via Router (Tanpa NAT):** *Header* L2 (MAC asal/tujuan) berubah total. *Header* IP (IP asal/tujuan) tetap, hanya nilai TTL yang berkurang.
15. **Paket via Router (Dengan NAT):** Selain *header* L2 yang diganti, *header* L3 (IP sumber) dan L4 (Port sumber) juga akan diubah oleh *router*.
16. **Hipotesis Checksum Wireshark:** Fitur *TCP/Checksum offload* aktif. Wireshark menyadap data dari OS sebelum kartu jaringan (NIC *hardware*) selesai menghitung dan menyematkan *checksum* yang sebenarnya.
17. **Diagnosis IP vs Nama DNS:** Gangguan murni ada di Layer 7 (*Application*); sistem gagal melakukan resolusi DNS, sedangkan konektivitas dasar jaringan normal.
18. **Hipotesis ICMP sukses, HTTPS gagal:**
    1. *Firewall* memblokir *port* 443.
    2. *Web server* mati.
    3. Sertifikat TLS kedaluwarsa.
    4. Kesalahan *handshake* TLS.
    5. Kegagalan layanan *database* di belakang web.
    6. Konfigurasi *proxy*/*load balancer* salah.
19. **Koneksi TCP vs Sesi:** Sesi adalah *state* logika aplikasi, koneksi adalah jalur data. *Contoh:* Koneksi TCP terputus saat ganti jaringan dari Wi-Fi ke seluler, namun token sesi *login* tetap aktif di *server*.
20. **Posisi Enkripsi:** Enkripsi tidak kaku di *Presentation*; bisa di L2 (MACsec), L3 (IPsec), L4 (TLS), atau langsung di dalam aplikasi (Layer 7).

---

#### Level C — Evaluasi dan Sintesis

21. **Relevansi OSI:** Tetap krusial sebagai bahasa universal *troubleshooting* dan alat pemecahan masalah (diagnosis logis), terlepas dari ketiadaan implementasi *software* OSI murni.
22. **Strict vs Cross-Layer:** *Strict layering* menjaga sistem tetap rapi, modular, dan terisolasi dari *bug*. *Cross-layer* mempercepat kinerja (efisiensi *real-time*) tetapi merusak arsitektur dan membuat sistem rumit diperbarui.
23. **Video Tersendat (Wi-Fi Sibuk):**
    * **L1:** Interferensi frekuensi radio memuncak.
    * **L2:** Antrean CSMA/CA di akses poin macet (*CSMA timeout*).
    * **L3/L4:** UDP mengalami banyak *packet loss*.
    * **L7:** Aplikasi merespons dengan menurunkan resolusi *codec* video.
24. **Desain Lab Paket:** Buka situs non-HTTPS. Jalankan Wireshark. Siswa menganalisis Ethernet (MAC), IPv4 (Alamat IP), TCP (Port 80), dan HTTP (teks asli/*payload*) tanpa melanggar privasi kredensial *login*.
25. **Enkapsulasi VXLAN:** Urutan PDU:
    $$\text{ETH luar} \rightarrow \text{IP luar} \rightarrow \text{UDP} \rightarrow \text{VXLAN} \rightarrow \text{ETH dalam} \rightarrow \text{IP dalam} \rightarrow \text{Payload}$$
    Risikonya, penumpukan *header* membuat ukuran paket melebihi batas MTU jaringan *underlay*, memicu pembuangan (*drop*) paket.
26. **Cakupan Enkripsi:** MACsec (aman 1 *hop* fisik), IPsec (aman antar-*site*/*router*), TLS (aman antar-proses OS), E2E App (aman mutlak antarpengguna, perantara/*server* tidak bisa mendeskripsi).
27. **Pergeseran Fungsi Perangkat:** Fitur seperti *Deep Packet Inspection* pada *firewall* modern mematahkan aturan lama karena perangkat perantara kini membaca dan memanipulasi informasi hingga Layer 7.
28. **Prinsip End-to-End Integritas:** Mengecek *error* hanya di *router* perantara tidak menjamin keutuhan. Data bisa rusak saat berada di dalam memori OS penerima. Validasi keutuhan mutlak harus ada di *layer* akhir (aplikasi *endpoint*).
29. **Interaksi Retry Storm:** *Lag* kecil membuat TCP mencoba kirim ulang (L4), lalu *Service Mesh* melakukan *retry* paksa, yang ditambah aksi pengguna me-*refresh* paksa web (L7). Tindakan berlapis ini justru menciptakan efek DDoS internal ke *server*.
30. **Argumen Model 5 Lapisan:** Optimal untuk pedagogi IT (khususnya tingkat universitas). Model ini mempertahankan tumpukan TCP/IP yang nyata, namun memisahkan fungsi kabel/sinyal (*Physical*) dengan alamat lokal MAC (*Data Link*) agar sesi laboratorium *hardware* lebih jelas.

---

### Kesimpulan
Pemisahan arsitektur jaringan ke dalam lapisan-lapisan (Model OSI 7 lapisan, TCP/IP 4 lapisan, maupun model pedagogis 5 lapisan) mempermudah perancangan protokol, proses enkapsulasi/dekapsulasi PDU, *multiplexing*, serta diagnosis masalah (*troubleshooting*) dari lapisan fisik hingga aplikasi. Meski implementasi modern seperti QUIC, VXLAN, NAT, dan *Deep Packet Inspection* membuat batas antarlapisan semakin dinamis, prinsip modularitas dan validasi *end-to-end* tetap menjadi fondasi utama keandalan dan keamanan komunikasi jaringan.
