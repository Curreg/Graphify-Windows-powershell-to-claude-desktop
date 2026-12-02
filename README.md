[README.md](https://github.com/user-attachments/files/35768513/README.md)
<div align="center">

# Graphify PowerShell to Claude Desktop

**Workflow lokal 0 token untuk menghubungkan peta kode & catatan project ke Claude Desktop (Free Plan) lewat MCP.**

[![Platform](https://img.shields.io/badge/Platform-Windows%2011%20(PowerShell)-0078D6?style=flat-square&logo=windows)](https://github.com/Curreg/Cheatsheet-Graphify)
[![Claude](https://img.shields.io/badge/Claude%20Desktop-Free%20Plan%20Compatible-D97757?style=flat-square)](https://claude.ai/download)
[![Python](https://img.shields.io/badge/Python-3.12%20(via%20uv)-3776AB?style=flat-square&logo=python&logoColor=white)](https://github.com/astral-sh/uv)
[![License](https://img.shields.io/badge/License-MIT-4ADE80?style=flat-square)](LICENSE)

[1. Panduan Install (`install.html`)](https://htmlpreview.github.io/?https://github.com/Curreg/Cheatsheet-Graphify/blob/main/install.html) • [2. Panduan Pakai (`panduan.html`)](https://htmlpreview.github.io/?https://github.com/Curreg/Cheatsheet-Graphify/blob/main/panduan.html)

</div>

---

## Shortcut Download & Preview Cheatsheet (HTML)

Gunakan tautan cepat di bawah untuk membuka langsung tampilan interaktif (lengkap dengan tombol **Copy 1-Klik** & pembeda warna script) atau mengunduhnya ke komputer:

| File Panduan | Kegunaan | Preview Langsung di Browser | Direct Download (Klik Kanan > Save As) |
| :--- | :--- | :--- | :--- |
| **`install.html`** | Setup dari nol (`uv`, Python 3.12, `graphify-mcp`, Claude Desktop) | [Buka `install.html`](https://htmlpreview.github.io/?https://github.com/Curreg/Cheatsheet-Graphify/blob/main/install.html) | [Download `install.html`](https://raw.githubusercontent.com/Curreg/Cheatsheet-Graphify/main/install.html) |
| **`panduan.html`** | Alur kerja harian, semua perintah PowerShell, prompt Claude & fix error | [Buka `panduan.html`](https://htmlpreview.github.io/?https://github.com/Curreg/Cheatsheet-Graphify/blob/main/panduan.html) | [Download `panduan.html`](https://raw.githubusercontent.com/Curreg/Cheatsheet-Graphify/main/panduan.html) |

> **Tips:** Jika GitHub Pages di repo ini sudah diaktifkan (`Settings > Pages`), kedua halaman juga bisa diakses langsung lewat `https://curreg.github.io/Cheatsheet-Graphify/install.html` dan `https://curreg.github.io/Cheatsheet-Graphify/panduan.html`.

---

## Gambaran Arsitektur & Cara Kerja

Alih-alih mengunggah seluruh folder kode atau mengulang riwayat chat yang panjang (yang cepat menghabiskan limit pesan Claude Free Plan), `graphify` memetakan struktur folder lokal menjadi node dan relasi ringan:

```text
+-----------------------------------------------------------------------+
|  1. LOKAL (WINDOWS POWERSHELL — GRATIS / 0 TOKEN)                     |
|                                                                       |
|  [Folder Project: .py / progress.md]                                  |
|          |                                                            |
|          v   jalankan: graphify update .                              |
|  [graphify-out/]                                                      |
|     |-- graph.json  ---> Peta relasi ringan untuk dibaca Claude       |
|     |-- graph.html  ---> Peta visual interaktif (buka di browser)     |
+-----------------------------------------------------------------------+
          |
          v   jembatan lokal: graphify-mcp.exe (Status: Running)
+-----------------------------------------------------------------------+
|  2. CLAUDE DESKTOP (FREE PLAN — HEMAT KUOTA)                          |
|                                                                       |
|  Chat Baru (+ New) ---> Query spesifik ke graph.json ---> Edit Kode   |
|  Chat Panjang      ---> Rangkum ke progress.md ---> Scan ulang lokal  |
+-----------------------------------------------------------------------+
```

---

## Gambaran Tahapan Instalasi (`install.html`)

Berikut ringkasan visual dari 5 tahapan setup yang ada di dalam `install.html` beserta indikator keberhasilannya di layar:

| Step | Perintah Utama di PowerShell | Gambaran Output / Indikator Berhasil |
| :--- | :--- | :--- |
| **1. Python Engine** | `python -m pip install uv` <br> `python -m uv python install 3.12` | Mengunduh runtime Python 3.12 terisolasi tanpa error merah. |
| **2. Graphify + MCP** | `python -m uv tool install --force --python 3.12 --with mcp https://github.com/safishamsi/graphify/archive/HEAD.zip` | Muncul teks hijau: <br> `Installed 2 executables: graphify, graphify-mcp` |
| **3. Claude Desktop** | `winget install Anthropic.Claude` | Aplikasi Claude Desktop terpasang & bebas dari error Microsoft Store `0x800706D9`. |
| **4. Koneksi MCP** | Script tulis `claude_desktop_config.json` + restart `claude.exe` | Di Claude Desktop (`Settings > Desktop app > Extensions`), muncul **`graphify`** dengan badge hijau **`Running`**. |
| **5. Bersih Cache** | `python -m pip cache purge` | Menghapus sisa file unduhan installer yang tidak terpakai. |

---

## Ringkasan Fitur & Pemisahan Perintah

Di dalam file HTML, seluruh perintah dibagi menjadi dua warna agar tidak tertukar saat digunakan:

### 1. Blok Berwarna — Windows PowerShell (0 Token)
* **`graphify update .`** : Memindai folder project pertama kali atau memperbarui peta setelah ada perubahan file `.py` / `progress.md`.
* **`graphify explain "<nama_kode>"`** : Menampilkan fungsi bagian kode tertentu beserta 20 koneksi utamanya (tambah `--all` untuk melihat semua).
* **`graphify path "<kode_A>" "<kode_B>"`** : Melacak jalur hubungan terpendek antar dua bagian kode (tambah `--undirected` untuk arah bolak-balik).
* **`graphify clone <url_repo>`** : Mengunduh repo GitHub ke folder lokal agar langsung siap dipetakan.
* **`Start-Process .\graphify-out\graph.html`** : Membuka peta visual interaktif project langsung di browser.

### 2. Blok Abu-Abu (Grey) — Prompt Claude Desktop
* **Cek Arsitektur Awal** : Mengarahkan Claude membaca `graph.json` sebelum meminta file kode spesifik.
* **Cek Efek Samping** : Mengecek modul apa saja yang terdampak sebelum mengubah sebuah fungsi.
* **Simpan Memori (`progress.md`)** : Merangkum obrolan panjang menjadi file Markdown lokal untuk di-scan ulang sebelum membuka `+ New` chat.

---

## Struktur Repository

```text
Cheatsheet-Graphify/
├── install.html    # Halaman interaktif panduan instalasi dari nol
├── panduan.html    # Halaman interaktif panduan penggunaan, prompt & troubleshooting
├── README.md       # Dokumentasi utama repository
└── LICENSE         # Lisensi MIT
```

---

## Credit & License

* **Credit:** `graphify powershell to claude desktop` — disusun oleh [Curreg](https://github.com/Curreg).
* **Engine:** Dibangun di atas [safishamsi/graphify](https://github.com/safishamsi/graphify).
* **License:** Proyek dokumentasi ini dirilis di bawah lisensi [MIT License](LICENSE).
