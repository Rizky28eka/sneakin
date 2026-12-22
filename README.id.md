<div align="right">

[English](README.md) · **Bahasa Indonesia**

</div>

# Sneakin: detail sneaker dan checkout

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

Sneakin adalah toko sneaker dua layar. Halaman produk menampilkan sepatu, ukuran, dan harga dengan Add to bag, dan halaman checkout memuat isi keranjang dengan ukuran dan harga tiap item.

**Bentuk produk:** aplikasi Flutter kecil. Ini studi UI, bukan toko sungguhan.

## Daftar isi

- [Latar belakang](#latar-belakang)
- [Fitur](#fitur)
- [Arsitektur](#arsitektur)
- [Tech stack](#tech-stack)
- [Pengujian](#pengujian)
- [Status](#status)
- [Memulai](#memulai)
- [Penulis](#penulis)

## Latar belakang

Proyek ini berfokus pada satu halaman produk yang dibuat dengan baik, dengan gambar besar, pilihan ukuran, dan jalan cepat ke keranjang.

## Fitur

**Toko**
- Halaman sneaker dengan pilihan ukuran dan Add to bag.
- Halaman checkout berisi ukuran dan harga tiap item.

## Arsitektur

```mermaid
flowchart LR
    U["Pengguna"] --> S["Layar Flutter"]
    S --> W["Widget dan tema bersama"]
    S --> D["Data contoh di Dart<br/>tanpa back end"]
```

## Tech stack

| Lapisan | Teknologi |
| --- | --- |
| Bahasa dan framework | Flutter, Dart (SDK `>=3.1.0 <4.0.0`) |
| Antarmuka | Google Fonts |

## Pengujian

Belum ada tes proyek.

## Status

Proyek slicing UI untuk latihan dan portofolio. Layar memakai data contoh statis: tidak ada back end, login sungguhan, atau pembayaran, dan kodenya belum siap produksi.

## Memulai

### Prasyarat

- Flutter 3.13 atau rilis 3.x yang lebih baru (Dart SDK `>=3.1.0 <4.0.0`)

### Menjalankan

```bash
git clone https://github.com/Rizky28eka/sneakin.git
cd sneakin
flutter pub get
flutter run
```

## Penulis

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
