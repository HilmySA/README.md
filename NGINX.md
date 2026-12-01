## Pasang Nginx untuk Domain

```bash
sudo apt install nginx -y
sudo nano /etc/nginx/sites-available/<domain.name.com>
```

```nginx
server {
    listen 80;
    server_name <domain.name.com>;
    location / {
        proxy_pass http://localhost:<appport>;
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

## Install Let's Encrypt

```bash
sudo apt install certbot python3-certbot-nginx -y
```

## Pasang Certificate SSL

```bash
sudo certbot --nginx -d domain.name.com
```
## Cek Certificates

```bash
sudo certbot certificates
```
