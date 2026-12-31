# Creativilo — SaaS Dashboard Template

Dibuat oleh [Lalu Arif Trasna Ashari](https://github.com/LALUARIFTA) · [Portofolio](https://porto.laluarif.site/)

Dashboard SaaS interaktif, frontend-only (vanilla JavaScript + Vite + Tailwind CSS via CDN).
Semua teks, angka, dan konten halaman diatur lewat file **data** — untuk rebrand/customize tidak perlu menyentuh kode komponen.

## Preview

**[Buka demo Creativilo](https://laluarifta.github.io/creativilo_saas_dashboard/)** — pilih **Analytics** untuk melihat tahapan konversi dan sumber kunjungan.

[![Creativilo SaaS Dashboard Preview](./assets/preview.png)](https://laluarifta.github.io/creativilo_saas_dashboard/)

## Fitur

- 9 halaman: Dashboard, Projects, Analytics, Reports, Store, Outlet, Products, Chat, Log Out
- SPA router sederhana: transisi view + glider sidebar + scroll progress
- Chart SVG interaktif (hover scrub), circular gauge, count-up KPI, toast, global search, modal
- Tanpa backend — semua data statis di `src/data/`

## Struktur Folder

```
creativilo_saas_dashboard/
├── index.html                  # Shell HTML + Tailwind config
├── vite.config.js              # base './' agar siap GitHub Pages
├── package.json
├── .github/workflows/deploy.yml
└── src/
    ├── main.js                 # Composition root + event delegation
    ├── config/
    │   └── app.js              # Branding, profil, rekening, notifikasi
    ├── data/                   # SEMUA konten halaman (edit di sini)
    │   ├── menu.js
    │   ├── dashboard.js
    │   ├── projects.js
    │   ├── analytics.js
    │   ├── reports.js
    │   ├── store.js
    │   ├── outlet.js
    │   ├── products.js
    │   └── chat.js
    ├── core/
    │   ├── router.js           # Pindah menu + glider + scroll progress
    │   ├── state.js            # State mutable bersama
    │   ├── toast.js
    │   └── search.js
    ├── ui/
    │   ├── shell.js            # Kerangka: bezel + kolom + modal + toast
    │   ├── sidebar.js
    │   ├── header.js
    │   ├── rightPanel.js
    │   └── modals.js
    └── views/                  # Satu file render per halaman
        ├── dashboard.js
        ├── projects.js
        ├── analytics.js
        ├── reports.js
        ├── store.js
        ├── outlet.js
        ├── products.js
        ├── chat.js
        └── logout.js
```

## Menjalankan

Gunakan Node.js 24 LTS dan npm agar sesuai dengan versi di GitHub Actions. Dari folder hasil clone yang memuat `package-lock.json`:

```bash
npm ci
npm run dev
```

Buka alamat **Local** yang dicetak Vite, lalu pilih **Analytics** dari sidebar. Tampilan memerlukan akses internet untuk memuat Tailwind CSS dari CDN.

## Build Produksi

```bash
npm run build      # output ke dist/
npm run preview    # pratinjau hasil build
```

## Kustomisasi untuk Pengguna Template

| Yang diubah | File |
|---|---|
| Nama brand, footer, profil, avatar, rekening, notifikasi | `src/config/app.js` |
| Menu, judul, subtitle, icon, hasil pencarian | `src/data/menu.js` |
| KPI, chart revenue, transaksi dashboard | `src/data/dashboard.js` |
| Konten tiap halaman | `src/data/*.js` |
| Warna tema | `tailwind.config` di `index.html` |

### Menambah menu baru

1. Daftarkan di `MENU_META` + `MENU_GROUPS` (`src/data/menu.js`)
2. Buat `src/views/<menu>.js` dengan fungsi `render<Menu>View()`
3. Daftarkan view di `VIEWS` (`src/core/router.js`)

## Deploy ke GitHub Pages

Workflow `.github/workflows/deploy.yml` sudah disiapkan: push ke branch `main` → build otomatis → publish `dist/`.

Aktifkan di repository: **Settings → Pages → Source → GitHub Actions**.

### Menerbitkan salinan sendiri

Pilih **Fork**, lalu klon repositori milikmu dan aktifkan workflow di tab **Actions**. Periksa `git remote -v` sebelum melakukan push: `origin` harus menunjuk ke fork tersebut, bukan ke repositori contoh.

Jalankan **Deploy to GitHub Pages** di tab **Actions** atau kirim perubahan ke `main`. Setelah deployment berhasil, buka **Settings → Pages → Visit site**. Vite memakai jalur aset relatif sehingga situs dapat dipasang di bawah nama repositori salinan.

