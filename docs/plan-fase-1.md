# Plan Fase 1 — Admin Panel Windows untuk Multi-PHP per Path

Status: **TERKUNCI** oleh max, 2026-10-23 22:16 WIB ("Oke, kunci fase 1. Mulai buat plan")
Sifat: dokumen rencana kerja Fase 1. Keputusan di Bagian 1 sudah final; yang berubah selama pengerjaan dicatat di Bagian 13 (log perubahan).

---

## 1. Keputusan Terkunci

| # | Keputusan | Isi |
|---|-----------|-----|
| D1 | Target | Pemakaian internal perusahaan saja. Bukan produk jualan, bukan public hosting. |
| D2 | Engine | **Satu instance Apache** (`httpd`). Bukan Nginx, bukan banyak Apache. |
| D3 | Routing | Berbasis **path**: `IP/nama-proyek` dalam satu port (80). Tanpa domain/DNS internal, tanpa beda port per aplikasi. URL aplikasi yang berjalan sekarang **tidak berubah**. |
| D4 | Multi-PHP | Via **`mod_fcgid`** (PHP = `php-cgi.exe` per versi). `mod_php` **dimatikan total** — syarat mutlak multi-PHP. Build PHP yang dipakai: **NTS** (Non-Thread-Safe). |
| D5 | Laravel | Path proyek dipetakan dengan `Alias` langsung ke folder `public` proyek. `/public` hilang dari URL; root proyek (`.env`, `vendor/`) tidak terekspos web. Folder proyek tidak pindah. |
| D6 | Stack panel | **Go**, satu binary `panel.exe`, dua mode: `serve` (Windows Service) dan mode CLI (subcommand). Tanpa runtime tambahan di server. |
| D7 | UI panel | Web UI jalan dari service panel sendiri, di port sendiri (bukan numpang Apache yang diurus), frontend ter-embed di binary. Gaya: template server-rendered + htmx (tanpa SPA). **Direvisi 2026-10-24 (keputusan max): wadah UI adalah aplikasi DESKTOP** — jendela WebView2 yang dibuka langsung dari exe (`panel app`, atau double-click tanpa perintah), bukan tab browser. Halaman, API, dan server in-process-nya tidak berubah; mode `serve` tetap headless untuk Windows Service. |
| D8 | CLI manager | Panel mengelola proses CLI per proyek (queue worker, scheduler, perintah artisan) memakai `php.exe` **versi milik proyek itu**, dari folder root proyek. Supervisor bawaan panel — pengganti NSSM & Task Scheduler. |
| D9 | Penyimpanan panel | Registry = **file JSON** di folder panel. Semua file hasil generate panel (config Apache, override, log, backup) hidup di **folder panel sendiri, di luar folder proyek**. Folder proyek tetap murni (siap git di Fase 2). |
| D10 | Git | **Fase 2.** Fase 1 hanya menyiapkan slot datanya (`repo_url`, `branch`, post-deploy) di registry. |
| D11 | Autentikasi | **Hybrid, diputuskan max 2026-10-24 malam:** login akun lokal panel (satu admin, break-glass) **ditambah** login Active Directory via LDAPS + cek grup IT. Halaman login punya toggle dua metode. Audit memakai identitas per orang (lihat F6). |

## 2. Di Luar Scope Fase 1 (Eksplisit)

- Nginx, multi-server / multi-mesin, multi-tenant, reseller, billing, paket hosting.
- DNS server, mail server, FTP server.
- Git server & deploy berbasis git (Fase 2a deploy, Fase 2b git server/Gitea).
- SSL/HTTPS publik (Let's Encrypt butuh domain). HTTPS internal = kandidat fase lanjut.
- Database manager penuh (phpMyAdmin-like), file manager web.
- Manajemen user OS / Windows ACL per proyek.
- Installer grafis — Fase 1 cukup ZIP + perintah service install dari CLI panel.

## 3. Prasyarat & Asumsi Server

- Windows dengan hak Administrator untuk: install/uninstall Windows Service, restart service Apache, menulis ke folder instalasi Apache & folder panel.
- Apache: mode adopsi instalasi XAMPP yang sudah berjalan **atau** Apache standalone (Apache Lounge), diputuskan per server pilot (Bagian 11). Dua-duanya diperlakukan sama oleh panel setelah adopsi: satu `httpd`, satu service, satu file `httpd.conf` yang menunjuk Include ke folder generate panel.
- Modul `mod_fcgid` tersedia dan cocok dengan build Apache (arsitektur x64 & VC runtime yang sama). Panel harus membundel/memvalidasi modul ini (cek di `doctor`).
- Binary PHP per versi dari arsip ZIP `windows.php.net`, build **NTS x64**, disimpan per versi oleh panel (impor dari file ZIP/folder lokal — server LAN tidak diasumsikan punya internet).
- Extension per versi (mis. `sqlsrv`/`pdo_sqlsrv`, `pdo_mysql`, `mbstring`, `openssl`, dsb.) harus cocok versi PHP + NTS + x64; panel memvalidasi lewat `php.exe -m` tiap versi ditambahkan.
- Port panel (default direncanakan 8888, dapat diganti) dibuka hanya untuk LAN dan tidak bentrok dengan aplikasi lain — dicek saat instalasi.

## 4. Arsitektur

### 4.1 Komponen

```
panel.exe
├─ mode serve  → Windows Service
│   ├─ Core
│   │   ├─ Registry        : baca/tulis registry proyek & versi PHP (JSON, atomic write)
│   │   ├─ ConfigGen       : generate config Apache per proyek dari template (golden-tested)
│   │   ├─ ApacheManager   : backup → httpd -t → restart service → health check → rollback bila gagal
│   │   ├─ PhpManager      : daftar versi PHP, validasi binary & extension, generate php.ini
│   │   ├─ Supervisor      : jaga proses CLI per proyek (start/stop/auto-restart/backoff, log per proses)
│   │   ├─ Scheduler       : ticker 1 menit → schedule:run untuk proyek Laravel yang mengaktifkannya
│   │   └─ LogService      : tail log Apache, log Laravel (storage/logs), log proses supervisor
│   ├─ HTTP API (JSON)     : satu-satunya jalan UI & CLI mengubah state (satu otak, dua muka)
│   └─ Web UI (embed)      : template + htmx, status realtime sederhana (polling/SSE)
└─ mode CLI → subcommand yang memanggil API yang sama
    (service, project, php, apache, process, doctor)
```

Catatan presisi: proses `php-cgi` untuk request web di-spawn dan dijaga oleh **`mod_fcgid` di dalam Apache**, bukan oleh Supervisor panel. Panel mengatur *konfigurasinya* (wrapper per folder, batas proses, timeout). Supervisor panel hanya mengurus proses CLI (queue/scheduler/perintah).

### 4.2 Layout folder panel (di luar folder proyek)

```
C:\panel\
├─ panel.exe
├─ data\
│  ├─ registry.json            # proyek + versi PHP + setting global
│  └─ admin.json               # kredensial admin panel (hash bcrypt)
├─ generated\apache\           # *.conf per proyek, di-Include oleh httpd.conf (1 baris)
├─ php\<versi>\                # binary PHP per versi (php-cgi.exe, php.exe, php.ini hasil generate)
├─ projects\<nama>\            # per proyek: override php.ini (.user.ini), log supervisor
├─ backups\<timestamp>\        # snapshot registry + generated conf sebelum tiap apply
└─ logs\                       # log panel & log proses
```

Satu-satunya jejak panel di instalasi Apache: blok `LoadModule fcgid_module` + satu baris `Include` ke `generated\apache\*.conf` + penonaktifan `php_module`. Selebihnya milik panel dan dapat dicabut bersih.

### 4.3 Model data registry (sketsa)

```jsonc
{
  "settings": {
    "apache_home": "C:/xampp/apache",       // atau path standalone
    "apache_service": "apache-spanel",
    "document_root": "C:/xampp/htdocs",
    "panel_port": 8888
  },
  "php_versions": [
    { "version": "8.2", "path": "C:/panel/php/8.2", "ini": "C:/panel/php/8.2/php.ini" },
    { "version": "7.4", "path": "C:/panel/php/7.4", "ini": "C:/panel/php/7.4/php.ini" }
  ],
  "projects": [
    {
      "name": "wh_system",
      "url_path": "/wh_system",
      "fs_path": "C:/xampp/htdocs/wh_system",
      "type": "laravel",            // laravel | php-native | static
      "public_subdir": "public",    // laravel: "public", native: "", static: "dist" dsb.
      "php_version": "8.2",
      "enabled": true,
      "cli_processes": [
        { "name": "queue", "command": "artisan queue:work", "autostart": true, "restart": "on-failure" },
        { "name": "scheduler", "kind": "schedule:run", "autostart": true }
      ],
      "repo_url": "", "branch": "", "post_deploy": [],   // slot Fase 2
      "created_at": "...", "updated_at": "..."
    }
  ]
}
```

Aturan validasi registry: `url_path` unik & diawali `/`; `fs_path` harus ada; `php_version` harus terdaftar; nama proyek unik dan aman untuk nama file config.

## 5. Fitur Fase 1

**F1 — Adopsi & discovery.** Deteksi instalasi Apache (path, versi `httpd -v`, nama & status service). Scan `document_root`: daftar folder calon proyek, deteksi tipe (ada `artisan` → Laravel; ada `index.php` → php-native; selain itu static), dan **peringatan migrasi**: `.htaccess` berisi `php_value`/`php_flag` (direktif `mod_php` — jadi error 500 di bawah fcgid, harus dipindah ke `php.ini`/`.user.ini`).

**F2 — PHP Version Manager.** Tambah versi dari ZIP/folder lokal → ekstrak ke `php\<versi>\` → validasi (`php-cgi.exe` ada, `php.exe -v` cocok, build NTS) → generate `php.ini` dari template production (OPcache aktif, `session.save_path` & `sys_temp_dir` per versi, daftar extension yang bisa dipilih) → tampilkan hasil `php -m`. Hapus versi ditolak bila masih dipakai proyek.

**F3 — Project Manager.** CRUD proyek sesuai model data. Ganti versi PHP = satu aksi atomik (Bagian 6). Preview config hasil generate (diff terhadap yang aktif) sebelum apply. Health check HTTP ke `127.0.0.1<url_path>` setelah restart Apache; status per proyek tampil di dashboard.

**F4 — Penghilang `/public`.** Untuk tipe Laravel, ConfigGen memetakan `Alias "<url_path>" "<fs_path>/public"` + `<Directory>` untuk folder `public` itu (handler fcgid + wrapper versi PHP proyek + `AllowOverride All`). Panel memeriksa `APP_URL` di `.env` proyek dan memberi peringatan bila tidak sama dengan `http://<IP><url_path>` (tanpa `/public`).

**F5 — CLI Manager / Supervisor.** Definisi proses per proyek (template Laravel: queue & scheduler). Start/stop/restart per proses, autostart saat panel start, auto-restart dengan backoff saat crash, batas percobaan, log stdout/stderr per proses ke `projects\<nama>\`. Runner perintah sekali jalan (artisan/composer) dengan output tertangkap — memakai `php.exe` versi proyek, cwd folder root proyek. Semua eksekusi tercatat di log panel.

**F6 — Service & autentikasi panel.** `panel.exe service install|uninstall|start|stop`. Panel hanya untuk admin, dengan DUA metode login (hybrid, keputusan max 2026-10-24 malam — menggantikan asumsi M5 awal yang hanya satu akun admin):
- **Akun panel (lokal, break-glass).** Satu akun `admin`, password hanya sebagai hash bcrypt di `data/admin.json`, dibuat/diubah hanya dari konsol lokal server (`panel admin set-password`). Metode ini tetap jalan saat AD down — itulah gunanya: panel tidak boleh terkunci total gara-gara DC mati. Akun ini dipakai seperlunya (darurat & setup awal), bukan untuk kerja harian 8 orang IT.
- **Akun AD (kantor, metode utama harian).** Username + password Active Directory, diverifikasi panel lewat **LDAPS** (port 636, atau StartTLS) ke domain controller — password AD **tidak pernah** disimpan di panel (tidak sebagai hash, tidak di log, tidak di file mana pun). Alur: bind LDAP sebagai user dengan UPN (`username@ad_domain`) → cari entry user di `ad_base_dn` → baca `memberOf` → lolos hanya bila anggota grup IT (`ad_group_dn`, termasuk grup bersarang via `LDAP_MATCHING_RULE_IN_CHAIN`). Bila grup tidak dikonfigurasi, login AD ditolak (fail-closed) — bukan dibiarkan lolos untuk semua akun AD. Pesan gagal dibuat generik ("username/password salah atau bukan anggota grup IT") supaya tidak membocorkan mana yang salah.
- **Halaman login punya toggle** dua metode: "Akun panel" (hanya password, seperti M5 awal) dan "Akun AD" (username + password). Toggle AD hanya aktif bila `ad_enabled` di `panel.json`; bila AD belum dikonfigurasi, pilihannya menampilkan petunjuk konfigurasi, bukan form mati.
- **Sesi & audit memakai identitas per orang.** Token sesi tetap cookie HttpOnly seperti M5, tapi DUA hal berubah: (1) sesi kini membawa actor: login lokal → `local:admin`, login AD → `ad:<sAMAccountName>`; (2) masa berlaku sesi menjadi **10 menit inactivity, sliding** (keputusan max 2026-10-24 malam, menggantikan TTL tetap 12 jam di M5 — berlaku untuk login lokal maupun AD): setiap request terautentikasi ke API (termasuk bacaan) me-reset timer idle ke 10 menit, dan server menerbitkan ulang cookie dengan MaxAge 600 di tiap respons terautentikasi supaya browser dan server sepakat. Selama user masih mengklik menu yang memanggil API, sesi tidak akan putus tiba-tiba; baru sesudah 10 menit tanpa request apa pun, request berikutnya dijawab 401 dan UI kembali menampilkan form login (CLI menampilkan petunjuk `panel login`). Tidak ada batas umur absolut sesi di M5-AD — pemakaian aktif boleh berlanjut tanpa batas; re-autentikasi paksa berkala (mis. tiap 8 jam) adalah opsi hardening lanjutan, bukan bagian M5-AD. Audit log mencatat actor itu untuk setiap aksi ubah-state, plus IP sumber request (dari RemoteAddr; CLI lokal tercatat `console`). Dengan ini "siapa yang mengubah" terjawab untuk kerja harian — yang TIDAK dijawab M5-AD (dicatat jujur, bukan dijanjikan): isi before→after tiap perubahan, pencatatan GET, dan salinan audit ke tempat terpisah agar tidak bisa diedit admin yang sama (kandidat hardening M6).
- **CLI ikut dua metode.** `panel login` default = akun lokal; `panel login --ad [--username <user>]` = login AD (username ditanya bila tidak diberi flag). Token sesi yang disimpan sama; perintah state sesudahnya tidak peduli lewat metode apa loginnya — audit tetap menyebut actor yang benar.
- **Keamanan transport.** LDAP polos (389 tanpa TLS) **ditolak** kecuali flag eksplisit `ad_allow_insecure_ldap=true` yang hanya untuk uji dan membuat panel menulis warning keras di log tiap start. Bila DC memakai sertifikat dari CA internal, jalurnya `ad_ca_file` (file PEM) — bila kosong, pakai system roots.
- **Konfigurasi AD hanya dari `panel.json`** (tidak ada file/env terpisah, tidak ada service account, tidak ada Group Policy): `ad_enabled` (default false), `ad_server` (mis. `ldaps://dc.kantor.local:636`), `ad_domain` (suffix UPN), `ad_base_dn`, `ad_group_dn`, `ad_ca_file` (opsional), `ad_allow_insecure_ldap` (default false). Perubahan konfigurasi AD berlaku sesudah panel di-restart (konfigurasi dibaca saat start, bukan di-reload per request).
- **Server panel TIDAK perlu join domain** (keputusan/konfirmasi max 2026-10-24 malam: server tidak join domain, tapi satu LAN dengan DC sehingga koneksi langsung bisa). LDAP/LDAPS adalah protokol jaringan biasa: panel cukup bisa mencapai DC lewat LAN dan melakukan bind sebagai user — tidak butuh machine account, trust, maupun keanggotaan domain. Syarat praktisnya: (1) `ad_server` memakai FQDN DC (bukan IP mentah) supaya validasi sertifikat LDAPS cocok — jadi DNS internal harus me-resolve FQDN itu dari server panel; (2) sertifikat DC harus dipercaya panel — dari system roots, atau lewat `ad_ca_file` bila DC memakai CA internal; (3) port LDAPS (636) terbuka dari server panel ke DC di firewall LAN. Username yang diketik boleh `sAMAccountName` (panel membentuk UPN `username@ad_domain`) atau UPN lengkap (dipakai apa adanya).
- **Dependensi & testability.** Klien LDAP Go (mis. `go-ldap/ldap/v3`, pure Go, tanpa CGO — cross-compile tidak berubah) di balik interface Authenticator (aturan 10.1), sehingga unit test memakai direktori palsu. Bukti nyata melawan DC sungguhan hanya lewat smoke Windows (VM Muse tidak punya DC) — dicatat di 10.4, bukan diklaim hijau dari unit test.
- Rekomendasi operasional tetap: firewall port panel khusus LAN. Kerberos / Windows Integrated Auth (SSO) **bukan** langkah pertama — konfigurasinya (SPN, WebView, CLI) lebih ribet untuk tim 8 orang daripada manfaatnya; dipertimbangkan lagi bila login tanpa password terbukti dibutuhkan.

**F7 — Tool CLI.** Subcommand setara API: `service …`, `project list|add|set-php|enable|disable`, `php list|add`, `apache test|restart|status`, `process list|start|stop`, dan `doctor` — diagnostik satu perintah: keberadaan & arsitektur `mod_fcgid`, `httpd -t`, konflik port panel, akses tulis folder proyek (`storage/` Laravel), versi PHP yang terdaftar valid.

**F8 — Dashboard UI.** Ringkasan: status Apache, jumlah proyek aktif, versi PHP, proses CLI yang jalan. Tabel proyek: path URL, tipe, versi PHP, status HTTP, aksi (ganti PHP, proses, log). Detail proyek: preview/diff config, daftar proses + log tail, log error Apache & log Laravel, peringatan `APP_URL` & `php_value`. Alur ubah config selalu: edit → preview diff → apply.

**F9 — Backup & rollback.** Tiap apply: snapshot `registry.json` + seluruh `generated\apache\` ke `backups\<timestamp>\` (retensi 20). Restore satu klik / satu perintah CLI. Rollback otomatis bila `httpd -t` gagal atau health check proyek yang diubah gagal setelah restart.

## 6. Alur Kunci

**Ganti versi PHP sebuah proyek:**
1. Admin pilih versi baru (UI/CLI) → API validasi versi terdaftar & proyek ada.
2. ConfigGen menulis conf proyek ke file sementara; ApacheManager membuat snapshot backup.
3. `httpd -t` pada konfigurasi kandidat. Gagal → batal, config aktif tidak disentuh, error ditampilkan utuh.
4. Terapkan conf, restart service Apache, health check `url_path` proyek.
5. Health check gagal → kembalikan snapshot, restart lagi, tandai operasi GAGAL dengan log. Sukses → commit registry, tampilkan ringkasan.

**Menambah proyek baru:** isi form → validasi path & keunikan `url_path` → (khusus Laravel) cek `public/` ada → generate conf → alur apply yang sama (langkah 2–5) → proyek tampil di dashboard dengan status hasil health check.

**Panel start (boot server):** service mulai → baca registry → Supervisor menyalakan proses CLI ber-`autostart` → Scheduler mulai ticker. Panel **tidak** menyalakan Apache; Apache service milik Windows sendiri — panel hanya memantau statusnya.

## 7. Tahapan Implementasi

Estimasi bersifat kasar (kerja paruh waktu, berpasangan dengan Muse) dan ditandai sebagai estimasi, bukan janji.
Setiap milestone mencakup automated test untuk fitur yang dibangunnya (Bagian 10) — milestone belum selesai sebelum test-nya hijau di CI.

### M0 — Spike validasi (gerbang go/no-go) · estimasi 1 akhir pekan
Tanpa menulis panel. Manual di mesin uji: satu Apache + `mod_fcgid` + dua versi PHP NTS + dua folder dummy berisi `phpinfo()` di path berbeda + satu proyek Laravel dummy.
Kriteria lolos (semua wajib):
- Dua `phpinfo()` menampilkan **versi PHP berbeda** dari satu Apache, satu port.
- Laravel dummy dapat diakses di `IP/<nama>` **tanpa** `/public`; `.env`-nya tidak dapat diakses via web (404).
- Queue worker dummy jalan memakai `php.exe` versi proyek dari terminal.
- Modul `mod_fcgid` yang cocok dengan Apache uji ditemukan & tercatat sumber + versinya.
Gagal di sini = berhenti dan evaluasi ulang desain sebelum menulis kode panel.

### M1 — Skeleton Go · estimasi 1 akhir pekan
Repo Go, struktur paket mengikuti komponen Bagian 4.1 (SOLID: core tidak tahu HTTP; API & CLI klien tipis). `panel.exe` bisa: jalan sebagai console & sebagai Windows Service, menyajikan UI kosong ter-embed di port panel, subcommand CLI kerangka (`--help`, `doctor` versi awal: cek path Apache & `httpd -v`). Logging terstruktur ke file. Kriteria: service ter-install, start saat boot (uji restart mesin uji), stop bersih.

### M2 — Registry + ConfigGen + pipa apply · estimasi 1–2 akhir pekan
Registry JSON (atomic write + validasi), template config Apache per tipe proyek, unit test golden-file untuk hasil generate, ApacheManager lengkap (backup → `httpd -t` → restart → health check → rollback). Kriteria: ganti versi PHP proyek dummy lewat **CLI** berjalan end-to-end termasuk skenario gagal yang ter-rollback otomatis.

### M3 — PHP Manager + Project CRUD (API + UI) · estimasi 1–2 akhir pekan
F2, F3, F4, F8 versi pertama: dashboard, tabel proyek, form tambah/edit, preview diff, peringatan `APP_URL` & scanner `php_value`. Kriteria: seluruh demo M0 dapat diulang murni dari UI tanpa menyentuh file config manual.

### M4 — Supervisor & Scheduler · estimasi 1 akhir pekan
F5 lengkap: definisi proses per proyek, lifecycle + backoff, log per proses, runner perintah sekali jalan, ticker scheduler. Kriteria: matikan paksa proses queue dummy → panel menyalakan ulang & mencatatnya; `schedule:run` tereksekusi tiap menit untuk proyek yang mengaktifkannya.

### M5 — CLI parity + doctor + auth · estimasi 1 akhir pekan
F6 & F7 lengkap: login admin, audit log aksi, seluruh subcommand setara fitur UI, `doctor` menyeluruh. Kriteria: skenario darurat — Apache dihentikan dari luar panel → dari CLI: `panel apache status`, `panel doctor`, `panel apache restart` memulihkan layanan tanpa membuka UI.

**M5-AD — Lanjutan M5 (auth AD) · dirilis sebagai v0.6.1-m5, diputuskan max 2026-10-24 malam** (sebelumnya masih pending antara AD vs akun lokal per orang; yang dipilih: keduanya — akun lokal tetap sebagai break-glass, AD sebagai metode harian). Lingkup: F6 hybrid di atas (toggle login UI, login AD via LDAPS + grup IT, actor per orang di audit + IP sumber, `panel login --ad`), konfigurasi AD di `panel.json`, dan seksi smoke AD di `docs/m5-smoke-test.md`. Prasyarat implementasi: implementasi PERTAMA memakai AD dummy (keputusan max 2026-10-24 malam) — domain `siws.local`, grup `IS` (DN placeholder `CN=IS,DC=siws,DC=local`), server `dummy` — sehingga seluruh alur bisa dibuktikan tanpa DC. Sebelum produksi, data AD asli tetap dibutuhkan: FQDN DC, base DN asli, DN grup IT asli (cek di ADUC), dan asal sertifikat DC (CA internal → perlu `ad_ca_file`, atau system roots). Server panel dipastikan TIDAK join domain — implementasi mengasumsikan klien LDAP non-domain lewat LAN (lihat F6). Kriteria: (1) login AD akun anggota grup IT berhasil & audit menyebut `ad:<username>`; (2) login AD akun non-anggota grup ditolak; (3) saat DC tidak terjangkau, login AD gagal dengan pesan jelas DAN login lokal tetap jalan (break-glass terbukti); (4) toggle dua metode tampil benar di UI dan `panel login --ad` jalan dari CLI; (5) tidak ada password AD yang tersimpan di disk/log panel (diperiksa manual). Kriteria tambahan (sesi): (6) sesudah login, diam 10 menit tanpa request → request berikutnya 401 + UI menampilkan form login; (7) request berulang di dalam jendela 10 menit (klik menu yang memanggil API) → sesi tetap hidup tanpa logout tiba-tiba, dibuktikan dengan rangkaian request berselang <10 menit yang semuanya 200. M5 inti (v0.6.0-m5) sudah ter-push sebelum M5-AD; M5-AD belum diimplementasi saat plan ini diperbarui.

### M6 — Pilot & hardening · estimasi 1–2 akhir pekan + masa observasi
Checklist migrasi per proyek nyata (Bagian 8). Pilot pada **satu proyek nyata paling tidak kritis** di server target, berdampingan dengan XAMPP lama. Observasi minimal 1 minggu kerja sebelum proyek kedua dipindah. Runbook instalasi & troubleshooting ditulis dari pengalaman pilot. Fase 1 dinyatakan selesai bila memenuhi Bagian 12.

**Total estimasi: ± 6–9 akhir pekan paruh waktu sampai pilot stabil.**

## 8. Strategi Migrasi dari XAMPP (Mode Adopsi)

1. Backup penuh folder XAMPP + export config asli (`httpd.conf`, `httpd-xampp.conf`) — ini jalur pulang.
2. Pasang `mod_fcgid`; daftarkan **satu versi PHP default** = versi PHP XAMPP yang sekarang — proyek yang belum dipindah berperilaku sama seperti sebelumnya (hanya handler-nya berubah dari `mod_php` ke fcgid).
3. Nonaktifkan `php_module`; arahkan Include ke folder generate panel; `httpd -t`; restart pada jendela perawatan.
4. Daftarkan proyek satu per satu di panel (mulai paling tidak kritis): scan peringatan `php_value` → bersihkan → tetapkan versi PHP → apply → health check.
5. Rollback keseluruhan: kembalikan config asli dari backup, aktifkan lagi `php_module`, restart — XAMPP kembali seperti semula.
Prinsip: tidak ada pemindahan folder proyek, tidak ada perubahan URL, tidak ada perubahan database di seluruh proses ini.

## 9. Risiko & Mitigasi

| Risiko | Dampak | Mitigasi |
|--------|--------|----------|
| Satu config rusak → semua proyek mati (Apache tunggal) | Tinggi | Gerbang `httpd -t` sebelum apply, backup snapshot, rollback otomatis, retensi 20 snapshot (F9) |
| `mod_fcgid` tidak cocok dengan build Apache XAMPP | Sedang | Dibuktikan di M0 sebelum kode panel ditulis; `doctor` memvalidasi arsitektur/VC; versi modul dicatat & dibundel |
| `.htaccess` proyek berisi `php_value`/`php_flag` → 500 setelah pindah fcgid | Sedang | Scanner F1 wajib dijalankan sebelum proyek di-apply; panduan pindah ke `php.ini`/`.user.ini` |
| Extension PHP (mis. sqlsrv) tidak cocok versi/NTS/x64 | Sedang | Validasi `php -m` di F2; versi tidak lolos validasi tidak bisa dipilih proyek |
| Service account Apache tidak bisa tulis `storage/`/cache Laravel | Sedang | Cek akses tulis masuk `doctor`; dicatat di checklist pilot per proyek |
| Health check gagal palsu (aplikasi lambat start) | Rendah | Retry health check dengan jeda sebelum rollback dinyatakan; hasil & log ditampilkan, rollback tidak diam-diam |
| Kurva belajar Go (maintainer tunggal) | Sedang | M0–M1 sekaligus tahap belajar terbimbing; dependensi pihak ketiga seminimal mungkin (stdlib diutamakan); core terpisah rapi dari UI/API |
| Panel diretas dari LAN = kendali penuh server | Tinggi (konsekuensi) | Auth admin + hash bcrypt, port panel dibatasi LAN via firewall, semua aksi tercatat; panel tidak diekspos ke internet (D1) |

## 10. Pengujian — Automated Testing Wajib (requirement max, 2026-10-23)

Automated testing adalah bagian resmi Fase 1, bukan pelengkap. Go mendukung ini secara bawaan (`go test`) — mayoritas logika panel justru dapat dites tanpa Windows sama sekali, asal aturan desain di 10.1 dipatuhi sejak M1.

### 10.1 Aturan desain demi testability (mengikat sejak M1)
- Semua efek samping di balik interface: eksekusi perintah (`CommandRunner`), kontrol service Windows (`ServiceController`), jam (`Clock`), dan akses file registry. Core menerima interface ini (dependency inversion); test memakai fake.
- Tidak ada logika bisnis di handler HTTP/CLI — handler hanya menerjemahkan input ke pemanggilan core (sesuai arsitektur 4.1).
- Hasil ConfigGen **deterministik** (urutan blok & kunci stabil) agar dapat diuji golden-file.
- Setiap perbaikan bug wajib disertai test regresi yang gagal sebelum perbaikan dan lulus sesudahnya.
- Patokan cakupan: paket core ≥ 80% (patokan arah, bukan angka vanity); yang wajib 100% teruji adalah jalur berbahaya: validasi registry, generate config, dan logika keputusan apply/rollback.

### 10.2 Lapisan test
1. **Unit test** — jalan di mana saja (termasuk VM Linux Muse & CI), target selesai dalam hitungan detik–menit:
   - ConfigGen: golden-file per tipe proyek (laravel/php-native/static) & per versi PHP.
   - Registry: validasi (path duplikat, versi tak terdaftar, nama ilegal), atomic write, baca registry rusak → error jelas, bukan diam-diam kosong.
   - Scanner `php_value`/`php_flag`; generator `php.ini`; validasi `APP_URL`.
   - Supervisor: mesin status start/stop/crash + backoff memakai proses fake & jam fake.
   - ApacheManager: urutan keputusan backup → test → restart → health check → rollback memakai `CommandRunner`/`ServiceController` fake, termasuk skenario `httpd -t` gagal & health check gagal.
   - Handler API: `httptest` dengan core fake (status code & bentuk JSON).
2. **Integration test (Windows-only)** — build tag `integration`, TIDAK ikut `go test ./...` biasa; dijalankan eksplisit `go test -tags=integration ./...` di mesin Windows / runner CI Windows:
   - Apache portabel asli di folder sementara + PHP NTS asli: terapkan config hasil generate → `httpd -t` → Apache jalan di port uji → assert HTTP: `phpinfo()` per path menunjukkan versi yang benar, `.env` proyek Laravel membalas 404, `/public` tidak diperlukan.
   - Supervisor: spawn proses dummy berumur panjang → bunuh paksa → assert auto-restart & log tertangkap.
   - CLI ↔ API: bangun `panel.exe`, jalankan mode serve di port uji, jalankan subcommand CLI terhadapnya, assert hasil & perubahan registry.
   - Versi Apache/PHP yang dipakai integration test disematkan (pinned) sama dengan versi produksi dan di-cache oleh CI agar tidak unduh ulang tiap run.
3. **Smoke test service (semi-otomatis, mesin uji khusus):** skrip PowerShell memasang service di VM Windows uji (snapshot bersih), assert panel merespons & service menyala setelah reboot VM. Tidak dijalankan per commit (butuh hak Administrator & waktu boot) — dijalankan per milestone & sebelum rilis pilot.
4. **Pilot manual terstruktur (M6):** satu proyek nyata tidak kritis, trafik internal biasa, observasi log Apache & supervisor minimal 1 minggu kerja. Ini melengkapi, bukan menggantikan, lapisan 1–3.

### 10.3 Pipeline CI
- GitHub Actions, runner `windows-latest` (untuk unit + build) — repo proyek panel di GitHub mengikuti pola repo max yang lain.
- Tahap wajib per push/PR: `gofmt` check → `go vet` → `go test ./...` (unit) → build `panel.exe`. Job terpisah (boleh per PR atau terjadwal) menjalankan integration test dengan artefak Apache/PHP pinned yang di-cache.
- Skrip lokal setara CI disediakan (`test.ps1`) agar hasil lokal dan CI konsisten.
- Milestone dinyatakan selesai hanya bila seluruh tahap CI yang relevan hijau; kegagalan test tidak boleh "dilewati" dengan menonaktifkan test.

### 10.4 Yang secara jujur TIDAK bisa diautomatisasi penuh
- Perilaku server produksi nyata: Group Policy/antivirus kantor yang mengganggu `php-cgi`, hak akses folder proyek bervariasi, koneksi proyek ke database produksi — dicakup pilot & `doctor`, bukan test.
- Instalasi Windows Service dengan elevasi di server beneran (CI memakai VM uji; server produksi tetap checklist M6).
- Uji beban/performa bukan bagian test fungsional Fase 1.
- Tidak ada klaim lolos tanpa bukti: unit & CI dapat berjalan di VM Muse, tetapi integration test & smoke service hanya sah bila terbukti di mesin/runner Windows; verifikasi M0–M6 tetap didampingi max di mesin Windows-nya.

## 11. Keputusan Terbuka (Tidak Menghalangi M0)

1. Nama produk panel (sementara: `panel`).
2. Port default panel (usulan 8888) — pastikan tidak bentrok dengan aplikasi yang ada di server pilot.
3. Server pilot memakai adopsi XAMPP yang berjalan, atau Apache standalone baru dengan layout sama (keputusan saat M6, berdasarkan hasil M0).
4. Set versi PHP awal yang didaftarkan (usulan awal: 7.4 untuk legacy, 8.1, 8.2, 8.3 — disesuaikan inventaris proyek nyata).
5. Bahasa UI panel (Indonesia / Inggris).
6. Peran read-only: apakah semua 8 orang IT perlu hak tulis penuh, atau sebagian cukup baca (dashboard/doctor/log tanpa ubah-state)? M5-AD memberi semua anggota grup IT hak admin penuh; peran read-only ditunda sebagai keputusan lanjutan, bukan asumsi diam-diam.

**Data yang dibutuhkan dari max sebelum M3/M6:** inventaris proyek di server — nama folder, tipe (Laravel/native/static), versi PHP yang dibutuhkan, pakai queue/scheduler atau tidak, tingkat kritikalitas. Sebagian dapat digali otomatis oleh discovery F1, sisanya konfirmasi manual.

**Data yang dibutuhkan sebelum M5-AD:** domain AD, FQDN DC, base DN, grup IT (DN/nama), dan asal sertifikat DC (CA internal → perlu `ad_ca_file`, atau system roots). Status join-domain sudah terjawab: server TIDAK join domain (satu LAN dengan DC — cukup untuk LDAP, lihat F6).

## 12. Definisi Selesai Fase 1

- [ ] M0 lolos semua kriteria go/no-go.
- [ ] `panel.exe` ter-install sebagai Windows Service di server pilot, UI dapat diakses dari LAN dengan login admin lokal maupun login AD (grup IT), dan audit log menyebut identitas per orang yang mengubah.
- [ ] Minimal 2 versi PHP terdaftar & lolos validasi extension.
- [ ] Minimal 3 proyek nyata berjalan lewat panel, minimal 2 di antaranya beda versi PHP, semua tanpa `/public` di URL (untuk Laravel) dan tanpa perubahan URL dari sebelumnya.
- [ ] Ganti versi PHP satu proyek berhasil dari UI dan dari CLI, termasuk satu uji rollback yang disengaja.
- [ ] Queue worker + scheduler satu proyek Laravel nyata dijaga Supervisor selama masa observasi pilot tanpa intervensi Task Scheduler/NSSM.
- [ ] Automated testing berjalan sesuai Bagian 10: unit test lulus di CI per push, integration test Windows lulus untuk versi Apache/PHP produksi, dan smoke test service lulus di VM uji.
- [ ] Runbook instalasi, migrasi per proyek, dan pemulihan darurat (CLI) tertulis dan pernah dipraktikkan sekali.

## 13. Log Perubahan

- 2026-10-23 — Plan dibuat & Fase 1 dikunci (D1–D10) dari rangkaian diskusi 22–23 Okt 2026.
- 2026-10-23 22:28 WIB — Atas permintaan max, automated testing dijadikan requirement resmi: Bagian 10 ditulis ulang (aturan testability, unit/integration/smoke/pilot, pipeline CI GitHub Actions, batas yang tidak bisa diautomatisasi), kriteria penyelesaian milestone & Definisi Selesai diperketat mengikuti.
- 2026-10-24 00:37 WIB — max menyatakan "go sudah terkunci" dan memerintahkan eksekusi M1. M1 dibangun hari yang sama: skeleton Go satu binary (console + Windows Service via `golang.org/x/sys`, start otomatis saat boot), UI ter-embed di port 8888, `doctor` awal (path Apache + auto-discovery, `httpd -v`, mod_fcgid, port panel, data dir), logging terstruktur JSON; aturan testability 10.1 diterapkan (semua side-effect di balik interface port di `internal/core`). Unit test lulus di VM Linux Muse + cross-compile `panel.exe` (PE32+ x64) terverifikasi; kriteria service M1 dinyatakan lulus hanya setelah smoke test di mesin Windows per `docs/m1-smoke-test.md` (Bagian 10.4). Skrip lokal pengujian berbentuk bash (`scripts/test.sh`, Git Bash) menggantikan rujukan `test.ps1` di 10.3 — mengikuti keputusan max di M0 untuk memakai bash, bukan PowerShell.
- 2026-10-24 07:52 WIB — Bukti smoke M1 dari mesin Windows max (screenshot): mode console `serve` + UI tampil, doctor dari API semua PASS terhadap Apache M0 (`C:\m0\Apache24` auto-discovered, Apache 2.4.69, mod_fcgid, data dir `C:\Panel\data`) dengan satu-satunya WARN yang memang dirancang (panel-port dipegang panel sendiri). Pada kesempatan yang sama max memutuskan **D7 direvisi: UI panel = aplikasi desktop** (jendela WebView2 dari exe; WebView diperbolehkan, yang ditolak adalah UI berbasis tab browser). Diimplementasikan hari yang sama sebagai v0.2.0-m1: perintah `app` + double-click tanpa argumen membuka jendela desktop; launcher memakai ulang server yang sudah jalan (mis. service saat boot) tanpa mematikannya saat jendela ditutup, atau menyalakan server in-process sendiri dan mematikannya bersih saat jendela ditutup; jendela konsol bawaan double-click dilepas (`FreeConsole`). Implementasi pure Go tanpa CGO (`github.com/jchv/go-webview2`); unit test launcher 95,5%, cross-compile Windows terverifikasi di VM. Kriteria service (install/boot) tetap menunggu dibuktikan di mesin Windows.
- 2026-10-24 08:15 WIB — Screenshot max membuktikan mode desktop v0.2.0-m1 di mesin Windows (jendela native WebView2, versi benar, doctor PASS). Max: "lanjut" → **M2 dibangun hari yang sama (v0.3.0-m2)**: registry JSON atomik + validasi dua lapis (struktur & lingkungan), RegistryService/ProjectService, ConfigGen deterministik dengan golden-file test memakai pola config M0 yang terbukti (per-Directory FcgidWrapper; Alias Laravel ke public; file global 00-panel-global.conf), ApacheManager pipa apply penuh (snapshot retensi 20 → generate → httpd -t → restart service → health check → commit registry; rollback otomatis teruji untuk kegagalan httpd -t, restart, health check, dan kegagalan rollback sendiri dilaporkan keras), CLI project/php/apache. Bukti VM: suite hijau (core 89%), vet Linux+Windows bersih, smoke Linux dengan Apache tiruan membuktikan doctor SEHAT, php add persisten, dan project add ter-rollback rapi saat restart service tidak tersedia. Kriteria resmi M2 (set-php end-to-end + rollback di Apache beneran) dibuktikan lewat docs/m2-smoke-test.md di mesin Windows.
- 2026-10-24 09:57 WIB — Max: "lanjut dulu aja, gue belum sempet tes langsung" → gerbang smoke M2 & service M1 DITUNDA atas keputusan max (tetap tercatat utang verifikasi), **M3 dibangun lebih dulu (v0.4.0-m3)**: PHP Manager F2 (registrasi dari folder dengan deteksi versi dari `php -v`, penolakan build TS, generate php.ini production bila belum ada — yang existing tak disentuh, daftar extension `php -m`), CRUD proyek penuh (tambah/edit/hapus lewat API JSON `/api/v1` dengan pemetaan error 400/404/409/502/503), dashboard UI F8 versi pertama (kartu ringkasan, tabel proyek & PHP, form tambah/edit, ganti PHP selalu preview diff → apply, badge peringatan APP_URL & php_value dari scanner F1/F4), CLI ikut naik (`project remove`, `php add` deteksi otomatis). Error domain kini sentinel (`ErrProjectNotFound`, `ErrPHPVersionInUse`, dst) agar API memetakan status tanpa mencocokkan teks. Bukti VM: suite hijau (core 85%, httpapi 71%), vet dua OS bersih, smoke Linux end-to-end lewat HTTP (UI tampil, registrasi PHP terdeteksi + php.ini tergenerate di disk beneran, project add menjawab 502 + rollback rapi karena restart service memang tak ada di Linux). Kriteria resmi M3 (demo M0 diulang murni dari UI) dibuktikan lewat docs/m3-smoke-test.md.
- 2026-10-24 11:42 WIB — Max: "gas dulu aja" → **M4 dibangun (v0.5.0-m4)** dengan gerbang tes M1/M2/M3 tetap tertunda atas keputusan max: Supervisor F5 (definisi proses kini punya `kind` — proses panjang vs hook `schedule:run` — dan kebijakan `restart`; lifecycle autostart → crash → backoff eksponensial 1s→30s → menyerah sesudah 5 kegagalan beruntun; counter reset bila proses stabil ≥60s; stop bersifat final lewat loop kill yang sadar-race — satu deadlock nyata tertangkap & diperbaiki saat pengujian), Scheduler ticker 1 menit mengeksekusi `artisan schedule:run` per proyek aktif, runner sekali jalan, log per proses di `data/projects/<proyek>/` dengan marker panel, dan aturan inti F5: perintah artisan/*.php selalu memakai php.exe versi proyek itu. API proses + UI (tabel status ber-chip, start/stop/restart, penonton log, editor definisi + template Laravel, box run-once). CLI baru sebatas `process list` (definisi) — paritas kontrol runtime via CLI→API memang jatah M5. Bukti VM: suite hijau (core 82%, platform 43% termasuk test proses OS beneran start/kill/log), vet dua OS bersih, smoke Linux dengan proses beneran: autostart queue jalan dengan PID asli yang cocok dengan log worker, schedule-run manual & run-once beroutput benar, stop final. Kriteria resmi M4 dibuktikan lewat docs/m4-smoke-test.md.
- 2026-10-24 19:38 WIB — Max: "sekalian aja gas m5, smoke test setelah selesai m5" → **M5 dibangun (v0.6.0-m5)** dengan gerbang tes M1–M4 tetap tertunda atas keputusan max (smoke digabung sesudah M5): auth admin F6 (satu akun admin, password hanya sebagai hash bcrypt di `data/admin.json`, sesi cookie HttpOnly 12 jam in-memory — restart panel mencabut semua sesi, setup pertama via perintah lokal `panel admin set-password`, login UI + CLI), audit log F6 (`data/audit.log`, JSON per baris, hanya aksi ubah-state — login/logout, restart, start/stop proses — bukan bacaan), doctor F7 menyeluruh (`httpd -t`, status service Apache dengan petunjuk `panel apache restart` saat stopped, per versi PHP terdaftar, per proyek termasuk Laravel storage/.env; cek service yang tidak ter-wire dilewati diam-diam, bukan WARN permanen), dan CLI parity F7 penuh: semua perintah state (project add/update/set-php/enable/disable/remove/config/warnings/preview, php add/remove/modules, apache status/test/restart, process list/start/stop/restart/log/run/schedule-run) kini klien HTTP API panel yang sedang jalan — konsekuensi yang dicatat eksplisit: CLI state butuh panel jalan + `panel login`, dan smoke M2 berubah (panel dinyalakan dulu); `doctor`, `service`, `serve`, `app`, `admin` tetap lokal supaya tetap jalan saat panel mati. Dependensi baru `golang.org/x/crypto` v0.37.0 (bcrypt) dengan go directive & x/sys tetap di baseline (1.24.0 / 0.37.0). Dua bug nyata tertangkap saat pengujian: pembaca password CLI memakai buffered reader baru per prompt sehingga menelan baris konfirmasi (diperbaiki jadi baca per-byte), dan fake runner test doctor lama tidak membedakan `httpd -v` dari `httpd -t`. Bukti VM: suite hijau (core 81,5%, httpapi 69,2%, cli 55,2%), vet dua OS bersih, cross-compile Windows PE32+ terverifikasi, smoke Linux end-to-end beneran (set-password → serve → UI memuat form login → overview 401 tanpa sesi → login CLI → project/process list via API → apache status gagal keras & jujur di Linux → logout → project list menunjuk `panel login` → audit.log memuat login/logout). Kriteria resmi M5 dibuktikan lewat docs/m5-smoke-test.md; utang tes max kini LIMA (service M1, smoke CLI M2 — dalam bentuk barunya, smoke UI M3, smoke supervisor M4, smoke M5).
- 2026-10-24 (malam) — Max (chat SPanel+): "di m5 ini, gue mau login pake akun yang ada sekarang, ditambah metode login dengan ad" — keputusan pending dari chat sebelah (AD vs akun lokal per orang) TERJAWAB sebagai hybrid: akun lokal tetap + login AD. Plan diperbarui (bukan kode): D11 baru, F6 ditulis ulang jadi hybrid (toggle login UI, LDAPS + cek grup IT, actor per orang `ad:<username>` + IP sumber di audit, CLI `panel login --ad`, konfigurasi AD di `panel.json`, LDAP polos ditolak kecuali flag uji eksplisit), M5 diperluas dengan lanjutan M5-AD (v0.6.1-m5), Bagian 11 + 12 disesuaikan (peran read-only tetap terbuka). Yang BELUM terjadi saat entri ini ditulis: implementasi M5-AD — menunggu data AD dari max (domain, host DC, base DN, grup IT, LDAPS 636, status join-domain). M5 inti v0.6.0-m5 tetap seperti yang sudah ter-push (commit f5dad78).
- 2026-10-24 (malam) — Klarifikasi max (chat SPanel+): (1) konfigurasi AD cukup dari JSON saja — plan menegaskan seluruh konfigurasi AD hanya di `panel.json`, tanpa service account/file/env terpisah, dan berlaku sesudah restart panel; (2) server panel TIDAK join domain tapi satu LAN dengan DC — plan menegaskan LDAP/LDAPS non-domain bisa jalan (syarat: FQDN DC ter-resolve DNS internal, sertifikat DC dipercaya via system roots/`ad_ca_file`, port 636 terbuka); (3) sesi login diubah dari TTL tetap 12 jam menjadi **10 menit inactivity, sliding**, berlaku untuk login lokal maupun AD — request terautentikasi me-reset timer, cookie diterbitkan ulang MaxAge 600, dan tidak ada batas umur absolut sesi di M5-AD. Daftar data yang ditunggu dari max diperbarui (join-domain dicoret, diganti pertanyaan sertifikat DC). Implementasi M5-AD masih menunggu data tersebut.
- 2026-10-24 (malam) — M5-AD TERIMPLEMENTASI sebagai v0.6.1-m5 (commit menyusul): authenticator LDAP beneran (`go-ldap`, LDAPS 636 / ldap+StartTLS wajib, plain LDAP ditolak kecuali flag test-only, cek grup langsung via `memberOf` + nested via `LDAP_MATCHING_RULE_IN_CHAIN`, fail-closed bila grup tak terkonfigurasi) di belakang interface `Authenticator`; mode dummy (`ad_server: "dummy"`, user bcrypt di `ad_dummy_users`, perintah `panel admin hash-password`) untuk dev tanpa DC, dengan peringatan keras di log start + doctor WARN; toggle login Akun panel/Akun AD di UI + `panel login --ad`; sesi 10 menit inactivity sliding untuk lokal + AD (cookie MaxAge 600 diterbitkan ulang tiap request terautentikasi); audit memakai actor `local:admin` / `ad:<username>`; doctor cek `ad-config`. Nilai dummy: domain `siws.local`, grup `IS`. Bukti VM: suite hijau, vet Linux+Windows, smoke Linux dummy AD end-to-end (budi lolos, andi ditolak, lokal tetap jalan, audit `ad:budi`). Belum terbukti terhadap DC sungguhan — itu smoke Windows berikutnya begitu data AD asli tersedia.
- 2026-10-25 — v0.6.2-m5 (patch atas M5-AD, commit menyusul): CLI mentolerir path binary sebagai argumen pertama (`StripSelfArgs`) — lingkungan peluncur tertentu (linker Android di Termux) menyelipkan path exe sebagai argumen sehingga dispatch gagal 'perintah tidak dikenal'; perbaikan terbukti pada binary Linux dan di-push (commit `4d3f212`) sebelum smoke Windows. Pelajaran Termux 2026-10-25: binary cross-build Android dari VM tidak bisa diandalkan di Termux (ditolak linker: e_type non-PIE, lalu .dynamic section); yang jalan adalah build native di Termux dari clone master. Versi dashboard menjadi v0.6.2-m5; tidak ada perubahan perilaku di Windows selain toleransi argumen itu.
- 2026-11-04 — Permintaan max: semua setting Apache bisa diedit dari panel. Lampiran Peta Fase 2 ditambah **Fase 2c — Pengaturan Apache dari panel**: checklist modul Apache (custom checkbox, modul wajib panel dikunci), pengaturan global terstruktur fcgid yang tersimpan di registry (jawaban permanen issue #4), dan menu "Open config with editor" + edit config langsung di panel (allowlist `httpd.conf` + file generated live saja). Gerbang simpan wajib: backup, tulis atomik, `httpd -t`, gagal = rollback tanpa restart, lolos = restart `apache-spanel` otomatis. Prasyarat: set live issue #2 selaras dulu dan fix issue #4 terverifikasi Windows. Ini baru update roadmap, belum implementasi — pilihan cakupan editor (httpd.conf saja vs httpd.conf + generated) dari chat sebelumnya terjawab di sini sebagai keduanya, dengan label keawetan yang berbeda.
- 2026-11-04 (sore) — Fase 2c TERIMPLEMENTASI atas go-ahead max: checklist modul Apache (parse/toggle `LoadModule`, modul wajib fcgid/dir/alias + ssl bila TLS dikunci), field fcgid terstruktur di `settings.fcgid` registry (generator memakai nilai efektif, default lama dipertahankan, nilai custom bertahan di apply berikutnya), dan view "Konfigurasi Apache" dengan editor teks (allowlist `httpd.conf` + file generated live saja, label durable vs generated). Gerbang simpan: backup, tulis atomik, `httpd -t`, gagal = rollback tanpa restart, lolos = restart `apache-spanel` otomatis. Bukti VM: suite `internal/...` hijau, `go vet` bersih, cross-compile Windows lolos, tes baru mencakup parse/toggle modul, rollback editor saat `httpd -t` gagal, penolakan path traversal, dan apply field fcgid custom. Verifikasi di mesin Windows (UI checklist/editor + restart nyata) masih menunggu max.
- 2026-11-06 — Log Apache di panel (atas permintaan max): access + error log dari Apache tampil di view "Log Apache" (pilih jenis + tanggal, tail 300 baris). Generator menulis `ErrorLog`/`CustomLog` ke `00-panel-global.conf` (include terakhir, menimpa default httpd.conf; vhost proyek & TLS mewarisi server-level), diarahkan ke `<DataDir>/logs/apache` dan dirotasi harian oleh `rotatelogs.exe` bawaan Apache (`access-YYYY-MM-DD.log` / `error-YYYY-MM-DD.log`, format access nickname `panel_combined` = isi combined standar). Retensi 90 hari (3 bulan, sama dengan log panel & log proses): prune best-effort tiap apply sukses + tiap daftar log dibuka; file fallback & file asing tidak pernah dihapus. Bila `rotatelogs.exe` tidak ada, apply TIDAK gagal — fallback file tunggal `access.log`/`error.log` + peringatan di log panel dan check doctor `apache-rotatelogs` (WARN). Bukti VM: suite `internal/...` hijau, `go vet` bersih, cross-compile Windows lolos. Verifikasi di mesin Windows (log benar-benar tertulis sesudah apply, rotasi harian, viewer) masih menunggu max.
- 2026-11-06 — Bug edit subfolder publik DIPERBAIKI (Opsi B, pilihan max): `UpdateProject` diam-diam memaksa `public_subdir` kosong kembali ke `"public"` untuk Laravel/CI4, jadi conf generated tidak pernah berubah walau form dikosongkan dan apply sukses. Perbaikan: defaulting sunyi di update dicabut (tambah baru tetap default `"public"`), validasi registry dilonggarkan — kosong berarti Apache melayani root proyek (`TargetDir` = `FSPath`) — dan dashboard memberi peringatan + konfirmasi eksplisit soal `.env` yang terekspos sebelum menyimpan. Tes regresi `TestProjectUpdateClearsPublicSubdir` (conf `Alias` menunjuk root proyek, tidak lagi menyebut `public`). Bukti VM: suite `internal/...` hijau, `go vet` bersih, cross-compile Windows lolos. Verifikasi di mesin Windows (edit proyek Laravel, kosongkan subfolder, cek conf + akses `.env` terblokir/dipertimbangkan) masih menunggu max.
- 2026-11-24 — Versi PHP lengkap di panel (atas permintaan max): dashboard sebelumnya hanya menampilkan `8.2` karena probe memang mendeteksi `8.2.36` tapi versi lengkap itu dibuang saat registrasi. Sekarang `PHPVersion` menyimpan `full_version` di registry (kunci tetap `8.2` — proyek & API tetap merujuk kunci itu), `Register` mengisinya dari probe, dan `Scan` mengisi ulang entri lama yang belum punya (juga mengikuti patch upgrade di tempat; gagal probe = nilai lama dipertahankan, bukan skip). Tampil lengkap di: tabel PHP, dropdown PHP form proyek, dropdown ganti PHP per proyek, judul panel Extension, sel PHP proyek statis, pesan doctor, `panel php list`, dan komentar `php.ini` yang digenerate. Entri lama tanpa `full_version` tetap tampil kunci `8.2` (fallback). Bukti VM: suite `internal/...` hijau, `go vet` bersih, cross-compile Windows lolos. Verifikasi di mesin Windows (versi terdaftar lama ikut muncul lengkap sesudah scan/startup, tambah PHP baru langsung tampil `x.y.z`) masih menunggu max.
- 2026-11-24 — Upgrade patch PHP (atas pertanyaan max "gimana upgrade 8.2.35 → 8.2.36?"): sebelumnya mustahil — kunci `8.2` cuma boleh satu folder, jadi `add` folder baru ditolak duplikat dan hapus-daftar-ulang mentok karena versi yang dipakai proyek tidak boleh dihapus. Sekarang ada Upgrade: `PHPManager.Upgrade` mem-probe folder baru (NTS wajib), membangun kandidat registry dengan path + `full_version` baru, lalu `Apply` (conf generated ditulis ulang ke `FcgidWrapper` baru → `httpd -t` → restart → registry di-commit; gagal di langkah mana pun = registry tetap menunjuk folder lama). API `POST /api/v1/php/upgrade`, CLI `panel php upgrade --path <folder>`, tombol Upgrade per baris di dashboard. Error `add` duplikat dan alasan skip Scan sekarang menunjuk ke Upgrade. Catatan: proses CLI (worker/scheduler) tetap memakai binary lama sampai di-restart; `php.ini` custom + DLL extension harus disalin ke folder baru dulu. Bukti VM: suite `internal/...` hijau, `go vet` bersih, cross-compile Windows lolos. Verifikasi di mesin Windows (upgrade 8.2.35 → 8.2.36 beneran, proyek jalan di binary baru) masih menunggu max.
- 2026-11-26 — Menu About (atas permintaan max): sidebar baru "About" berisi identitas aplikasi + versi yang dipakai — panel (versi, commit, Go, OS/arsitektur, port, folder data, uptime), Apache server utama (versi patch dibaca LIVE dari `httpd -v` tiap kali halaman dibuka, folder, service, port, status mod_fcgid & rotatelogs), dan semua versi PHP terdaftar (versi lengkap). Probe versi Apache dipakai ulang dari check doctor (`ParseApacheVersionOutput`) supaya kedua tempat melaporkan angka yang sama. Versi mod_fcgid sengaja tidak ditampilkan: tidak ada string versi yang bisa dibaca dari binary `.so` (`httpd -M` hanya menyebut nama modul) — yang dilaporkan hanya status terpasang. API `GET /api/v1/about`. Bukti VM: suite `internal/...` hijau, `go vet` bersih, cross-compile Windows lolos. Verifikasi di mesin Windows (About menampilkan Apache 2.4.x yang benar) masih menunggu max.
- 2026-11-26 — Upgrade Apache offline / bundle (Opsi A, atas pilihan max): `panel apache fetch [--version V] [--out F]` di PC dev (berinternet, jalan sendiri tanpa panel/login) — discovery halaman Apache Lounge (regex sama dengan deploy script, VS18 dipin), download zip Apache + mod_fcgid 2.3.10, kemas jadi satu bundle (manifest.json + apache.zip + mod_fcgid.zip, hash SHA-256 tiap zip di manifest) + cetak SHA-256 bundle untuk verifikasi sesudah copy. Import di server offline via dashboard About (`POST /api/v1/apache/upgrade`, upload multipart max 64 MB) atau `panel apache import --bundle F`: verifikasi manifest + hash + struktur (bin/httpd.exe, mod_fcgid.so), tolak versi tidak lebih baru, staging ke folder baru `<home>-<versi>`, salin httpd.conf + conf/extra + htdocs dari instalasi lama, modul .so lama selain mod_fcgid dilaporkan sebagai warning (tidak ikut), lalu stop service → rename folder lama ke backup `<home>-backup-<versi-lama>` → rename staging ke tempatnya → httpd -t → start → verifikasi httpd -v; gagal sesudah penukaran = rollback otomatis (buang folder gagal, kembalikan backup, start lagi bila sebelumnya jalan). apache_home TIDAK PERNAH ditulis (panel.exe tidak menulis panel.json) — penukaran memakai path yang sama sehingga panel tidak perlu restart. Primitif baru: `FileStore.Rename` (fallback copy+remove lintas drive) dan `ApacheServiceControl.Stop/Start` (Restart dipecah memakai primitif yang sama). Dokumentasi: `docs/deployment.md` §6 "Upgrade Apache". Bukti: suite `internal/...` hijau (tes fetch lawan httptest Lounge, tes import happy-path + penolakan + rollback di memFS), `go vet` bersih, cross-compile Windows lolos, DAN fetch live terverifikasi ke Apache Lounge asli (2.4.71, bundle 14,4 MB, hash manifest cocok, struktur zip terkonfirmasi). Verifikasi di mesin Windows masih menunggu max (import 2.4.69 → 2.4.71 beneran; stop/start service SCM hanya teruji lewat pola yang sama dengan Restart yang sudah jalan di lapangan).
- 2026-11-27 — Issue #5 "Error upload apache bundle" (laporan max: upload bundle 2x gagal 400 `gagal membaca upload bundle: unexpected EOF`, 08:18 WIB): akar masalah BUKAN di handler upload, melainkan middleware log aktivitas (`activity.go`) yang membaca 32 KB pertama dari body setiap POST lalu menyerahkan potongan itu ke handler — semua endpoint JSON lama (body < 32 KB) tidak pernah kena, tapi bundle ~14 MB sampai ke handler sebagai 32 KB pertama dan parser multipart gagal di tengah part. Perbaikan: middleware hanya mengintip body bila panjangnya diketahui dan ≤ 32 KB (multipart, body besar, dan chunked tidak pernah diintip — params-nya tidak tercatat daripada merusak request). Tes regresi `TestApacheUpgradeEndpointLargeBundle` (file 64 KB lewat stack handler lengkap): terbukti GAGAL dengan persis error max pada middleware lama, lolos sesudah perbaikan. Bukti VM: suite hijau, vet bersih, cross-compile lolos. Verifikasi di mesin Windows masih menunggu max (update panel.exe di server lalu upload ulang bundle yang sama — tidak perlu fetch ulang).
- 2026-11-27 — Issue #5, lanjutan (komentar max 08:49 WIB): sesudah perbaikan middleware, upload lolos sampai `httpd -t`, tapi import gagal dan di-rollback: `AH02297: Cannot access directory 'C:/m0/Apache24/logs/'` — folder staging tidak punya direktori `logs/`, padahal `httpd.conf` merujuk log relatif `logs/access_log` dan Apache menuntut folder itu ada saat `httpd -t`. Akar masalah: zip Apache Lounge mengirim `logs/` sebagai entri direktori KOSONG (terverifikasi dari zip asli 2.4.71: 1044 entri, `Apache24/logs/` satu-satunya entri di bawah logs/), dan extractor lama melewati semua entri direktori. Perbaikan (dua lapis): `extractZipToStore` sekarang membuat entri direktori, DAN import memastikan `staging/logs` ada secara eksplisit (berlaku juga bila zip di masa depan tidak lagi mengirim entri itu); direktori logs di staging sengaja KOSONG — file log lama tetap di folder backup, tidak ikut disalin. Tes regresi: `TestExtractZipToStoreCreatesEmptyDirs` + assert `home/logs` ada sesudah import — keduanya terbukti GAGAL pada kode lama, lolos sesudah perbaikan. Rollback pada percobaan max terbukti jalan (Apache lama kembali). Warning `AH00671` soal Alias emc.conf yang overlap sudah ada sebelumnya, bukan akibat upgrade dan tidak fatal. Bukti VM: suite hijau, vet bersih, cross-compile lolos. Verifikasi di mesin Windows masih menunggu max (update panel.exe lagi, upload ulang bundle yang sama).
- 2026-11-27 — Issue #5, lanjutan kedua (komentar max 09:20 WIB): percobaan upload sesudah perbaikan logs/ gagal LEBIH AWAL, di ekstraksi: `ekstrak Apache 2.4.71 gagal: entri zip tidak aman: "Apache24/"` (09:15 WIB, durasi 1,6 detik — tidak ada yang tertukar, Apache lama tetap jalan). Ini bug dari perbaikan sebelumnya: zip Apache asli membawa entri direktori root `Apache24/` (prefix itu sendiri); kode lama melewatinya karena cek `IsDir()` duluan, tapi restrukturisasi extractor memindahkan cek keamanan ke atas — `TrimPrefix` menghasilkan string kosong, `filepath.Clean("")` = `"."`, dan guard `clean == "."` menolaknya sebagai tidak aman. Perbaikan: entri yang strip-nya kosong dilewati sebelum cek keamanan (itu akar pohon yang diekstrak, bukan entri tidak aman). Pelajaran yang dicatat: zip tes lama tidak punya entri root `Apache24/`, jadi bug ini lolos dari tes — `makeUpgradeBundle` dan tes ekstrak sekarang memakai bentuk zip yang sama persis dengan aslinya (entri `Apache24/` + `Apache24/logs/` kosong di depan). Kedua tes terbukti GAGAL dengan persis error max tanpa guard, lolos sesudah perbaikan. Bukti VM: suite hijau, vet bersih, cross-compile lolos. Verifikasi di mesin Windows masih menunggu max (update panel.exe lagi, upload ulang bundle yang sama).
- 2026-12-04 — Issue #6 "Log SPanelPlus": service SPanelPlus mati sesudah stop worker emc/queue lewat dashboard (dashboard "failed to fetch"). Log panel 4 Des membuktikan stop berhasil (200, 10 ms, 08:31:23), lalu hening total sampai restart manual 08:35:34 — tidak ada request start yang pernah sampai ke panel, tidak ada baris shutdown/error/panic. Akar masalah TERKONFIRMASI dari repro foreground max (`panel.exe serve`, komentar issue 09:05 WIB): `fatal error: sync: unlock of unlocked mutex` di `Supervisor.StartProcess` (supervisor.go:168). `StartProcess` meng-unlock mutex di dalam cek "sudah ada" DAN sekali lagi sesudah mengganti entri map — jadi start ulang proses yang sudah berhenti (state `stopped`, lolos dari kedua unlock) adalah double-unlock yang dijamin fatal. Fatal error Go tidak bisa di-recover dan membunuh seluruh proses panel seketika; sebagai service, teksnya lari ke stderr yang dibuang SCM, makanya tidak ada jejak di panel-*.log. Start pertama selalu lolos (proses belum ada di map → satu unlock saja), makanya bug ini hidup lama tanpa ketahuan — dan tidak ada tes stop→start sebelumnya. Perbaikan: unlock hanya di cabang "already running", satu unlock per jalur. Tes regresi `TestSupervisorStopThenStart` (stop → start → restart beruntun): terbukti CRASH dengan persis fatal error max pada kode lama, lolos sesudah perbaikan. Bukti VM: suite hijau, vet bersih, cross-compile lolos. Verifikasi di mesin Windows masih menunggu max (update panel.exe, ulangi stop→start worker).
- 2026-12-04 — Issue #6, lanjutan (laporan max sesudah fix `ad72ef61`): Start jalan tanpa crash, tapi status di UI tetap `idle` dan baru berubah saat refresh halaman. Akar masalah: `StartProcess` langsung return begitu goroutine supervise di-spawn, sebelum proses benar-benar jalan — `loadProcesses()` yang dipanggil sesudah aksi membaca status awal `idle` sebelum `setHandle` sempat jalan; dan tabel proses tidak pernah di-refresh lagi karena dashboard tidak punya polling sama sekali. Perbaikan dua lapis: (1) `StartProcess` kini menunggu percobaan start pertama selesai (sinyal `started`, ditutup di `setHandle` atau saat start gagal, timeout 5 detik supaya starter yang macet tidak menggantung API) — jadi POST start baru return sesudah worker benar-benar running; (2) dashboard me-refresh tabel proses tiap 5 detik, dengan deteksi perubahan (baris hanya di-render ulang bila payload berubah, dropdown hanya bila daftar proyek berubah) supaya polling tidak merebut tombol di bawah kursor. Tes regresi diperkuat: `TestSupervisorStopThenStart` kini assert status langsung `running` begitu `StartProcess` return (starter dibuat lambat 200 ms supaya deterministik) — terbukti GAGAL dengan persis gejala max (`queue state = "idle"`) tanpa sync-start, lolos sesudah perbaikan. Bukti VM: suite hijau, vet bersih, cross-compile lolos, sintaks JS lolos (`node --check`). Verifikasi di mesin Windows masih menunggu max (update panel.exe, klik Start lalu perhatikan status berubah sendiri tanpa refresh).

## Lampiran — Peta Fase 2 (belum direncanakan, hanya penunjuk arah)

- **Fase 2a — Deploy berbasis git:** proyek dikaitkan ke repo (`repo_url`/`branch` yang slotnya disiapkan Fase 1), tombol Deploy = pull → post-deploy (composer install, migrate, restart proses CLI).
- **Fase 2b — Git server:** panel mengelola companion service Gitea (juga satu binary Go) — bukan implementasi protokol git dari nol.
- **Fase 2c — Pengaturan Apache dari panel (permintaan max 2026-11-04, berangkat dari issue #4):** semua setting Apache bisa diubah dari panel, tanpa edit file manual di server. Tiga pintu masuk ke satu backend yang sama, bukan tiga fitur lepas:
  1. **Checklist modul Apache** (pola yang sama dengan checklist extension PHP yang sudah ada): panel memindai baris `LoadModule` di `httpd.conf` plus file `.so` di folder `modules/`, lalu menampilkan daftar modul dengan custom checkbox enable/disable. Centang mati = baris `LoadModule` dikomentari, centang hidup = dibuka komentarnya. Modul yang dipakai generator panel (minimal `fcgid`, `dir`, `alias`; ditambah `ssl` bila TLS Apache aktif) **dikunci**: checkbox-nya disabled dengan alasan tertulis, tidak bisa dimatikan dari UI. Mematikan modul yang masih dipakai directive di `httpd.conf`/config generated harus gagal di gerbang `httpd -t` (lihat poin 4), bukan bikin Apache mati.
  2. **Pengaturan global terstruktur:** nilai-nilai fcgid yang hari ini hardcode di `00-panel-global.conf` (`FcgidMaxProcesses`, `FcgidMaxProcessesPerClass`, `FcgidMaxRequestsPerProcess`, `FcgidMaxRequestLen`, `FcgidIOTimeout`, `FcgidBusyTimeout`, `FcgidIdleTimeout`) menjadi field yang bisa diedit dari panel, dengan validasi rentang per field. Nilai ini **disimpan di registry/settings, bukan cuma di file**, sehingga generator menulis ulang nilai yang sama di apply berikutnya. Ini jawaban permanen untuk issue #4: menaikkan `FcgidMaxRequestLen` lewat field ini bertahan, sedangkan menaikkan lewat editor file generated saja tidak (lihat poin 3).
  3. **Menu "Open config with editor" + edit config langsung di panel:** view baru "Konfigurasi Apache" di dashboard, plus tombol "Buka di editor" dari overview/daftar proyek yang langsung membuka file conf proyek itu. Editornya textarea di UI vanilla yang sudah ada (tanpa dependensi editor eksternal). Daftar file yang boleh dibuka **allowlist saja**: `httpd.conf` utama dan file-file di folder generated yang **live** (yang ditunjuk `IncludeOptional` di `httpd.conf`, bukan folder generated satunya — lihat issue #2). Path di luar allowlist ditolak, apa pun inputnya, supaya login panel tidak menjadi jalan edit file sembarang di server.
  4. **Gerbang simpan yang sama untuk checklist, field, dan editor (wajib, bukan opsional):** backup file lama dulu, tulis atomik, jalankan `httpd -t`, bila gagal kembalikan file lama dan **jangan restart** sambil menampilkan error `httpd -t` apa adanya, bila lolos baru restart `apache-spanel` otomatis. Restart ini hanya me-restart `httpd` (proyek lain hanya down sesaat); service `SPanelPlus` dan worker/supervisor tidak ikut restart. Setiap aksi ubah-state tercatat di `audit.log` dengan actor, nama file/setting yang diubah, dan lokasi backup-nya, supaya perubahan bisa ditelusur dan dikembalikan.
  5. **Label keawetan yang jujur di UI:** file `httpd.conf` dilabeli "bertahan di apply berikutnya" (panel tidak pernah menulisnya saat apply), file generated dilabeli "akan ditimpa apply berikutnya" (edit di sana sifatnya darurat; untuk permanen pakai field terstruktur poin 2). UI tidak boleh menyajikan edit generated sebagai perubahan permanen.
  6. **Prasyarat & urutan:** dikerjakan setelah (a) set live issue #2 teridentifikasi (panel.json `data_dir` + `IncludeOptional` httpd.conf sudah selaras, supaya editor tidak membuka folder yatim), dan (b) fix issue #4 terverifikasi di Windows (default `FcgidMaxRequestLen` 16 MB sudah live). Kriteria selesai: modul wajib tidak bisa dimatikan; modul yang dipakai directive gagal di `httpd -t` dengan rollback dan tanpa restart; typo di editor gagal di `httpd -t` dengan rollback dan tanpa restart; edit yang lolos me-restart Apache otomatis; nilai field terstruktur bertahan melewati satu apply berikutnya (diuji golden-file dengan nilai custom); percobaan path di luar allowlist ditolak.
- Kandidat lain pasca-Fase 1: HTTPS internal (CA lokal), manajemen database ringan, backup terjadwal proyek.
