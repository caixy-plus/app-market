<div align="center">

<img src="assets/icon/app_icon.png" width="110" alt="AppHub" />

<h1>AppHub (App Market)</h1>

<p><strong>Cross-Platform Flutter App Store Client for Desktop, Mobile &amp; Web</strong></p>

<p>Browse curated apps by category, inspect version histories and ratings, manage installations, and interact with integrated platform AI services across Android, iOS, macOS, Windows, Linux, and Web.</p>

<p>
  <a href="https://github.com/caixy-plus/app-market/releases/latest"><img src="https://img.shields.io/github/v/release/caixy-plus/app-market?style=flat-square&label=Release&color=blue" alt="Latest Release" /></a>
  <img src="https://img.shields.io/badge/Platforms-Android%20%7C%20iOS%20%7C%20macOS%20%7C%20Windows%20%7C%20Linux%20%7C%20Web-555555?style=flat-square" alt="Platforms" />
  <img src="https://img.shields.io/badge/Stack-Flutter_%2B_Provider_%2B_Dio-02569B?style=flat-square" alt="Flutter + Provider + Dio" />
</p>

<p>
  <strong>English</strong> ·
  <a href="README.zh-CN.md">简体中文</a>
</p>

<p>
  <a href="#highlights">Highlights</a> ·
  <a href="#download--install">Download</a> ·
  <a href="#quick-start">Quick Start</a> ·
  <a href="#for-developers">For Developers</a>
</p>

</div>

---

## Highlights

- **Category Discovery & Search** — Browse catalog categories, search apps by keyword, and sort or filter available packages effortlessly.
- **App Details, Ratings & Reviews** — View detailed release notes, version histories, community star ratings, and submit reviews for installed apps.
- **One-Click Install & Manage** — Download and launch or manage app installations directly from the unified store interface (`open_filex`, `permission_handler`).
- **Seamless Auth & Auto Token Refresh** — Includes login, registration, and profile management backed by Dio interceptors that automatically refresh tokens on `401` responses.
- **Built-in AI Assistant Chat** — Connects to the platform's unified LLM API for in-app discovery help and Q&A.

---

## Download & Install

Prebuilt multi-platform releases are published on [GitHub Releases](https://github.com/caixy-plus/app-market/releases):

| Platform | Package | Download |
| :--- | :--- | :--- |
| **Android** | `.apk` (`app-market-android.apk`) | [Latest Release](https://github.com/caixy-plus/app-market/releases/latest) |
| **macOS** | `.dmg` (`app-market-macos.dmg`) | [Latest Release](https://github.com/caixy-plus/app-market/releases/latest) |
| **Windows** (x64) | `.msi` (`app-market-windows.msi`) | [Latest Release](https://github.com/caixy-plus/app-market/releases/latest) |
| **Web** | Static bundle `.zip` (`app-market-web.zip`) | [Latest Release](https://github.com/caixy-plus/app-market/releases/latest) |

---

## Quick Start

### Run from Source (`Flutter 3.19+`, `Dart ^3.10.1`)

```bash
# 1. Clone the repository and install dependencies
git clone https://github.com/caixy-plus/app-market.git
cd app-market
flutter pub get

# 2. Point lib/config/app_config.dart to your backend endpoint if self-hosting

# 3. Launch on your target device
flutter run              # auto-selects available device
flutter run -d macos     # or android | ios | windows | chrome
```

> [!TIP]
> Update `baseUrl`, timeout thresholds, and pagination defaults in [`lib/config/app_config.dart`](lib/config/app_config.dart) when targeting a local or self-hosted backend server.

---

## For Developers

<details>
<summary><b>Tech Stack &amp; Project Structure</b></summary>

- **Framework**: Flutter (`Dart ^3.10.1`)
- **State & Networking**: `provider`, `dio` (with automatic Refresh Token retry)
- **Persistence & Media**: `shared_preferences`, `cached_network_image`, `shimmer`

```text
app-market/
├── lib/
│   ├── api/               # api_client.dart (Dio + token refresh) & mock_data.dart
│   ├── config/            # app_config.dart (API endpoint & timeout configuration)
│   ├── models/            # App, user, review & category domain models
│   ├── providers/         # Provider state stores
│   └── screens/           # Home, AppList, AppDetail, Login, Profile & AI Chat screens
├── test/                  # Unit & widget tests
└── integration_test/      # End-to-end Flutter integration tests
```

</details>

<details>
<summary><b>Build &amp; Test Commands</b></summary>

```bash
# Build release artifacts
flutter build apk --release
flutter build ios --release
flutter build macos --release
flutter build windows --release
flutter build web --release --no-web-resources-cdn

# Run unit and integration tests
flutter test
flutter test integration_test/app_test.dart
```

</details>

---

## Community

- Feedback, bug reports, and ideas: [GitHub Issues](https://github.com/caixy-plus/app-market/issues) · [Releases](https://github.com/caixy-plus/app-market/releases)
- Pull requests are welcome!
