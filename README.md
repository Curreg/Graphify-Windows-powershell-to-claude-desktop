<div align="center">

# Install Graphify PowerShell ke Claude Desktop

**Workflow lokal 0 token untuk menghubungkan peta kode & catatan project ke Claude Desktop (Free Plan) lewat MCP.**

[![Platform](https://img.shields.io/badge/Platform-Windows%2011%20(PowerShell)-0078D6?style=flat-square&logo=windows)](https://github.com/Curreg/Cheatsheet-Graphify)
[![Claude](https://img.shields.io/badge/Claude%20Desktop-Free%20Plan%20Compatible-D97757?style=flat-square)](https://claude.ai/download)
[![Python](https://img.shields.io/badge/Python-3.12%20(via%20uv)-3776AB?style=flat-square&logo=python&logoColor=white)](https://github.com/astral-sh/uv)
[![License](https://img.shields.io/badge/License-MIT-4ADE80?style=flat-square)](LICENSE)

[1. Install Graphify (`install graphify.html`)](https://htmlpreview.github.io/?https://github.com/Curreg/Graphify-Windows-powershell-to-claude-desktop/blob/main/install%20graphify.html) • [2. Panduan Pakai (`panduan.html`)](https://htmlpreview.github.io/?https://github.com/Curreg/Graphify-Windows-powershell-to-claude-desktop/blob/main/panduan.html)

</div>

---

## Shortcut Download & Preview Cheatsheet (HTML)

Gunakan tautan cepat di bawah untuk membuka langsung tampilan interaktif (lengkap dengan tombol **Copy 1-Klik** & pembeda warna script) atau mengunduhnya ke komputer:

| File Panduan | Kegunaan | Preview Langsung di Browser | Direct Download (Klik Kanan > Save As) |
| :--- | :--- | :--- | :--- |
| **`install.html`** | Setup dari nol (`uv`, Python 3.12, `graphify-mcp`, Claude Desktop) | [Buka `install.html`](https://htmlpreview.github.io/?https://github.com/Curreg/Graphify-Windows-powershell-to-claude-desktop/blob/main/install%20graphify.html) | [Download `install.html`](https://raw.githubusercontent.com/Curreg/Graphify-Windows-powershell-to-claude-desktop/blob/main/install%20graphify.html) |
| **`panduan.html`** | Alur kerja harian, semua perintah PowerShell, prompt Claude & fix error | [Buka `panduan.html`](https://htmlpreview.github.io/?https://github.com/Curreg/Graphify-Windows-powershell-to-claude-desktop/blob/main/panduan.html) | [Download `panduan.html`](https://raw.githubusercontent.com/Curreg/Graphify-Windows-powershell-to-claude-desktop/main/panduan.html) |

> **Tips:** Jika GitHub Pages di repo ini sudah diaktifkan (`Settings > Pages`), kedua halaman juga bisa diakses langsung lewat `https://curreg.github.io/Cheatsheet-Graphify/install.html` dan `https://curreg.github.io/Cheatsheet-Graphify/panduan.html`.

---

## Gambaran Arsitektur & Cara Kerja

Alih-alih mengunggah seluruh folder kode atau mengulang riwayat chat yang panjang (yang cepat menghabiskan limit pesan Claude Free Plan), `graphify` memetakan struktur folder lokal menjadi node dan relasi ringan:

<img width="2752" height="1536" alt="Gemini_Generated_Image_aox195aox195aox1" src="https://github.com/user-attachments/assets/ffd09196-55ec-49bb-8a9b-3fc6f5756ec5" />

---

## Gambaran Tahapan Instalasi (`install.html`)

Ringkasan 5 tahapan setup beserta indikator keberhasilannya. Jalankan di **Windows PowerShell biasa** (bukan ISE, bukan Administrator), urut dari Step 1.

| Step | Perintah Utama di PowerShell | Indikator Berhasil |
|---|---|---|
| **1. Install `uv`** | `irm https://astral.sh/uv/install.ps1 \| iex` (dibungkus `powershell -ExecutionPolicy ByPass -c`) | Setelah PowerShell dibuka ulang, `uv --version` menampilkan versi. `uv` otomatis mengunduh Python 3.12, jadi Python manual tidak diperlukan. |
| **2. Graphify + MCP** | `uv tool install --python 3.12 --force "graphifyy[mcp]"` lalu `uv tool update-shell` | `graphify --help` menampilkan daftar command dan `Get-Command graphify-mcp` menampilkan path `graphify-mcp.exe`. Nama package memakai **dua huruf y** (`graphifyy`). |
| **3. Claude Desktop** | `winget install --id Anthropic.Claude -e` | Claude muncul di Start Menu dan bisa login. Lewati step ini jika sudah terpasang. |
| **4. Koneksi MCP** | Script PowerShell yang **menggabungkan** entry `graphify` ke `claude_desktop_config.json` (backup `.bak` otomatis), lalu restart Claude lewat **system tray → Quit** | Di Claude Desktop (`Settings > Developer > Local MCP servers`), `graphify` tampil dengan status **running**. |
| **5. Diagnostik & Cache** *(opsional)* | Blok diagnostik (`uv --version`, `uv tool list`, dll.) dan `uv cache clean` | Output diagnostik bisa dikirim saat meminta bantuan. Cache unduhan bersih. |

---

## Ringkasan Fitur & Pemisahan Perintah (`panduan.html`)

Seluruh perintah dibagi menjadi dua warna agar tidak tertukar saat digunakan. Alamat folder project cukup diketik sekali di kolom atas halaman, lalu semua perintah dan prompt ikut menyesuaikan.

### 1. Blok Ungu: Windows PowerShell (0 Token)

Dijalankan di dalam folder project:

- `graphify update .` : Memindai folder project pertama kali, atau memperbarui peta setelah ada perubahan file kode. Hanya file yang berubah yang diproses ulang.
- `graphify explain "<nama_kode>"` : Menampilkan penjelasan bagian kode tertentu beserta 20 koneksi utamanya (tambah `--all` untuk melihat semua).
- `graphify path "<kode_A>" "<kode_B>"` : Melacak jalur hubungan terpendek antar dua bagian kode (tambah `--undirected` untuk arah bolak-balik).
- `graphify clone <url_repo>` : Mengunduh repo GitHub ke folder lokal agar siap dipetakan.
- `Start-Process .\graphify-out\graph.html` : Membuka peta visual interaktif di browser, jika file `graph.html` tersedia.

### 2. Blok Abu-Abu (Grey) — Prompt Claude Desktop
* **Cek Arsitektur Awal** : Mengarahkan Claude membaca `graph.json` sebelum meminta file kode spesifik.
* **Cek Efek Samping** : Mengecek modul apa saja yang terdampak sebelum mengubah sebuah fungsi.
* **Simpan Memori (`progress.md`)** : Merangkum obrolan panjang menjadi file Markdown lokal untuk di-scan ulang sebelum membuka `+ New` chat.

---

## Struktur Repository
<img width="1934" height="1086" alt="Gemini_Generated_Image_aox195aox195aox1 (1)" src="https://github.com/user-attachments/assets/67ebc4d2-0ebc-460f-9e0c-f62bc1d99d26" />


## Credit & License

* **Credit:** `graphify powershell to claude desktop` — disusun oleh [Curreg](https://github.com/Curreg).
* **Engine:** Dibangun di atas [safishamsi/graphify](https://github.com/safishamsi/graphify).
* **License:** Proyek dokumentasi ini dirilis di bawah lisensi [MIT License](LICENSE).
