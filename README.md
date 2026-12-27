# Buku Kas

[![HTML](https://img.shields.io/badge/HTML5-static-orange)](https://developer.mozilla.org/docs/Web/HTML)
[![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-yellow)](https://developer.mozilla.org/docs/Web/JavaScript)
[![Storage](https://img.shields.io/badge/Storage-localStorage-blue)](https://developer.mozilla.org/docs/Web/API/Window/localStorage)

> A lightweight, browser-based cash book for recording income, expenses, and the running balance.

**Language / Bahasa:** English | [Bahasa Indonesia](#bahasa-indonesia)

## Overview

Buku Kas is a single-page cash-recording application. It helps users record incoming and outgoing transactions, set an opening balance, and review the resulting balance and transaction history.

The application is built as a single HTML file with embedded CSS and JavaScript. Transaction data is stored in the browser's `localStorage`; there is no server-side database or account system in this repository.

## Features

- Set and update the opening cash balance.
- Record income and expense transactions.
- Add a transaction date, description, optional receipt/reference number, and amount.
- View total income, total expenses, net movement, and remaining balance.
- Review transaction history with a running balance.
- Delete a transaction.
- Currency formatting using Indonesian Rupiah (IDR).
- Responsive, mobile-oriented interface with a bottom-sheet transaction form.
- Data persistence through browser `localStorage`.

## Technology

- HTML5
- CSS3
- Vanilla JavaScript
- Browser Web Storage API (`localStorage`)
- Google Fonts: Manrope and Inter

No framework, package manager, build tool, or external backend is required.

## Run locally

1. Clone the repository.
2. Open `index.html` in a modern browser.

For a local web server, run:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Data and privacy

The application stores data in the current browser origin using these local storage keys:

- `buku-kas-transaksi`
- `buku-kas-awal`

Important limitations:

- Data is local to the browser and device profile.
- There is no automatic cloud backup or synchronization.
- Opening the site under a different origin (for example, a different domain or local port) may show a separate, empty data set.
- Clearing browser site data can remove the saved transactions.
- This repository does not implement user accounts or server-side access control.

Export or backup important records separately before clearing browser data or changing devices.

## Project structure

```text
.
└── index.html    # Complete application: markup, styles, and JavaScript
```

## Deployment

The application can be hosted as a static website. Upload `index.html` to the root of a static hosting provider such as GitHub Pages, Netlify, Cloudflare Pages, or Vercel.

No environment variables or database provisioning are required.

## Security notes

This is a local record-keeping tool, not an accounting system with server-side audit trails. Anyone with access to the same browser profile may be able to view or alter its local data. Do not treat localStorage as encrypted or as a secure backup.

---

# Bahasa Indonesia

## Ringkasan

Buku Kas adalah aplikasi pencatatan keuangan sederhana berbasis browser. Aplikasi ini membantu mencatat uang masuk dan keluar, mengatur saldo awal, serta melihat saldo akhir dan riwayat transaksi.

Aplikasi dibuat dalam satu file HTML yang berisi markup, CSS, dan JavaScript. Data disimpan di `localStorage` browser, bukan di database server.

## Fitur

- Mengatur dan mengubah saldo kas awal.
- Mencatat transaksi uang masuk dan uang keluar.
- Menyimpan tanggal, keterangan, nomor nota/referensi opsional, dan nominal.
- Menampilkan total pemasukan, pengeluaran, selisih bersih, dan saldo tersisa.
- Melihat riwayat transaksi beserta saldo berjalan.
- Menghapus transaksi.
- Format mata uang Rupiah (IDR).
- Antarmuka responsif dengan formulir transaksi berbentuk bottom sheet.
- Penyimpanan data melalui `localStorage`.

## Teknologi

- HTML5
- CSS3
- Vanilla JavaScript
- Browser Web Storage API (`localStorage`)
- Google Fonts: Manrope dan Inter

Tidak membutuhkan framework, package manager, build tool, backend, atau database eksternal.

## Menjalankan secara lokal

1. Clone repository.
2. Buka `index.html` menggunakan browser modern.

Atau jalankan static web server:

```bash
python -m http.server 8000
```

Buka `http://localhost:8000`.

## Penyimpanan data

Data disimpan pada browser dan origin yang sedang digunakan melalui key:

- `buku-kas-transaksi`
- `buku-kas-awal`

Perlu diperhatikan:

- Data tersimpan secara lokal pada browser dan profil perangkat.
- Tidak ada backup cloud atau sinkronisasi otomatis.
- Domain atau port yang berbeda dapat memiliki penyimpanan yang berbeda.
- Menghapus data situs pada browser dapat menghapus transaksi.
- Repository ini tidak menyediakan akun pengguna atau kontrol akses di server.

Cadangkan catatan penting secara terpisah sebelum menghapus data browser atau berpindah perangkat.

## Struktur proyek

```text
.
└── index.html    # Seluruh aplikasi: markup, CSS, dan JavaScript
```

## Deployment

Website dapat di-host sebagai situs statis melalui GitHub Pages, Netlify, Cloudflare Pages, atau Vercel. Letakkan `index.html` di root direktori publikasi.

Tidak membutuhkan environment variable maupun database.

## Catatan keamanan

Aplikasi ini merupakan alat pencatatan lokal, bukan sistem akuntansi dengan audit trail di server. Orang yang memiliki akses ke profil browser yang sama berpotensi melihat atau mengubah data lokal. `localStorage` bukan penyimpanan terenkripsi dan bukan pengganti backup.
