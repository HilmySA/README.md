# DNS Record

| Record | Keterangan                                                                     |
| ------ | ------------------------------------------------------------------------------ |
| A      | Memetakan nama domain ke alamat IPv4                                           |
| AAAA   | Memetakan nama domain ke alamat IPv6                                           |
| CNAME  | Mengalihkan domain ke domain lain                                              |
| PTR    | Mengonversi alamat IPv4 atau IPv6 ke nama domain                               |
| NS     | Menyediakan daftar server nama otoritatif yang bertanggung jawab atas domain    |
| MX     | Menyediakan nama domain server email yang menerima email atas nama suatu domain |
| SOA    | Memberikan detail penting tentang zona DNS; diperlukan untuk setiap zona DNS   |
| TXT    | Menyediakan segala jenis informasi deskriptif dalam format teks               |

# Tulis DNS Record di Provider Domain

| Type | Name | Value                    |
| ---- | ---- | ------------------------- |
| A    | api  | <Alamat IP>   |

# Alur jaringan

| Device | DNS Resolver | IP:Port Local | IP:Port Public (Router NAT) | IP Public Server (Nginx) | Nginx Client (`proxy_pass`) | Upstream (Internal Port) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Process** | *Lookup `A`/`CNAME` Record (Port 53 / DoH)* | *OS pinjamkan Ephemeral Port* | *Translasi IP Privat → Publik (NAT Table)* | *Reverse Proxy, SSL/TLS Termination, baca `Host` & path* | *Koneksi TCP baru, Proxy Headers (`X-Forwarded-*`), Buffering & Timeout (`504`), Load Balancing, Protocol Upgrade (WS)* | *Proses aplikasi (Frontend/Backend), `502 Bad Gateway` jika mati* |
| **HP** | `google.com` → `142.250.4.100` | `192.168.1.6:50000` | `203.0.113.10:40002` | `142.250.4.100:443` (Server Google) | *Internal Google* | *Internal Google* |
| **Laptop (Tab 1)** | `google.com` → `142.250.4.100` | `192.168.1.5:50000` | `203.0.113.10:40001` | `142.250.4.100:443` (Server Google) | *Internal Google* | *Internal Google* |
| **Laptop (Tab 2 - Halaman)** | `exampleweb.com` → `103.10.20.30` | `192.168.1.5:50001` | `203.0.113.10:40003` | `103.10.20.30:443` (Nginx, path `/`) | `127.0.0.1:48120` | **`127.0.0.1:3000`** *(Frontend)* |
| **Laptop (Tab 2 - API)** | *(cache: `103.10.20.30`)* | `192.168.1.5:50002` | `203.0.113.10:40004` | `103.10.20.30:443` (Nginx, path `/api`) | `127.0.0.1:48121` | **`127.0.0.1:8080` / `8081`** *(Backend)* |
| **Laptop (Tab 2 - Realtime)** | *(cache: `103.10.20.30`)* | `192.168.1.5:50003` | `203.0.113.10:40005` | `103.10.20.30:443` (Nginx, path `/ws`) | `127.0.0.1:48122` *(WS Upgrade)* | **`127.0.0.1:8080`** *(WS Server)* |
