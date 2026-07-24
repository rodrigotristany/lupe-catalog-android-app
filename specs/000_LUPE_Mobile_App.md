# LUPE — Kotlin Multiplatform Mobile App Technical Specification

**Version 1.0 — July 2026**
**Repository:** `lupe-catalog-frontend` (this document lives alongside the existing React frontend)

---

## 1. Overview

This document specifies a **companion mobile client** for the existing LUPE handmade crafts catalog. The app targets Android first, with iOS planned for a later stage. It is a **read-only client-facing** application: customers browse products, view details, manage a local cart, and complete purchases via WhatsApp. There is **no admin functionality** in this app.

An AI coding agent should be able to build the entire mobile app from this document.

| Attribute | Value |
|---|---|
| Framework | Kotlin Multiplatform (KMP) |
| Language | Kotlin |
| UI Layer | Jetpack Compose (Android); Compose Multiplatform (shared logic, future iOS UI) |
| Architecture | MVVM + Clean Architecture (feature-based) |
| Networking | Ktor Client |
| Local Database | SQLDelight (Room on Android) |
| State Management | StateFlow / SharedFlow + ViewModel (Compose `collectAsState`) |
| DI | Koin |
| Serialization | Kotlinx Serialization |
| Image Loading | Coil (Compose) |
| i18n | Inline strings (Spanish only in V1) |
| Testing | JUnit + MockK + Turbine (for flows) |
| Min Android SDK | API 24 (Android 7.0 Nougat) |
| Target Android SDK | API 34 (Android 14) |
| Min iOS Target | N/A (V1 Android only) |

---

## 2. Project Structure

```
lupe-mobile/
├── build.gradle.kts            # Root build file
├── gradle.properties
├── settings.gradle.kts
├── composeApp/
│   ├── build.gradle.kts
│   ├── src/
│   │   ├── commonMain/
│   │   │   └── kotlin/
│   │   │       └── io/rodrigo/lupe/
│   │   │           ├── LupeApp.kt                    # Compose Multiplatform entry
│   │   │           ├── di/                           # Koin modules
│   │   │           ├── domain/                       # Pure business logic
│   │   │           │   ├── model/
│   │   │           │   │   ├── Product.kt
│   │   │           │   │   ├── Category.kt
│   │   │           │   │   ├── CartItem.kt
│   │   │           │   │   └── Settings.kt
│   │   │           │   ├── repository/
│   │   │           │   │   └── CatalogRepository.kt
│   │   │           │   └── usecase/
│   │   │           │       ├── GetProducts.kt
│   │   │           │       ├── GetProduct.kt
│   │   │           │       ├── GetCategories.kt
│   │   │           │       ├── GetSettings.kt
│   │   │           │       ├── SearchProducts.kt
│   │   │           │       ├── AddToCart.kt
│   │   │           │       ├── RemoveFromCart.kt
│   │   │           │       ├── UpdateCartQuantity.kt
│   │   │           │       ├── ClearCart.kt
│   │   │           │       └── GetCartItems.kt
│   │   │           ├── data/
│   │   │           │   ├── local/
│   │   │           │   │   ├── database/
│   │   │           │   │   │   ├── LupeDatabase.kt
│   │   │           │   │   │   ├── CartDao.kt
│   │   │           │   │   │   ├── ProductCacheDao.kt
│   │   │           │   │   │   └── Converters.kt
│   │   │           │   │   └── dao/
│   │   │           │   ├── remote/
│   │   │           │   │   ├── dto/
│   │   │           │   │   │   ├── ProductDto.kt
│   │   │           │   │   │   ├── CategoryDto.kt
│   │   │           │   │   │   └── SettingsDto.kt
│   │   │           │   │   └── ApiService.kt
│   │   │           │   ├── mapper/
│   │   │           │   │   └── ProductMapper.kt
│   │   │           │   └── CatalogRepositoryImpl.kt
│   │   │           ├── presentation/
│   │   │           │   ├── theme/
│   │   │           │   │   └── Theme.kt
│   │   │           │   ├── components/
│   │   │           │   │   ├── ProductCard.kt
│   │   │           │   │   ├── CategoryPill.kt
│   │   │           │   │   ├── CartItemRow.kt
│   │   │           │   │   ├── SearchBar.kt
│   │   │           │   │   └── LoadingShimmer.kt
│   │   │           │   ├── catalog/
│   │   │           │   │   ├── CatalogViewModel.kt
│   │   │           │   │   ├── CatalogScreen.kt
│   │   │           │   │   └── CatalogUiState.kt
│   │   │           │   ├── productdetail/
│   │   │           │   │   ├── ProductDetailViewModel.kt
│   │   │           │   │   ├── ProductDetailScreen.kt
│   │   │           │   │   └── ProductDetailUiState.kt
│   │   │           │   └── cart/
│   │   │           │       ├── CartViewModel.kt
│   │   │           │       ├── CartScreen.kt
│   │   │           │       └── CartUiState.kt
│   │   │           │   └── navigation/
│   │   │           │       └── LupeNavHost.kt
│   │   │           └── util/
│   │   │               ├── Resource.kt
│   │   │               ├── NetworkExtensions.kt
│   │   │               └── ImageUrlBuilder.kt
│   │   ├── androidMain/
│   │   │   ├── kotlin/io/rodrigo/lupe/
│   │   │   │   ├── MainActivity.kt
│   │   │   │   └── di/
│   │   │   │       └── AndroidModule.kt
│   │   │   └── res/
│   │   │       ├── values/
│   │   │       │   ├── strings.xml
│   │   │       │   └── styles.xml
│   │   │       └── mipmap-*/
│   │   ├── iosMain/
│   │   │   └── kotlin/io/rodrigo/lupe/
│   │   │       └── IOSApp.kt
│   │   └── test/
│   │       ├── commonTest/
│   │       │   └── kotlin/io/rodrigo/lupe/
│   │       │       ├── domain/usecase/
│   │       │       │   ├── GetProductsTest.kt
│   │       │       │   ├── AddToCartTest.kt
│   │       │       │   └── SearchProductsTest.kt
│   │       │       ├── data/
│   │       │       │   ├── CartRepositoryTest.kt
│   │       │       │   └── CatalogRepositoryImplTest.kt
│   │       │       └── presentation/
│   │       │           ├── CatalogViewModelTest.kt
│   │       │           ├── ProductDetailViewModelTest.kt
│   │       │           └── CartViewModelTest.kt
│   │       └── androidTest/
│   │           └── ...              # Instrumented (optional, not required)
└── gradle/
    └── wrapper/
```

---

## 3. Environment & API Configuration

### 3.1 Backend Base URL

The mobile app connects to the existing LUPE backend. Base URL is injected at build time via a Gradle build config field.

| Build Config Field | Default | Description |
|---|---|---|
| `LUPE_API_BASE_URL` | `http://10.0.2.2:8000/api/v1` | Backend API base URL (Android emulator alias for localhost) |
| `LUPE_MEDIA_BASE_URL` | `http://10.0.2.2:8000/media` | Base URL for product images |

### 3.2 Network Security

- Debug builds allow cleartext HTTP to `10.0.2.2` (local dev backend).
- Release builds must use HTTPS.
- Certificate pinning is **out of scope** for V1.

### 3.3 API Contract (Shared with React Frontend)

The mobile app consumes the **same public endpoints** as the React frontend. No backend changes are required.

| Endpoint | Method | Description |
|---|---|---|
| `/categories` | GET | List all product categories |
| `/products` | GET | List products (supports query params: `category_id`, `search`, `page`, `page_size`) |
| `/products/{id}` | GET | Single product detail |
| `/settings` | GET | Store settings (includes `whatsapp_number`, `store_name`, etc.) |

---

## 4. Data Layer

### 4.1 Domain Models (`domain/model/`)

Pure Kotlin data classes with no Android/iOS dependencies.

```kotlin
data class Product(
    val id: Int,
    val nameEs: String,
    val descriptionEs: String,
    val price: Double,
    val primaryImage: String?,
    val categoryId: Int?,
    val categoryName: String?,
    val isActive: Boolean
)

data class Category(
    val id: Int,
    val nameEs: String,
    val descriptionEs: String?
)

data class CartItem(
    val productId: Int,
    val nameEs: String,
    val price: Double,
    val primaryImage: String?,
    val quantity: Int
)

data class Settings(
    val storeName: String,
    val whatsappNumber: String,
    val currency: String = "$"
)
```

### 4.2 Remote Data Source (`data/remote/`)

**Ktor Client** is used for all HTTP calls. Implemented in `commonMain`.

```kotlin
interface ApiService {
    suspend fun getCategories(): List<CategoryDto>
    suspend fun getProducts(params: Map<String, String>): List<ProductDto>
    suspend fun getProduct(id: Int): ProductDto
    suspend fun getSettings(): SettingsDto
}
```

### 4.3 DTOs (`data/remote/dto/`)

DTOs mirror the API JSON shape exactly and are mapped to domain models.

```kotlin
@Serializable
data class ProductDto(
    val id: Int,
    @SerialName("name_es") val nameEs: String,
    @SerialName("description_es") val descriptionEs: String,
    val price: String,           // API returns decimal string
    @SerialName("primary_image") val primaryImage: String?,
    @SerialName("category_id") val categoryId: Int?,
    @SerialName("category_name") val categoryName: String?,
    @SerialName("is_active") val isActive: Boolean
)
```

### 4.4 Local Database (SQLDelight)

SQLDelight generates type-safe Kotlin APIs from `.sq` files. On Android, it compiles to Room.

**Database file:** `data/local/database/LupeDatabase.sq`

```sql
-- CART table (single-user, simple)
CREATE TABLE cart_item (
    product_id INTEGER NOT NULL PRIMARY KEY,
    name_es TEXT NOT NULL,
    price REAL NOT NULL,
    primary_image TEXT,
    quantity INTEGER NOT NULL
);

-- PRODUCT_CACHE table (offline catalog snapshot)
CREATE TABLE product_cache (
    id INTEGER NOT NULL PRIMARY KEY,
    json TEXT NOT NULL,
    cached_at INTEGER NOT NULL
);

-- SETTINGS cache (single row)
CREATE TABLE app_settings (
    id INTEGER NOT NULL PRIMARY KEY DEFAULT 1,
    json TEXT NOT NULL,
    cached_at INTEGER NOT NULL
);
```

### 4.5 Offline Strategy

1. **First launch / no cached data:** Show loading → fetch from API → cache to SQLDelight → display.
2. **Subsequent launches (network available):** Fetch from API, update cache, emit new data.
3. **Offline mode:** Read from local cache. Product list, category list, and product detail are served from cache. Show a banner: "Sin conexión — Datos locales".
4. **Cache invalidation:** Simple time-based TTL (default 1 hour for product cache). No complex sync.

---

## 5. Presentation Layer (MVVM)

### 5.1 Screen Organization

Each feature (Catalog, ProductDetail, Cart) lives in its own package with three files:

- `{Feature}Screen.kt` — UI composables only
- `{Feature}ViewModel.kt` — ViewModel exposing `StateFlow<UiState>`
- `{Feature}UiState.kt` — sealed class representing all UI states

### 5.2 UiState Pattern

```kotlin
sealed interface CatalogUiState {
    data object Loading : CatalogUiState
    data class Success(val products: List<Product>, val categories: List<Category>) : CatalogUiState
    data class Error(val message: String) : CatalogUiState
    data object Offline : CatalogUiState
}
```

Screens collect state via:

```kotlin
val uiState by viewModel.uiState.collectAsStateWithLifecycle()
```

### 5.3 ViewModel Pattern

```kotlin
class CatalogViewModel(
    private val getProducts: GetProducts,
    private val getCategories: GetCategories
) : ViewModel() {

    private val _uiState = MutableStateFlow<CatalogUiState>(CatalogUiState.Loading)
    val uiState: StateFlow<CatalogUiState> = _uiState.asStateFlow()

    init {
        loadInitialData()
    }

    fun onRefresh() {
        viewModelScope.launch {
            loadInitialData(forceRefresh = true)
        }
    }

    private suspend fun loadInitialData(forceRefresh: Boolean = false) {
        _uiState.value = CatalogUiState.Loading
        val categoriesResult = getCategories(forceRefresh)
        val productsResult = getProducts(forceRefresh = forceRefresh)

        // Combine results into a single UI state
        // ...
    }
}
```

### 5.4 Navigation

A simple `LupeNavHost` composable manages a `MutableState<Screen>` inside the ViewModel (or a shared `NavController` wrapper). For V1, a sealed class `Screen` with string routes is sufficient.

```kotlin
sealed class Screen(val route: String) {
    data object Catalog : Screen("catalog")
    data class ProductDetail(val productId: Int) : Screen("product/{productId}")
    data object Cart : Screen("cart")
}
```

---

## 6. Key Features

### 6.1 Catalog Screen

- Horizontal scrollable Category pills (chips) at the top
- Product grid (2 columns on phones, adaptive on tablets)
- Pull-to-refresh
- Swipe-to-refresh indicator
- Search bar with debounce (300ms)
- Sort options: Priority (default), Price asc, Price desc
- Infinite scroll pagination (API supports `page` / `page_size`)
- "Sin conexión" banner when `NetworkMonitor` reports no connectivity

### 6.2 Product Detail Screen

- Hero image (full width, aspect ratio ~4:3)
- Product name (Spanish only)
- Price
- Description (Spanish only)
- Category badge
- "Agregar al carrito" button (floating action button or sticky bottom bar)
- Back navigation
- Share button (copies product link or WhatsApp message)

### 6.3 Cart Screen

- List of added items with image, name, price, quantity controls (+/-)
- Swipe-to-delete
- Total price
- "Comprar por WhatsApp" button
- "Vaciar carrito" text button
- Empty state: "Tu carrito está vacío" with link to catalog
- Cart badge on bottom nav shows item count

### 6.4 WhatsApp Purchase Flow

- Reads `Settings.whatsappNumber` from repository
- Builds a pre-formatted Spanish message:

```
🛒 Nuevo Pedido — LUPE
---
2x Canasta Tejida        $50.00
1x Taza de Barro         $18.00
---
Total: $68.00

¡Gracias!
```

- Opens `https://wa.me/{number}?text={encodedMessage}` via `Intent.ACTION_VIEW`
- Fallback: if no WhatsApp installed, show "Copiar mensaje" which copies raw text to clipboard
- Toast confirmation: "Pedido enviado"
- Cart is **not** automatically cleared after purchase

### 6.5 Cart Persistence

Cart data is stored in SQLDelight. It survives app restarts and process death. No external sync is required.

---

## 7. Dependency Injection (Koin)

### 7.1 Modules

```kotlin
val networkModule = module {
    single { provideHttpClient(get()) }
    single { ApiService(get()) }
}

val databaseModule = module {
    single { provideDriver() }
    single { LupeDatabase(get()) }
    single { get<LupeDatabase>().cartDao }
    single { get<LupeDatabase>().productCacheDao }
}

val repositoryModule = module {
    single<CatalogRepository> { CatalogRepositoryImpl(get(), get(), get(), get()) }
}

val useCaseModule = module {
    factory { GetProducts(get()) }
    factory { GetProduct(get()) }
    factory { GetCategories(get()) }
    factory { GetSettings(get()) }
    factory { AddToCart(get()) }
    factory { RemoveFromCart(get()) }
    factory { UpdateCartQuantity(get()) }
    factory { ClearCart(get()) }
    factory { GetCartItems(get()) }
}
```

---

## 8. Styling & Theming

### 8.1 Brand Colors (ported from React app Tailwind config)

```kotlin
val LupeBlue = Color(0xFF2563EB)
val LupeBlueDark = Color(0xFF1D4ED8)
val LupeBlueLight = Color(0xFFDBEAFE)
val LupeGray900 = Color(0xFF111827)
val LupeGray600 = Color(0xFF4B5563)
val LupeGray200 = Color(0xFFE5E7EB)
val LupeGray50 = Color(0xFFF9FAFB)
val LupeWhite = Color(0xFFFFFFFF)
```

### 8.2 Typography

- Body: **Inter** (default sans)
- Headings: **Playfair Display** (loaded via `FontFamily` from assets or Google Fonts download)

```kotlin
val LupeTypography = Typography(
    h1 = TextStyle(fontFamily = PlayfairDisplay, fontSize = 28.sp, fontWeight = FontWeight.Bold),
    h2 = TextStyle(fontFamily = PlayfairDisplay, fontSize = 24.sp),
    body1 = TextStyle(fontFamily = Inter, fontSize = 16.sp),
    body2 = TextStyle(fontFamily = Inter, fontSize = 14.sp),
    caption = TextStyle(fontFamily = Inter, fontSize = 12.sp)
)
```

---

## 9. Networking & Error Handling

### 9.1 Network Monitor

An expect/actual class detects connectivity changes:

```kotlin
interface NetworkMonitor {
    val isConnected: StateFlow<Boolean>
}
```

ViewModels observe `NetworkMonitor.isConnected` and emit `Offline` ui states when disconnected.

### 9.2 Error Wrapper

All use cases return `Result<T>`. ViewModels map `Result.failure` to `UiState.Error(message)`.

```kotlin
sealed class AppError : Exception() {
    data class NetworkError(val cause: Throwable) : AppError(cause)
    data class HttpError(val code: Int, val body: String) : AppError()
    data object EmptyCart : AppError()
    data class Unknown(val cause: Throwable) : AppError(cause)
}
```

---

## 10. Testing Strategy

### 10.1 Scope

- **Unit tests** for:
  - All use cases (`GetProducts`, `AddToCart`, etc.)
  - ViewModels (`CatalogViewModel`, `CartViewModel`, `ProductDetailViewModel`)
  - Repository implementations (mocking `ApiService` and DAOs)
  - Mapper classes (`ProductMapper`)

### 10.2 Test Structure

```
composeApp/src/test/commonTest/kotlin/io/rodrigo/lupe/
├── domain/usecase/
│   ├── GetProductsTest.kt
│   ├── AddToCartTest.kt
│   └── SearchProductsTest.kt
├── data/
│   ├── CartRepositoryTest.kt
│   └── CatalogRepositoryImplTest.kt
└── presentation/
    ├── CatalogViewModelTest.kt
    ├── ProductDetailViewModelTest.kt
    └── CartViewModelTest.kt
```

### 10.3 Test Helpers

```kotlin
class FakeApiService : ApiService { ... }
class FakeCartDao : CartDao { ... }
class FakeNetworkMonitor : NetworkMonitor { ... }
```

### 10.4 Coverage Target

Run tests with `./gradlew test`. Aim for ≥80% coverage on domain and data layers.

---

## 11. Assumptions & Constraints

1. **Backend is stable and versioned.** The mobile app pins to a specific API contract. If the backend changes, the mobile client may break.
2. **Offline is best-effort.** Cache TTL is simple and may serve slightly stale data.
3. **No auth required.** The mobile app only uses public endpoints.
4. **Single-tenant store.** The app is bound to one LUPE store.
5. **iOS is future work.** This spec does not design for iOS UI nuances; `commonMain` APIs are kept platform-agnostic.
6. **Spanish-only V1.** Hardcoded strings; no dynamic language switching. Future i18n can replace strings with `StringProvider`.

---

## 12. Non-Functional Requirements

| Requirement | Detail |
|---|---|
| Launch time | < 2 seconds on mid-range Android devices |
| Network timeout | 10 seconds |
| Cache TTL | 1 hour (configurable in Repository implementation) |
| Image caching | Coil handles disk + memory caching automatically |
| Crash reporting | Not included in V1 |
| Analytics | Not included in V1 |
| Accessibility | Basic: content descriptions on images, talkback labels on buttons |
| Orientation | Portrait only (lock to portrait in `AndroidManifest.xml`) |

---

## 13. Minimum Android Requirements

- **minSdk:** 24 (Android 7.0)
- **targetSdk:** 34 (Android 14)
- **compileSdk:** 34
- **Kotlin:** 1.9.x+
- **Compose Compiler:** 1.5.x+
- **AGP:** 8.x

---

## 14. Key Decisions & Rationale

| Decision | Rationale |
|---|---|
| **MVVM over MVI** | Simpler mental model, Compose makes state handling trivial with `StateFlow` + `collectAsState` |
| **SQLDelight over Room** | Works in `commonMain`, generates type-safe SQL APIs, maps to Room under the hood on Android |
| **Ktor over OkHttp** | Better multiplatform support, multiplatform-first design |
| **Koin over Hilt** | Lightweight, works in common and Android, no code generation required |
| **Kotlinx Serialization** | Works in `commonMain`, type-safe, multiplatform |
| **No i18n library** | V1 is Spanish-only. Avoid Premature Abstraction. Add `StringProvider` later. |
| **No push notifications** | Out of scope for V1; can be added via Firebase in V2 |

---

## 15. Future Considerations (Out of Scope)

- iOS UI with SwiftUI interop
- User accounts / auth
- Admin panel
- Push notifications
- Multi-language support (English + Spanish)
- Deep linking
- Biometric lock (optional)
- Dark mode (planned for V2)
- Payment integration beyond WhatsApp
- Order history / saved orders
- Wishlist / favorites
