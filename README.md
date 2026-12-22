<div align="right">

**English** · [Bahasa Indonesia](README.id.md)

</div>

# ShopEase v1: first version of the ShopEase shopping app

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

ShopEase v1 is the first slicing of the ShopEase Figma design, made on Flutter 3.3 (Dart 2.18). It has the same eight screens, from welcome and register to cart, checkout and payment selection. The newer, maintained version lives in [shopease](https://github.com/Rizky28eka/shopease).

**Product form:** a mobile app for Android and iOS, kept as an archive of the first version.

## Table of contents

- [Background](#background)
- [Features](#features)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Testing](#testing)
- [Status](#status)
- [Getting started](#getting-started)
- [Author](#author)

## Background

Keeping the first attempt next to the rewrite shows how the code changed. This repository is that first attempt.

## Features

**Screens**
- Welcome, register and login.
- Home, product detail and cart.
- Checkout and payment method selection.

## Architecture

```mermaid
flowchart LR
    U["User"] --> S["Flutter screens"]
    S --> W["Shared widgets and theme"]
    S --> D["Sample data in Dart<br/>no back end"]
```

## Tech stack

| Layer | Technology |
| --- | --- |
| Language and framework | Flutter, Dart (SDK `>=2.18.2 <3.0.0`) |
| Interface | Google Fonts |

## Testing

No project tests yet. The only test is the counter test that `flutter create` generates, and it does not match this app.

## Status

Archived first version. New work goes to shopease.

## Getting started

### Requirements

- Flutter 3.3 (Dart SDK `>=2.18.2 <3.0.0`). Flutter 3.10 and newer ship Dart 3, so raise the SDK constraint in `pubspec.yaml` first to build with a current Flutter.

### Run

```bash
git clone https://github.com/Rizky28eka/shopease-v1.git
cd shopease-v1
flutter pub get
flutter run
```

## Author

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
