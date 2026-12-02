## Instal Nginx

```bash
sudo apt install nginx -y
```

### Konfigurasi default fallback
```bash
sudo nano /etc/nginx/sites-available/default
```

```nginx
server {
    listen 80 default_server;
    listen [::]:80 default_server;
    listen 443 ssl http2 default_server;
    listen [::]:443 ssl http2 default_server;
    server_name _;

    ssl_reject_handshake on;
    return 444;
}
```

## Pasang Nginx dan SSL Let's Encrypt

```bash
sudo nano /etc/nginx/sites-available/<domain.name.com>
```

```nginx
server {
    listen 80;
    server_name <domain.name.com>;
    location / {
        proxy_pass http://127.0.0.1:<appport>;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/<domain.name.com> /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

### Cek DNS Propagate

```bash
dig domain.name.com +short
```

### Install Let's Encrypt

```bash
sudo apt install certbot python3-certbot-nginx -y
```

### Pasang Certificate SSL

```bash
sudo certbot --nginx -d domain.name.com
```
### Cek Certificates

```bash
sudo certbot certificates
```

## Pasang Nginx dan SSL Origin Cloudflare

Cloudflare Dashboard → SSL/TLS → Origin Server → Origin Certificate → Create Certificate.

```bash
sudo nano /etc/ssl/certs/cloudflare-origin.pem
sudo nano /etc/ssl/private/cloudflare-origin.key
sudo chmod 600 /etc/ssl/private/cloudflare-origin.key
```

```bash
sudo nano /etc/nginx/sites-available/<domain.name.com>
```

```nginx
server {
    listen 443 ssl http2;
    server_name <domain.name.com>;

    ssl_certificate     /etc/ssl/certs/cloudflare-origin.pem;
    ssl_certificate_key /etc/ssl/private/cloudflare-origin.key;

    location / {
        proxy_pass http://127.0.0.1:<appport>;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Real-IP $http_cf_connecting_ip;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/<domain.name.com> /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

# Pasang Cloudflare mTLS

Cloudflare Dashboard → SSL/TLS → Origin Server → Authenticated Origin Pulls - Zone Level

```bash
mkdir -p ~/cf-mtls && cd ~/cf-mtls

# 1. Buat Root CA (disimpan di Nginx untuk memverifikasi Cloudflare)
openssl genrsa -out cf-aop-ca.key 4096
openssl req -x509 -new -nodes -key cf-aop-ca.key -sha256 -days 3650 \
  -subj "/CN=OpenPage-Origin-Pull-CA" -out cf-aop-ca.pem

# 2. Buat Sertifikat Klien (diunggah ke Cloudflare)
openssl genrsa -out cf-aop-client.key 2048
openssl req -new -key cf-aop-client.key \
  -subj "/CN=openpage.my.id" -out cf-aop-client.csr
openssl x509 -req -in cf-aop-client.csr -CA cf-aop-ca.pem -CAkey cf-aop-ca.key \
  -CAcreateserial -out cf-aop-client.pem -days 3650 -sha256
```

Cloudlflare Zone Level
- Salin cf-aop-client.pem ke kolom Certificate
- Salin cf-aop-client.key ke kolom Private key

```bash
sudo cp ~/cf-mtls/cf-aop-ca.pem /etc/ssl/certs/cloudflare-aop.pem
sudo chmod 644 /etc/ssl/certs/cloudflare-aop.pem

# Hapus private key sementara dari server setelah selesai diunggah ke Cloudflare
rm -rf ~/cf-mtls

sudo tee /etc/nginx/snippets/cloudflare-mtls.conf > /dev/null << 'EOF'
ssl_client_certificate /etc/ssl/certs/cloudflare-aop.pem;
ssl_verify_client on;
EOF
```

Tambahkan ke Nginx dibawah ssl_certificate_key
```nginx
..... 
ssl_certificate_key /etc/ssl/private/cloudflare-origin.key;
include snippets/cloudflare-mtls.conf;
....
```
```bash
sudo nginx -t
sudo systemctl reload nginx
```
