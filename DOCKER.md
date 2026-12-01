## Port

```yaml
ports:
  - "127.0.0.1:3001:3000"
```

- Format: `host os : container docker-internal`
- Gunakan `127.0.0.1` agar hanya menerima akses dari lokal (tidak terekspos ke publik, karena Docker mem-bypass UFW).

## Security Options

```yaml
security_opt:
  - no-new-privileges:true
```

- Mencegah proses di dalam container mendapatkan hak akses tambahan (eskalasi privilege).

## Resource Limits (CPU & RAM)

```yaml
deploy:
  resources:
    limits:
      cpus: "1.0"
      memory: 512M
```

- Mencegah satu container menghabiskan seluruh resource server jika terjadi *memory leak* atau lonjakan traffic.

## Image & Non-Root User (`Dockerfile`)

```dockerfile
FROM node:22-alpine
# ... proses build & copy ...
USER node
CMD ["node", "server.js"]
```

- Gunakan varian `-alpine` / `-slim` dan kunci versi image (hindari tag `:latest`).
- Jalankan aplikasi dengan `USER node` agar container tidak berjalan sebagai `root`.

## Environment & Firewall (OS)

- **`.dockerignore`:** Masukkan `.env` agar kredensial tidak ikut masuk ke layer image saat `docker build`.
- **Permission `.env`:** Jalankan `chmod 600 .env` di server agar hanya user pemilik yang bisa membacanya.
- **UFW:** Pastikan hanya port `22/tcp`, `80/tcp`, dan `443/tcp` yang dibuka (`sudo ufw status verbose`).
