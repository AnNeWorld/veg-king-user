# 🥦 Veg King - Fresh Vegetables & Grocery Delivery App

[![Flutter](https://img.shields.io/badge/Flutter-v3.8+-02569B?logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-v3.8+-0175C2?logo=dart&logoColor=white)](https://dart.dev)
[![State Management](https://img.shields.io/badge/State_Management-Riverpod_2.5-blueviolet)](https://riverpod.dev)
[![Architecture](https://img.shields.io/badge/Architecture-Clean_Architecture-brightgreen)](https://blog.cleancoder.com/)
[![License](https://img.shields.io/badge/License-Private-red)](#)

**Veg King** is a high-performance, cross-platform mobile e-commerce application built with **Flutter & Dart**, dedicated to on-demand ordering and delivery of fresh vegetables and groceries. Designed with **Clean Architecture** and robust state management powered by **Riverpod**, the app delivers an intuitive user experience with real-time cart synchronization, location-based address selection, OTP authentication, multi-language localization, and secure online payments via Razorpay.

---

## 📱 Features

- 🔐 **Authentication & Security**:
  - Secure phone-based OTP authentication with `pinput`.
  - Token-based session management (`shared_preferences`) with automated 401 unauthorization auto-logout.
  
- 🛒 **Store & Product Catalog**:
  - Dynamic category listing & staggered product grid view.
  - Real-time product search, filtering, and detailed product specifications.
  - Image precaching and shimmer placeholder animations for smooth image rendering.

- 🛍️ **Cart & Wishlist Management**:
  - Reactive cart state with instant price, discount, and delivery fee calculation.
  - Wishlist toggle with persistent favorite products.

- 📍 **Location & Delivery**:
  - Real-time GPS location detection using `geolocator` & reverse geocoding via `geocoding` for seamless address input.
  - Multi-address management (Home, Work, Other).

- 💳 **Checkout & Payment Gateway**:
  - Seamless in-app payment integration with **Razorpay SDK**.
  - Cash on Delivery (COD) and multiple online payment modes.
  - Detailed order confirmation and invoice breakdown.

- 📦 **Order Tracking & History**:
  - Active and past order status tracking (Placed, Confirmed, Shipped, Delivered, Cancelled).
  - Re-order functionality and detailed order summaries.

- 🌐 **Localization & Offline Handling**:
  - Multi-language localization support (`intl` & `l10n`).
  - Network connectivity monitoring (`connectivity_plus`) with an automatic offline fallback screen.

---

## 🏗️ Architecture & Tech Stack

The project strictly follows **Clean Architecture** principles, maintaining a decoupled, scalable, and testable codebase:

```
lib/
├── core/                  # App-wide shared components, utilities, and configurations
│   ├── network/           # Dio HTTP client, interceptors, error handling, network provider
│   ├── router/            # GoRouter configuration, route definitions, auth guards
│   ├── theme/             # Global themes, color palettes, text styles
│   └── widgets/           # Reusable UI widgets (loaders, buttons, offline screens)
├── data/                  # Data Layer: APIs, models, data sources, and repository implementations
│   ├── datasources/       # Remote and local data sources (REST API / SharedPreferences)
│   ├── models/            # Freezed & JSON serializable data models
│   └── repositories/      # Repository implementation connecting data to domain
├── domain/                # Domain Layer: Business logic, entities, repository contracts
│   ├── entities/          # Core business entities
│   └── repositories/      # Abstract repository interfaces
├── l10n/                  # Localization (arb files, generated AppLocalizations)
└── presentation/          # Presentation Layer: UI screens, Riverpod state providers, widgets
    ├── providers/         # Riverpod Notifiers, StateProviders, and AsyncNotifiers
    └── screens/           # Modular screens (auth, home, cart, checkout, orders, profile)
```

### Key Libraries & Packages
| Category | Technology |
| :--- | :--- |
| **Framework** | Flutter (Dart SDK ^3.8.0) |
| **State Management** | Riverpod 2.5 (`hooks_riverpod`, `flutter_riverpod`, `flutter_hooks`) |
| **Networking** | Dio with `pretty_dio_logger` & custom interceptors |
| **Routing** | GoRouter (declarative deep linking & navigation) |
| **Data Serialization** | Freezed & Json Serializable |
| **Payment Gateway** | Razorpay Flutter |
| **Location & Maps** | Geolocator & Geocoding |
| **UI Components** | Google Fonts, Shimmer, CachedNetworkImage, Staggered Grid |
| **Storage & Config** | SharedPreferences, Flutter Dotenv |
| **Connectivity** | Connectivity Plus |

---

## 🚀 Getting Started

### Prerequisites
- [Flutter SDK](https://docs.flutter.dev/get-started/install) (version 3.8.0 or higher)
- [Dart SDK](https://dart.dev/get-dart)
- Android Studio / Xcode for device simulation and deployment

### Installation

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd "veg king user/riverpod_project"
   ```

2. **Configure Environment Variables:**
   Create a `.env` file in the root directory:
   ```env
   BASE_URL=https://your-api-endpoint.com/api/
   RAZORPAY_KEY=rzp_test_xxxxxxxxxxxxx
   ```

3. **Install Dependencies:**
   ```bash
   flutter pub get
   ```

4. **Generate Code (if needed):**
   ```bash
   dart run build_runner build --delete-conflicting-outputs
   ```

5. **Run the App:**
   ```bash
   flutter run
   ```

---

## 🎨 UI Guidelines

- **Standard Sizing**: Keep UI components standard and compact to prevent unnecessary vertical scrolling.
- **Responsiveness**: Support diverse screen densities and resolutions gracefully.
- **Theme Consistency**: Utilize predefined `AppTheme` colors and typography without hardcoded ad-hoc styles.

---

## 📄 License
This project is proprietary and confidential. Unauthorized copying, distribution, or modification is strictly prohibited.       