# Hermes CLI Cheat Sheet

## 🟢 Setiap hari (aman, tidak menyentuh gateway)

| Perintah | Fungsi |
|---|---|
| `hermes -p coder` | Chat interaktif profile coder |
| `hermes -p default` | Chat interaktif profile default |
| `hermes -p coder chat -q "pertanyaan"` | One-shot chat (non-interaktif) |
| `hermes -p coder -m <model>` | Chat paksa model tertentu |
| `hermes -p coder --continue` | Lanjut sesi terakhir coder |
| `hermes -p coder --resume <SESSION_ID>` | Lanjut sesi spesifik |

---

## 🟡 Gateway — HATI-HATI (hanya dari shell di luar agent!)

| Perintah | Fungsi |
|---|---|
| `hermes -p coder gateway status` | Cek status (aman dibaca) |
| `hermes -p coder gateway list` | Daftar semua gateway |
| `hermes -p coder gateway logs` | Lihat log (jika ada subcommand) |
| `hermes -p coder gateway stop` | Stop gateway coder |
| `hermes -p coder gateway start` | Start gateway coder |
| `hermes -p coder gateway restart` | Restart hanya coder — TIDAK menyentuh default ⭐ |
| `hermes -p coder gateway install` | Install unit systemd coder |
| `hermes -p coder gateway run` | Jalankan di foreground (debug) |

> ⚠️ Jangan pernah `hermes gateway restart` polos. Selalu: `hermes -p default gateway restart` atau `hermes -p coder gateway restart`.

---

## 🟠 Konfigurasi per-profile (isolasi aman)

| Perintah | Fungsi |
|---|---|
| `hermes -p coder setup` | Setup wizard untuk coder saja |
| `hermes -p coder config set <key> <value>` | Ubah config coder |
| `hermes -p coder config show` | Lihat config coder |
| `hermes -p coder config path` | Tampilkan path config coder |
| `hermes -p coder model` | Pilih model coder |
| `hermes -p coder doctor` | Cek kesehatan coder |

---

## 🔴 Profil admin — sekali-sekali

| Perintah | Fungsi |
|---|---|
| `hermes -p coder profile list / show` | Lihat profil & lokasi |
| `hermes profile create <nama>` | Buat profil baru |
| `hermes -p coder skills list` | Skill milik coder |
| `hermes -p coder memories list` (jika ada) | Memory coder |
| `hermes -p coder sessions list` | Sesi-sesi coder |

---

## ⚡ Perintah yang TIDAK perlu `-p` (bukan per-profile)

| Perintah | Fungsi |
|---|---|
| `hermes dashboard` | Web admin (jalan dari root) |
| `hermes doctor` | Cek sistem global |
| `hermes update` | Update Hermes |
| `hermes version` | Versi |
| `hermes logs` | Lihat log (dari profile aktif) |

---

## 🚫 JANGAN PERNAH

1. ❌ `hermes gateway restart` polos → bisa nyambar profile lain (asal bug kemarin)
2. ❌ `hermes profile use <nama>` → menulis ulang `active_profile` → bikin gateway default kebajak
3. ❌ `systemctl --user restart hermes-gateway.service` dari dalam sesi agent (Hermes blokir, dan bisa matikan sesi ini)

---

## ✅ Verifikasi cepat tiap kali bingung

```bash
hermes -p coder config path     # harus: /home/ubuntu/.hermes/profiles/coder/config.yaml
hermes -p default config path   # harus: /home/ubuntu/.hermes/config.yaml
```
