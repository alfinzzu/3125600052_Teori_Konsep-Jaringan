# TUGAS KONSEP JARINGAN

## TUGAS KE - 1: Konsep Dasar Jaringan Komputer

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

##### 1. Pengertian Jaringan Komputer dan Empat Unsur Pokoknya
Menurut pemahaman saya, jaringan komputer adalah kumpulan perangkat otonom yang saling terhubung menggunakan media komunikasi tertentu untuk bertukar data dan berbagi sumber daya. Empat unsur pokoknya adalah:
* **Perangkat akhir (*host/end system*):** Komputer, HP, atau server pengirim/penerima data.
* **Media komunikasi:** Jalur fisik atau nirkabel (kabel LAN, fiber optik, Wi-Fi).
* **Perangkat perantara:** Alat pengatur lalu lintas data, seperti *switch* dan *router*.
* **Protokol:** Aturan yang disepakati agar perangkat bisa saling "berbicara" (misal TCP/IP).

##### 2. Perangkat Otonom dalam Jaringan
Perangkat otonom berarti perangkat tersebut memiliki prosesor dan sistem operasinya sendiri untuk memproses instruksi. Saat terhubung ke jaringan, komputer kita tetap menjadi komputer yang mandiri, berbeda dengan *dumb terminal* zaman dulu yang hanya berfungsi sebagai layar untuk *mainframe* pusat.

##### 3. Beda Data, Sinyal, dan Paket
* **Data:** Informasi mentah yang mau kita kirim (seperti file gambar atau teks).
* **Sinyal:** Bentuk fisik dari data saat melewati media komunikasi (seperti pulsa tegangan listrik di kabel LAN atau cahaya di serat optik).
* **Paket:** Data yang sudah dipecah-pecah menjadi bagian kecil dan diberi "amplop" informasi (alamat asal/tujuan) agar bisa dikirim lewat jaringan.

##### 4. Beda PAN, LAN, MAN, dan WAN (Tanpa patokan jarak)
Dari yang saya tangkap, perbedaannya lebih ke arah siapa yang mengelola (*administrative control*):
* **PAN:** Jangkauan personal individu (milik pribadi), seperti koneksi *headset* Bluetooth ke HP.
* **LAN:** Dikelola oleh satu administrasi/organisasi (seperti jaringan internal kampus atau kantor).
* **MAN:** Menghubungkan beberapa LAN dalam satu area kota, biasanya melibatkan pihak ketiga (operator) untuk infrastrukturnya.
* **WAN:** Melibatkan banyak operator dan melewati batas geografis antar wilayah atau negara.

##### 5. Beda Intranet, Ekstranet, dan Internet Publik
* **Intranet:** Jaringan internal tertutup yang cuma bisa diakses oleh orang dalam organisasi (misal portal pegawai).
* **Ekstranet:** Jaringan internal yang sengaja dibuka sedikit untuk pihak luar yang tepercaya, seperti vendor atau mitra bisnis.
* **Internet Publik:** Jaringan global yang terbuka dan terhubung secara publik.

##### 6. Mengapa Wi-Fi tidak sama dengan Internet?
Wi-Fi hanyalah teknologi media transmisi nirkabel lokal (sebagai pengganti kabel LAN). Kita bisa membuat jaringan Wi-Fi di rumah untuk menghubungkan laptop ke printer tanpa adanya koneksi Internet sedikit pun. Internet adalah jalan tol globalnya, sedangkan Wi-Fi hanya jembatan penghubung di dalam rumah.

##### 7. Client, Server, dan Peer
* **Client:** Pihak yang meminta layanan atau data (contoh: *browser web* di laptop saya).
* **Server:** Komputer kuat yang melayani permintaan data terus-menerus.
* **Peer:** Komputer yang posisinya setara; bisa bertindak sebagai *client* (meminta) sekaligus *server* (melayani) di waktu bersamaan (contoh: Torrent).

##### 8. Bandwidth, Throughput, dan Goodput
* **Bandwidth:** Kapasitas jalan tolnya secara teori (misal langganan 100 Mbps).
* **Throughput:** Kecepatan aktual semua data yang lewat (termasuk *header* protokol).
* **Goodput:** Kecepatan aktual dari isi "muatan" data aplikasi yang benar-benar kita terima (tanpa menghitung *overhead* jaringan).

##### 9. Empat Komponen Nodal Delay
* ***Processing delay*:** Waktu *router* mengecek paket.
* ***Queuing delay*:** Waktu paket antre di dalam *router* saat jaringan sibuk.
* ***Transmission delay*:** Waktu untuk mendorong paket ke kabel fisik.
* ***Propagation delay*:** Waktu tempuh sinyal fisik melewati panjang kabel.

##### 10. Web Bukan Internet
Internet adalah infrastruktur jalanannya (jaringan dari jaringan), sedangkan Web (*World Wide Web*) hanyalah salah satu "mobil" yang lewat di atasnya (menggunakan protokol HTTP). Selain Web, ada email (SMTP), FTP, dan SSH yang juga lewat di jalan Internet.

---

#### Level B — Penerapan dan Analisis

##### 11. Perhitungan Transmission Delay
* Ukuran paket ($L$) = $1.000\text{ byte} = 8.000\text{ bit}$.
* Kapasitas Tautan ($R$) = $10\text{ Mbps} = 10.000.000\text{ bps}$.

$$d_{\text{trans}} = \frac{L}{R} = \frac{8.000}{10.000.000} = 0,0008\text{ detik}$$

Jadi, waktu transmisi idealnya adalah **0,8 milidetik**. Komponen yang belum masuk hitungan adalah *propagation delay* (tergantung jarak), *queuing delay* (kalau lagi padat), dan *processing delay*.

##### 12. Lima Hipotesis Lantai Kampus Lambat (Padahal ISP 2 Gbps)
1. Access Point Wi-Fi di lantai tersebut sudah usang atau mengalami interferensi berat.
2. *Switch* distribusi yang dipakai di lantai itu mentok di port 10/100 Mbps (*bottleneck* perangkat keras).
3. Ada kesalahan *Quality of Service* (QoS) atau limitasi *bandwidth* dari admin untuk VLAN lantai tersebut.
4. Kabel *uplink* dari lantai tersebut ke *core switch* kampus bermasalah atau jelek kualitasnya.
5. Ada perangkat mahasiswa yang memonopoli jaringan (misalnya kena *malware* atau unduh *torrent* tanpa limit).

##### 13. Kebutuhan Backup vs Video Call
* **Transfer Backup:** Sangat butuh *Throughput* tinggi untuk kirim file besar. Mereka tidak peduli dengan latensi (*delay-tolerant*), yang penting datanya utuh (*zero packet loss*).
* **Video Call:** *Bandwidth* sedang tidak masalah, tapi sangat sensitif terhadap *Latency*, *Jitter* (variasi latensi), dan *Packet loss*. Datanya harus *real-time*.

##### 14. Evaluasi Redundansi Dua Koneksi di Tiang yang Sama
Berdasarkan prinsip keandalan jaringan, ini adalah rancangan redundansi yang buruk. Keduanya berbagi *Single Point of Failure* di *layer* fisik. Jika ada truk menabrak tiang atau pohon tumbang yang memutuskan kabel, kedua koneksi Internet kampus akan mati total. Redundansi yang baik harus memiliki jalur rute fisik yang berbeda.

##### 15. Bandwidth Tambahan vs Jarak Server
Menambah *bandwidth* ibarat melebarkan jalan tol jadi 10 lajur. Kita bisa menampung ribuan mobil lebih banyak (kapasitas/*throughput* naik). Tapi, kecepatan maksimal mobil tersebut tidak bisa bertambah cepat melewati batas jarak fisik (Amerika tetap jauh dari Indonesia). Kecepatan transfer (*propagation delay*) dibatasi oleh hukum fisika kecepatan cahaya, jadi melebarkan lajur tidak memotong jarak tempuh *ping*/*latency*.

##### 16. Availability 99,9% vs 99,99%
* **SLA 99,9%:** Ada toleransi mati 0,1% dari setahun ($365 \times 24\text{ jam} \times 0,001 \approx 8,76\text{ jam}$). Jaringan boleh mati maksimal ~8 jam 46 menit per tahun.
* **SLA 99,99%:** Toleransi mati 0,01%. Jaringan cuma boleh mati maksimal ~52 menit per tahun. Perbedaannya sangat jauh untuk layanan krusial.

##### 17. Distribusi Berkas ke Ribuan User (Client-Server vs P2P)
* **Client-Server:** Mudah dikontrol keamanannya, tapi jika ribuan orang mengunduh bersamaan, *server* akan KO (*bottleneck* di jalur *server*).
* **P2P:** Skalabilitas luar biasa karena mahasiswa yang sudah mengunduh sebagian file ikut menyebarkannya ke teman lain (*peer*), meringankan beban pusat. Kelemahannya: susah dipantau, butuh aplikasi khusus, dan berisiko keamanan (penyisipan *malware*).

##### 18. Beda Topologi Fisik dan Logis di Kampus
Topologi fisik berbentuk *Star* (semua PC Lab 1 dan Lab 2 dicolok ke satu *switch* yang sama). Tapi topologi logisnya bisa beda jika admin menerapkan VLAN. PC Lab 1 diset VLAN 10 dan PC Lab 2 diset VLAN 20. Meski di kotak *switch* yang sama, data dari Lab 1 tidak bisa menyeberang langsung ke Lab 2 secara logis tanpa melewati *router*.

---

#### Level C — Evaluasi dan Sintesis

##### 19. Rancangan Segmentasi Jaringan Kampus
Sebagai admin jaringan semester 3, saya akan merancang VLAN seperti ini untuk memecah *broadcast domain* dan keamanan:
* **VLAN Mahasiswa:** Internet murni dengan pembatasan trafik (*bandwidth limiter*). Tidak bisa *ping* ke *server* lokal kampus.
* **VLAN Staf Admin:** Akses prioritas tinggi ke *server* sistem informasi akademik (SIAKAD) dan Internet.
* **VLAN Tamu:** Terisolasi total (*Guest Network*), hanya dapat akses Internet kecepatan rendah pakai portal *login*.
* **VLAN Lab Riset:** Diberi kelonggaran *port forwarding* jika butuh menguji *server*/IoT keluar, tapi dipisahkan tembok api (*firewall*) dari jaringan kampus utama.
* **VLAN CCTV:** Terisolasi dari Internet sama sekali (*intranet* lokal ke NVR).

##### 20. Evaluasi Pernyataan "Jaringan Internal Aman Tanpa Enkripsi karena Ada Firewall"
Ini adalah miskonsepsi yang sangat fatal menurut prinsip CIA (*Confidentiality, Integrity, Availability*):
* **Confidentiality:** Kalau mahasiswa iseng membuka aplikasi Wireshark di jaringan lokal yang tidak dienkripsi, dia bisa menyadap kata sandi admin (*sniffing*).
* **Integrity:** Seseorang bisa mencegat paket data di tengah jalan (Serangan *Man-In-The-Middle*) dan memodifikasi isinya sebelum sampai ke *server*.
* **Kesimpulan:** *Firewall* itu seperti pagar rumah. Kalau malingnya sudah masuk rumah (misal *malware* menyebar lewat *flashdisk*), pagar tidak berguna. Harus pakai prinsip *Zero Trust* (enkripsi TLS/SSL di mana-mana).

##### 21. Internet Berkembang Tanpa Otoritas Pusat
Internet bisa sebesar ini karena sifat operasionalnya terdesentralisasi pakai standar terbuka (IETF/RFC).
* **Manfaat:** Inovasi sangat cepat (siapa saja bisa buat alat asal pakai TCP/IP) dan tahan banting. Kalau *routing* satu negara mati, data berbelok otomatis lewat negara lain.
* **Risiko:** Karena basisnya saling percaya antar operator, konfigurasi *routing* BGP yang salah dari satu ISP kecil bisa bikin nyasar lalu lintas raksasa perusahaan global (*BGP Hijacking*).

##### 22. Circuit Switching vs Packet Switching untuk Suara
Dulu, telepon (*Circuit*) mem-*booking* satu jalur kabel khusus dari awal sampai akhir. Bagus, tapi sangat boros. Sekarang (*Packet*), suara dipecah kecil-kecil, dicampur paket data lain, lalu dikirim ke Internet. Suara sekarang tetap jernih karena pipa jaringan (*bandwidth*) kita sangat raksasa dibanding dulu, plus ada teknologi QoS yang memprioritaskan paket suara agar tidak mengantre lama di *router*.

##### 23. Prosedur Investigasi "Internet Lambat"
1. **Pengumpulan bukti:** Tanya korban. Lambatnya di Web SIAKAD saja atau semua situs? Pakai Wi-Fi atau LAN?
2. **Tes Hipotesis:** Lakukan `ping` ke *Gateway* (*Router* lokal). Kalau *ping*-nya stabil, masalah bukan di Wi-Fi. Lalu lakukan `traceroute` ke `8.8.8.8`. Kalau RTT loncat tinggi di luar kampus, berarti jalur ISP yang sedang penuh (*congested*). Cek kueri DNS dengan `nslookup`.
3. **Kriteria berhasil:** Latensi konstan di bawah 50ms, nol *packet loss*, situs terbuka instan, *speedtest* tembus ~80% dari batas langganan.

##### 24. Beda Data IPv6 Google dan APNIC
Google mengukur persentase orang yang mengakses layanan Google menggunakan perangkat yang tembus IPv6. APNIC biasanya menyebar *script tracker* di berbagai web acak. Nilainya di Indonesia sering beda karena mayoritas provider HP (Telkomsel/Indosat) sudah otomatis *native* IPv6 (membuat *stats* tinggi di HP), sedangkan ISP rumah kadang masih IPv4.

##### 25. Satelit Orbit Rendah (LEO/Starlink) untuk Kampus Terpencil
* **Kinerja:** LEO memiliki *latency* yang luar biasa mendingan (30–60 ms) dibanding satelit jadul GEO (>500 ms) karena posisinya dekat dengan bumi. Sangat layak.
* **Cuaca & Ketergantungan:** Sinyal frekuensi tinggi LEO sangat rawan *Rain Fade* (mati saat hujan deras badai).
* **Biaya:** Lebih masuk akal dibanding narik fiber optik menembus 100 KM hutan.
* **Keamanan:** Karena jaringannya operator asing terbuka, kampus wajib pakai VPN terenkripsi (*site-to-site*) untuk menyambungkan lab terpencil ke *server* kampus pusat.

##### 26. Risiko Otomatisasi Jaringan
Kalau pakai Ansible (alat otomasi), kita bisa men-*setting* 50 *switch* dengan satu kali Enter biar konsisten. Tapi, dampak kesalahannya (*Blast Radius*) juga besar. Sekali mahasiswa/admin typo nulis `"VLAN 2"` jadi `"VLAN 22"`, 50 *switch* tersebut bisa *offline* berbarengan.

**Kontrol mitigasi:** Terapkan simulasi tes (*Dry Run*) dulu di lab virtual, buat skrip *Auto-Rollback* (kembali ke semula otomatis) kalau alat gagal di-*ping* selama 5 menit sesudah di-*update*.

---

#### Tugas Tambahan Eksplorasi

##### 1. Kabel UTP (Cat 1 sampai Cat 9)
Dari eksplorasi literatur, perkembangan kabel UTP (*Unshielded Twisted Pair*) adalah sebagai berikut:
* **Cat 1 & Cat 2:** Zaman dulu (tahun 1980an), dipakai untuk sistem telepon dan Token Ring (kecepatan maksimal cuma 1–4 Mbps).
* **Cat 3 & Cat 4:** Standar awal jaringan Ethernet 10Base-T (10 Mbps) sampai 16 Mbps.
* **Cat 5 / Cat 5e:** Era Fast Ethernet (100 Mbps) sampai Gigabit Ethernet (1 Gbps) pada jarak 100 meter. Cat 5e mengurangi interferensi (*crosstalk*).
* **Cat 6 / Cat 6a:** Mampu menghantarkan 10 Gbps. Cat 6 biasa sanggup 10 Gbps di jarak pendek (55m), sedangkan 6a bisa sampai jarak penuh (100m).
* **Cat 7 & Cat 7a:** Pakai pelindung logam ekstra ketat (STP) untuk 10 Gbps, frekuensi 600 MHz hingga 1000 MHz.
* **Cat 8:** Khusus Data Center, 25 Gbps sampai 40 Gbps di jarak pendek (30 meter) frekuensi 2000 MHz.
* **Cat 9:** (Teoritis) Diperdebatkan, belum jadi standar umum TIA/EIA, kabarnya ditujukan untuk dukungan di atas 100 Gbps dengan *shielding* yang super masif.

##### 2. Standar Wi-Fi (IEEE 802.11 a/b/g/n dsb)
Penamaan teknis Wi-Fi berevolusi menyesuaikan kecepatan dan frekuensi:
* **802.11b (Wi-Fi 1):** Frekuensi 2.4 GHz, kecepatan maks 11 Mbps (1999).
* **802.11a (Wi-Fi 2):** Frekuensi 5 GHz, kecepatan 54 Mbps.
* **802.11g (Wi-Fi 3):** Frekuensi 2.4 GHz, kecepatan 54 Mbps (2003).
* **802.11n (Wi-Fi 4):** Memperkenalkan antena MIMO. Pakai 2.4 GHz & 5 GHz, kecepatan hingga 600 Mbps.
* **802.11ac (Wi-Fi 5):** Bekerja eksklusif di 5 GHz, menembus gigabit (hingga 3,5 Gbps) pakai *beamforming*.
* **802.11ax (Wi-Fi 6 & 6E):** Makin efisien di tempat padat dengan OFDMA. Wi-Fi 6E membuka band baru di 6 GHz.
* **802.11be (Wi-Fi 7):** Generasi terbaru yang dirilis resmi, menjanjikan kecepatan teoritis di atas 40 Gbps.

##### 3. Timeline Sejarah Internet
* **1960-an — Riset Packet Switching:** Konsep komunikasi dipecah menjadi "paket-paket" kecil mulai diteliti oleh lembaga riset, mematahkan dominasi ide sirkuit telepon (*circuit switching*).
* **1969 — ARPANET Lahir:** Cikal bakal internet. Departemen Pertahanan AS menguji coba jaringan dengan 4 *node* komputer (universitas) pertama yang saling terhubung.
* **1983 — Adopsi TCP/IP:** Tanggal 1 Januari 1983 menjadi hari lahir internet modern, di mana semua mesin ARPANET diwajibkan beralih pakai protokol standar TCP/IP.
* **1984 — DNS Diperkenalkan:** Sistem penamaan hierarki (DNS) mulai digunakan. Orang tidak perlu lagi menghapal deret angka IP, cukup mengetik nama domain.
* **1989–1991 — World Wide Web (WWW):** Tim Berners-Lee di CERN menciptakan Web (HTTP dan HTML). Ini membuat internet jadi sangat ramah pengguna dengan tampilan antarmuka visual.
* **1990–2000an — Komersialisasi & Broadband:** Akses internet dilepas untuk bisnis publik. Sambungan *dial-up* beralih lambat laun menjadi Broadband ADSL dan koneksi nirkabel (Wi-Fi).
* **2010an – Sekarang — Era Modern (Awan, IoT, Edge):** Fokus internet bergeser pada latensi rendah, adopsi masif alamat IPv6, protokol ngebut HTTP/3 (QUIC), hingga satelit LEO.

##### 4. Menginterpretasikan Parameter Fast.com
Saat membuka `fast.com` milik Netflix, saya mencatat beberapa metrik utama yang muncul:
* **Kecepatan (Mbps):** Ini adalah *Throughput* pengunduhan (*Download*) rata-rata file berukuran besar dari *server* Netflix (*Open Connect*) ke laptop saya.
* **Latency - Unloaded:** Waktu *ping* murni (tanpa beban lalu lintas berarti di rute rumah kita).
* **Latency - Loaded:** Waktu *ping* ketika jaringan sedang disesaki unduhan (kemacetan). Kalau *loaded latency* loncat tajam dibanding *unloaded*, berarti *router* rumah mengalami masalah *Bufferbloat* (antrean di *buffer* kepenuhan).
* **Upload Speed:** Kecepatan *Throughput* dari perangkat saya mengirim balasan data kembali ke *server*.

---

### Kesimpulan
Jaringan komputer modern bekerja di atas arsitektur terdesentralisasi (*packet switching*) yang memisahkan fungsi perangkat otonom, media transmisi (kabel UTP, fiber optik, Wi-Fi, hingga satelit LEO), dan protokol standar terbuka seperti TCP/IP. Pemahaman terhadap metrik kinerja (*bandwidth*, *throughput*, *goodput*, komponen *nodal delay*, dan SLA *availability*), segmentasi logis (VLAN), prinsip keamanan *Zero Trust*, serta mekanisme *troubleshooting* sistematis sangat penting untuk merancang dan memelihara jaringan yang andal, cepat, dan aman.
