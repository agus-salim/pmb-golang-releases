# PMB MTsN 1 Sekadau (Rilis Binary)

Aplikasi **Penerimaan Murid Baru Madrasah (PMBM)** berbasis **Golang + Vue + TailwindCSS + PostgreSQL** dalam bentuk *single binary* untuk server Linux (`amd64`).

Repository ini berisi file rilis siap pakai (`pmb-server`), template `.env`, dan struktur folder `storage/`.

---

## Persyaratan Server
- OS Linux `x86_64` (`amd64`)
- PostgreSQL 14+ (disarankan 15/16)
- Nginx / Reverse Proxy dengan SSL (opsional, disarankan untuk domain produksi)

---

## Langkah Instalasi

### 1. Siapkan Folder & Unduh File Rilis
1. Unduh file binary **`pmb-server`** versi terbaru dari halaman [**Releases**](https://github.com/agus-salim/pmb-golang-releases/releases/latest).
2. Unduh file **`.env`** dan folder **`storage/`** dari repository ini, lalu letakkan sejajar dalam satu folder di server, misalnya `/var/www/pmb`:
   ```text
   /var/www/pmb/
   ├── pmb-server
   ├── .env
   └── storage/
       ├── logs/
       └── uploads/
           ├── submissions/
           └── tutorials/
   ```
3. Beri izin eksekusi pada binary:
   ```bash
   chmod +x /var/www/pmb/pmb-server
   ```

### 2. Buat Database PostgreSQL
Masuk ke PostgreSQL (`sudo -u postgres psql`) dan buat database beserta user-nya:
```sql
CREATE USER pmb_user WITH PASSWORD 'password_kuat_anda';
CREATE DATABASE pmb_db OWNER pmb_user;
GRANT ALL PRIVILEGES ON DATABASE pmb_db TO pmb_user;
\q
```

### 3. Konfigurasi File `.env`
Edit file `.env` sesuai database yang baru dibuat:
```env
APP_NAME="PMB MTsN 1 Sekadau"
APP_ENV=production
APP_PORT=8080
BASE_URL=

DB_HOST=localhost
DB_PORT=5432
DB_NAME=pmb_db
DB_USER=pmb_user
DB_PASS=password_kuat_anda
DB_SSLMODE=disable

SESSION_SECRET=ganti-dengan-teks-acak-minimal-32-karakter
SESSION_LIFETIME_SECONDS=14400
STORAGE_DIR=./storage
```
> **Catatan:** `BASE_URL` dapat dikosongkan agar aplikasi otomatis mengikuti domain yang mengaksesnya.

### 4. Jalankan Aplikasi
Uji jalankan langsung dari terminal:
```bash
cd /var/www/pmb
./pmb-server
```
Tabel database dan pengaturan awal akan dibuat otomatis saat aplikasi pertama kali berjalan. Aplikasi aktif di `http://localhost:8080`.

---

## Menjalankan di Latar Belakang (`systemd`)
Agar aplikasi tetap berjalan otomatis saat terminal ditutup atau server restart, buat file service `/etc/systemd/system/pmb.service`:
```ini
[Unit]
Description=PMB MTsN 1 Sekadau Server
After=network.target postgresql.service

[Service]
Type=simple
WorkingDirectory=/var/www/pmb
ExecStart=/var/www/pmb/pmb-server
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
```
Aktifkan dan jalankan service:
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now pmb
sudo systemctl status pmb
```

---

## Konfigurasi Reverse Proxy (Nginx)
Contoh blok `location` Nginx untuk meneruskan trafik domain ke port `8080`:
```nginx
location / {
    proxy_pass http://127.0.0.1:8080;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    client_max_body_size 25M;
}
```

---

## Login Admin & Pengaturan Awal
- Halaman depan: `https://domain-anda.sch.id/`
- Halaman login peserta: `https://domain-anda.sch.id/user/login`
- Halaman login admin: `https://domain-anda.sch.id/admin/login`
  - **Username default:** `admin`
  - **Password default:** `admin123`
  - *(Segera ganti password admin melalui menu **Profil Admin** atau **Pengaturan → Users** setelah login pertama).*

---

## Fitur Update Otomatis
Untuk memperbarui aplikasi ke versi terbaru di masa mendatang:
1. Masuk ke panel admin → **Peralatan → Cek Update**.
2. Klik **Cek Update Sekarang**.
3. Jika versi baru tersedia, klik **Unduh & Terapkan Update** — aplikasi akan mengunduh binary terbaru dari repository ini dan me-restart server secara otomatis.