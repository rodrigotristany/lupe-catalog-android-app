# LUPE — Mobile Catalog App

Mobile app version for the LUPE handmade crafts catalog. Built with **Kotlin Multiplatform (KMP)** for Android-first, with future iOS support planned.

## Tech Stack

| Attribute | Value |
|---|---|
| Framework | Kotlin Multiplatform Mobile (KMP) |
| Language | Kotlin |
| UI Layer | Jetpack Compose (Android); Compose Multiplatform (future iOS UI) |
| Architecture | MVVM + Clean Architecture (feature-based) |
| Networking | Ktor Client |
| Local Database | SQLDelight (Room on Android) |
| State Management | StateFlow / SharedFlow + ViewModel + Compose `collectAsStateWithLifecycle` |
| DI | Koin |
| Serialization | Kotlinx Serialization |
| Image Loading | Coil (Compose) |
| Testing | JUnit + MockK + Turbine (for flows) |
| Min Android SDK | API 24 (Android 7.0 Nougat) |
| Target Android SDK | API 34 (Android 14) |

## Features (V1)

- **Catalog browsing** — Product grid with category filtering, search, and infinite scroll
- **Product details** — Full product view with hero image, description, and cart action
- **Local cart** — Persistent cart with quantity controls and swipe-to-delete
- **WhatsApp checkout** — Pre-formatted order message shared through WhatsApp
- **Offline support** — Cached products/categories/settings with offline banner
- **Localization** — Spanish (es) for V1

## Project Structure

```
composeApp/
├── build.gradle.kts
├── src/
│   ├── commonMain/
│   │   └── kotlin/io/rodrigo/lupe/
│   │       ├── LupeApp.kt                    # Compose Multiplatform entry point
│   │       ├── di/                           # Koin modules
│   │       ├── domain/
│   │       │   ├── model/                    # Product, Category, CartItem, Settings
│   │       │   ├── repository/               # CatalogRepository interface
│   │       │   └── usecase/                  # Business rules
│   │       ├── data/
│   │       │   ├── local/                    # SQLDelight database + DAOs
│   │       │   │   └── database/
│   │       │   ├── remote/                   # Ktor ApiService + DTOs
│   │       │   ├── mapper/                   # DTO → domain conversion
│   │       │   └── CatalogRepositoryImpl.kt
│   │       ├── presentation/
│   │       │   ├── theme/                    # Colors, typography, Theme
│   │       │   ├── components/               # Reusable UI components
│   │       │   ├── navigation/               # LupeNavHost
│   │       │   ├── catalog/
│   │       │   ├── productdetail/
│   │       │   └── cart/
│   │       └── util/                         # Resource, NetworkExtensions, ImageUrlBuilder
│   ├── androidMain/
│   │   ├── kotlin/io/rodrigo/lupe/
│   │   │   ├── MainActivity.kt
│   │   │   └── di/AndroidModule.kt
│   │   └── res/
│   ├── iosMain/
│   │   └── kotlin/io/rodrigo/lupe/IOSApp.kt
│   └── test/
│       ├── commonTest/                       # Shared unit tests
│       └── androidTest/                      # Android instrumented tests
├── build.gradle.kts
└── src/
```

## Backend Integration

The app consumes the same public API endpoints used by the React frontend:

- `GET /api/v1/categories`
- `GET /api/v1/products`
- `GET /api/v1/products/{id}`
- `GET /api/v1/settings`

Base URLs are injected at build time using Gradle build config fields:

- `LUPE_API_BASE_URL` — API base URL
- `LUPE_MEDIA_BASE_URL` — media/assets base URL

## Architecture

- **MVVM + Clean Architecture** with feature-based packages.
- **Domain layer** contains pure Kotlin models, repository interfaces, and use cases.
- **Data layer** contains SQLDelight local database, Ktor remote API, and mappers.
- **Presentation layer** uses ViewModels + StateFlow with Compose UI.
- **Dependency injection** via Koin modules wired in `di/`.

### UI State Pattern

Each screen has a corresponding `UiState` sealed class:

```kotlin
sealed interface CatalogUiState {
    data object Loading : CatalogUiState
    data class Success(val products, val categories) : CatalogUiState
    data class Error(val message) : CatalogUiState
    data object Offline : CatalogUiState
}
```

## Offline & Caching

- Product list, category list, and settings are cached in SQLDelight.
- Cart is persisted locally for the lifetime of the app.
- Cache TTL is 1 hour by default.
- When offline, cached data is shown with a "Sin conexión — Datos locales" banner.

## Build & Run

### Prerequisites

- Android Studio Iguana+ or latest stable
- JDK 17
- Kotlin 1.9.x+
- AGP 8.x
- Compose Compiler 1.5.x+

### Build

```bash
./gradlew assembleDebug
```

### Run Tests

```bash
./gradlew test
```

## Notes

- V1 targets **Android only**; `iosMain` is scaffolded but not yet shipped.
- **Spanish-only** for V1; future i18n can introduce a `StringProvider`.
- Pull-to-refresh and infinite scroll pagination are supported on the catalog list.
- WhatsApp number is loaded from `Settings` via `/api/v1/settings`.
