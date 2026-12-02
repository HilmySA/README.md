# Ceklist
- **Cloudflare DNS Proxy:** Sembunyikan IP asli server dan paksa HTTPS di edge.
- **Cloudflare Origin CA:** Pasang certificate ssl 443 dan mode full strict (Let's Encrypt perlu 80).
- **Cloudflare mTLS:** Blokir koneksi dari akun cloudflare lain
- **AWS Lightsail Firewall:** Allow port 443 dan 22 only.
- **AWS Lightsail Firewall:** IP whitelist untuk CIDR Cloudflare di port 443.
- **Host Firewall (ufw):** Allow port 443 dan 22 only.
- **Host Firewall (ufw):** IP whitelist untuk CIDR Cloudflare di port 443.
- **Nginx default_server:** Tolak TLS dan putus koneksi (444) domain asing.
- **Docker Loopback Binding:** Ikat port container ke 127.0.0.1 hanya menerima dari Nginx.
- **Docker Bridge Network Isolation:** Isolasi PostgreSQL di jaringan internal Docker tanpa ekspos port host.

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


# Alur DNS Resolver

- **User:** ketik `exampleweb.com` di browser
- **Browser & OS:** cek cache DNS lokal dan file `hosts` (jika ada, langsung pakai IP-nya)
- **OS:** jika cache kosong, kirim query DNS via UDP port 53 (atau DoH TCP port 443) melewati Router NAT ke DNS Resolver (ISP / `1.1.1.1` / `8.8.8.8`)
- **DNS Resolver:** cek cache internal (jika ada, langsung balas IP ke browser)
- **DNS Resolver:** jika cache kosong, tanya ke Root Nameserver `a.root-servers.net` di mana letak server `.com`
- **Root Nameserver:** balas memberi alamat TLD Nameserver `.com` `a.gtld-servers.net`
- **DNS Resolver:** tanya ke TLD Nameserver `.com` siapa pengelola domain `exampleweb.com`
- **TLD Nameserver:** balas memberi alamat DNS provider `ns1.cloudflare.com`
- **DNS Resolver:** tanya catatan `A` / `CNAME` record milik `exampleweb.com` ke DNS Provider
- **DNS Provider:** balas memberi IP Publik server (`103.10.20.30`) beserta durasi TTL
- **DNS Resolver:** simpan IP di cache sesuai TTL, lalu kirim IP `103.10.20.30` balik ke browser
- **Resolusi DNS Selesai - Browser mendapat IP `103.10.20.30` dan siap lanjut ke TCP 3-Way Handshake**


# Alur HTTPS TLS Handshake

- **Browser:** dapat IP server
- **Browser:** TCP 3-Way Handshake ke IP server port 443
- **Browser:** kirim Client Hello + SNI nama domain
- **Nginx server:** kirim SSL Certificate (domain, Public Key, CA)
- **Browser:** verifikasi CA & generate Session Key, lalu kunci pakai Public Key Nginx
- **Nginx server:** buka kunci pakai Private Key, sekarang keduanya punya Session Key yang sama
- **TLS Handshake Selesai - Koneksi HTTPS Terenkripsi Dimulai**
- **Browser:** kirim Request HTTP terenkripsi (pakai Session Key)
- **Nginx server:** dekripsi data / TLS Termination
- **Nginx server:** `proxy_pass` ke Upstream dalam bentuk HTTP biasa

# UFW Command

### Allow All HTTP,HTTPS,SSH
```bash
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
```

### Cek Status
```bash
sudo ufw status
sudo ufw status verbose
```

### Delete Allow
```bash
sudo ufw delete allow 80/tcp
```
### Allow IP
```bash
sudo ufw allow proto tcp from <IP> to any port 443 comment '<.......>'
```

### Allow IP Cloudflare
```bash
for ip in $(curl -s https://www.cloudflare.com/ips-v4); do
  sudo ufw allow proto tcp from "$ip" to any port 443 comment 'Cloudflare IPv4'
done
```
