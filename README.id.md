<div align="right">

[English](README.md) · **Bahasa Indonesia**

</div>

# ShopEase v1: versi pertama aplikasi belanja ShopEase

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

ShopEase v1 adalah slicing pertama desain Figma ShopEase, dibuat dengan Flutter 3.3 (Dart 2.18). Layarnya sama, delapan layar dari sambutan dan daftar sampai keranjang, checkout, dan pilihan pembayaran. Versi yang lebih baru dan dirawat ada di [shopease](https://github.com/Rizky28eka/shopease).

**Bentuk produk:** aplikasi seluler Android dan iOS, disimpan sebagai arsip versi pertama.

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

Menyimpan percobaan pertama di samping versi tulis ulang memperlihatkan perubahan kodenya. Repositori ini adalah percobaan pertama itu.

## Fitur

**Layar**
- Sambutan, daftar, dan masuk.
- Beranda, detail produk, dan keranjang.
- Checkout dan pilihan metode pembayaran.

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
| Bahasa dan framework | Flutter, Dart (SDK `>=2.18.2 <3.0.0`) |
| Antarmuka | Google Fonts |

## Pengujian

Belum ada tes proyek. Satu-satunya tes adalah tes counter bawaan `flutter create`, dan tidak sesuai dengan aplikasi ini.

## Status

Versi pertama yang diarsipkan. Pekerjaan baru masuk ke shopease.

## Memulai

### Prasyarat

- Flutter 3.3 (Dart SDK `>=2.18.2 <3.0.0`). Flutter 3.10 ke atas memakai Dart 3, jadi naikkan batas SDK di `pubspec.yaml` dulu bila memakai Flutter terbaru.

### Menjalankan

```bash
git clone https://github.com/Rizky28eka/shopease-v1.git
cd shopease-v1
flutter pub get
flutter run
```

## Penulis

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
