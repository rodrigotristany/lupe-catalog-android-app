# LUPE Mobile App — Implementation Plan

**Status:** Ready to Execute
**Estimated total steps:** ~40 small commits
**Approach:** Vertical slices with test-first mindset in early phases, then feature-complete app.

---

## Phase 0: Project Skeleton & Tooling

**Goal:** Create a buildable KMP project from scratch, configure plugins, verify the app launches on Android.

### Step 0.1 — Initialize KMP project with Compose Multiplatform plugin

**Description:** Create the root project with `build.gradle.kts` (root), `settings.gradle.kts`, `gradle.properties`. Apply the Compose Multiplatform plugin to `composeApp/build.gradle.kts`.

**Acceptance:**
```bash
./gradlew tasks
```
produces Compose-related tasks without errors.

---

### Step 0.2 — Configure Android application module

**Description:** In `composeApp/build.gradle.kts`, apply `com.android.application` and `org.jetbrains.compose`. Set `minSdk = 24`, `targetSdk = 34`, `compileSdk = 34`. Add `MainActivity.kt` and `res/values/styles.xml` with a Compose theme.

**Acceptance:**
```bash
./gradlew :composeApp:installDebug
```
installs the app on the emulator. App shows a white Compose screen with "LUPE".

---

### Step 0.3 — Configure Koin DI module stub

**Description:** Add `koin-core` and `koin-android` dependencies. Create `di/` package with empty `NetworkModule`, `DatabaseModule`, `RepositoryModule`, `UseCaseModule`. Start Koin in `MainActivity.onCreate()`. Verify with a fake module loaded.

**Acceptance:** App launches and Koin starts without exceptions.

---

### Step 0.4 — Add Kotlinx Serialization

**Description:** Add `org.jetbrains.kotlinx:kotlinx-serialization-json` plugin and dependency. Configure `build.gradle.kts` serialization compiler options.

**Acceptance:** `./gradlew :composeApp:build` succeeds.

---

## Phase 1: Domain & Repository Layer (with Tests)

**Goal:** Define pure domain models, repository interface, and use cases. Write unit tests first (TDD).

### Step 1.1 — Define domain models

**Description:** Create `Product`, `Category`, `CartItem`, `Settings` data classes in `domain/model/`. Keep them minimal (no behavior).

**Acceptance:** Code compiles. Add `toString()` overrides if needed for test assertions.

---

### Step 1.2 — Define `CatalogRepository` interface

**Description:** Create `interface CatalogRepository` with methods:
- `getCategories(forceRefresh: Boolean = false): Result<List<Category>>`
- `getProducts(categoryId: Int?, query: String?, forceRefresh: Boolean = false): Result<List<Product>>`
- `getProduct(id: Int): Result<Product>`
- `getSettings(forceRefresh: Boolean = false): Result<Settings>`

Accept `Result<T>` return types to enforce error handling at the boundary.

**Acceptance:** Interface compiles. No implementation yet.

---

### Step 1.3 — Write repository tests with mocked API

**Description:** Create `FakeApiService` and `FakeNetworkMonitor` in `test/commonTest`. Write tests for `CatalogRepositoryImpl` verifying successful mapping of DTO -> domain model, correct caching behavior, and offline fallback.

**Acceptance:** `./gradlew test` passes ≥3 repository tests.

---

### Step 1.4 — Implement `CatalogRepositoryImpl`

**Description:** Implement the repository orchestrating `ApiService`, DAOs, and `NetworkMonitor`. Implement caching logic and TTL checks.

**Acceptance:** All Step 1.3 tests pass.

---

### Step 1.5 — Define and test use cases (GetProducts, GetProduct, GetCategories, GetSettings)

**Description:** Each use case is a single-method class receiving `CatalogRepository` via constructor. Use cases should be trivial (one-line calls to repository) to keep logic simple and testable.

Write tests verifying that each use case calls the right repository method and returns the expected result.

**Acceptance:** `./gradlew test` passes ≥8 use case tests.

---

## Phase 2: Data Layer (Remote + Local)

**Goal:** Implement real network and database code.

### Step 2.1 — Define DTOs with Kotlinx Serialization

**Description:** Create `ProductDto`, `CategoryDto`, `SettingsDto` with `@Serializable` and `@SerialName` annotations matching the API JSON. Add `ProductMapper.kt` extension function `toDomain()`.

**Acceptance:** Serialization round-trip tests pass. Mapper produces correct domain objects.

---

### Step 2.2 — Implement `ApiService` with Ktor

**Description:** Implement `ApiService` using `KtorClient`. Add `expect/actual` for platform-specific HTTP engine (OkHttp on Android, Darwin/NIO on iOS placeholder). Include error handling mapping Ktor exceptions to `AppError`.

**Acceptance:** `FakeApiService` can be swapped out for real `ApiService`. Unit tests with mocked Ktor client pass.

---

### Step 2.3 — Define SQLDelight database

**Description:** Create `LupeDatabase.sq` with `cart_item`, `product_cache`, `app_settings` tables. Run SQLDelight code generation. Create `CartDao.kt`, `ProductCacheDao.kt` interfaces.

**Acceptance:** SQLDelight generates code. Database instance can be created.

---

### Step 2.4 — Implement DAOs and database wiring

**Description:** Implement DAO methods (query, insert, delete). Provide `provideDriver()` expect/actual to initialize SQLDelight on each platform.

**Acceptance:** Database CRUD tests pass.

---

### Step 2.5 — Implement cart use cases (AddToCart, RemoveFromCart, UpdateCartQuantity, ClearCart, GetCartItems)

**Description:** These interact only with `CartDao`. Write tests for each.

**Acceptance:** `./gradlew test` passes ≥10 cart use case tests.

---

## Phase 3: Presentation Layer — Catalog

**Goal:** Build the catalog screen with offline support.

### Step 3.1 — Create `CatalogViewModel`

**Description:** Implement `CatalogViewModel` with:
 - `uiState: StateFlow<CatalogUiState>`
 - `loadInitialData()`
 - `onRefresh()`
 - `onCategorySelected()`
 - `onSearchQueryChanged()`
 - `onSortOrderChanged()`
Observe `NetworkMonitor` and emit `Offline` state when disconnected.

**Acceptance:** Write ViewModel test with fake `GetProducts`, `GetCategories`, and `FakeNetworkMonitor`. Verify loading → success, loading → error, and loading → offline transitions.

---

### Step 3.2 — Build `CatalogScreen` composable

**Description:** Scaffold the screen with:
- Top search bar
- Horizontal category list
- Lazy vertical product grid (2 columns)
- Pull-to-refresh
- Loading shimmer during initial load
- Error and offline banners
Use Material3 components where possible.

**Acceptance:** Screen renders on emulator. Loading, success, error, and offline states visually correct.

---

### Step 3.3 — Implement search and category filtering

**Description:** Connect search bar to `ViewModel.onSearchQueryChanged` with 300ms debounce. Connect category chip clicks to `onCategorySelected`. Ensure Pagination parameters (`page`, `page_size`) are passed to repository.

**Acceptance:** Typing "canasta" filters products. Clicking a category chip filters by category.

---

### Step 3.4 — Add infinite scroll

**Description:** Listen to `LazyListState` first visible item index. Trigger `loadNextPage()` when user is near the end. Merge pages in ViewModel state.

**Acceptance:** Scrolling to bottom loads more products. App stops loading when all products are shown.

---

## Phase 4: Product Detail

**Goal:** Show full product details.

### Step 4.1 — Create `ProductDetailViewModel`

**Description:** Implement ViewModel that loads a single product by ID from repository. Expose `Product?`, loading, error states.

**Acceptance:** ViewModel test passes.

---

### Step 4.2 — Build `ProductDetailScreen`

**Description:** Screen shows hero image (full-width via `AsyncImage` / Coil), name, price, description, category badge. Floating action button: "Agregar al carrito".

**Acceptance:** Navigating to a product ID shows the correct details. Add-to-cart button dispatches action.

---

### Step 4.3 — Add image loading with Coil

**Description:** Configure Coil for Compose. Use `rememberAsyncImagePainter` or `AsyncImage`. Provide `ImageUrlBuilder` utility that prepends `LUPE_MEDIA_BASE_URL` + handles empty image fallback to placeholder.

**Acceptance:** Product images load from backend. Missing images show generic placeholder.

---

## Phase 5: Cart & WhatsApp Checkout

**Goal:** Implement cart state management and WhatsApp purchase.

### Step 5.1 — Define `CartRepository` interface

**Description:** Small interface with `addItem`, `removeItem`, `updateQuantity`, `clear`, `getAll`, `getCount`.

**Acceptance:** Interface compiles.

---

### Step 5.2 — Implement `CartRepositoryImpl`

**Description:** Uses `CartDao` from SQLDelight. Business logic:
- Insert replaces on `product_id` conflict (updates quantity + name + price).
- `getCount()` returns sum of quantities.

**Acceptance:** Tests pass for add/remove/update/clear.

---

### Step 5.3 — Create `CartViewModel`

**Description:** ViewModel exposing `cartItems`, `totalPrice`, and cart operations. Observe network and on no connection allow local cart ops but show offline banner.

**Acceptance:** ViewModel test simulates adding 2 items and verifies total price + count.

---

### Step 5.4 — Build `CartScreen`

**Description:** List of cart items with image, name, price, quantity stepper. Swipe-to-delete. Sticky bottom bar with total and "Comprar por WhatsApp" button. Empty state shown when `cartItems.isEmpty()`.

**Acceptance:** Screen renders items correctly. Quantity stepper updates total. Empty state shown when cleared.

---

### Step 5.5 — Implement WhatsApp URL builder

**Description:** Create `WhatsAppUrlBuilder` class:
- Format cart items into Spanish message string.
- Encode message and `Settings.whatsappNumber` into `https://wa.me/...`
- Provide `copyToClipboardFallback()` for devices without WhatsApp

**Acceptance:** Unit test verifies message format and URL encoding.

---

### Step 5.6 — Wire checkout in CartScreen

**Description:** On button click, build URL and launch `Intent.ACTION_VIEW` via Android `LocalContext.current`. Show `Toast` confirmation. If intent fails, fallback to clipboard copy and show secondary toast.

**Acceptance:** On emulator with WhatsApp installed, button opens WhatsApp draft with pre-filled message.

---

## Phase 6: Navigation & Theming

**Goal:** Tie screens together with navigation and apply brand styling.

### Step 6.1 — Implement `LupeNavHost`

**Description:** Create a top-level composable with `ModalBottomSheet` or `BottomNavigation` for the three main destinations: Catalog, Cart. Actually, the simplest approach is a **bottom nav bar** with 2 items: Catalog (home icon) and Cart (shopping bag icon). Use a sealed `Screen` class and a simple `MutableState<Screen>` to drive navigation.

**Acceptance:** Bottom nav works. Switching tabs updates screen.

---

### Step 6.2 — Add brand theme

**Description:** Create `Theme.kt` with brand color palette, typography, and `LupeTheme { content }` wrapper. Apply to `MainActivity` content. Ensure category chips, product cards, and buttons use brand colors.

**Acceptance:** App uses blue primary, Inter body, Playfair Display headings.

---

## Phase 7: Polish & Edge Cases

**Goal:** Handle offline gracefully, locking orientation, and final QA.

### Step 7.1 — Lock orientation

**Description:** Add `screenOrientation = "portrait"` to `MainActivity` declaration in `AndroidManifest.xml`.

**Acceptance:** Rotation does not change orientation.

---

### Step 7.2 — Add offline banner

**Description:** Expose `NetworkMonitor.isConnected` via `SharedFlow` and show a Snackbar / top banner across screens when connection drops.

**Acceptance:** Airplane mode hides content behind "Sin conexión" and shows cached data when available.

---

### Step 7.3 — Debounce performance review

**Description:** Verify search debounce is 300ms. Ensure `LazyColumn` reordering is stable. Profile memory with Android Studio Profiler during catalog scroll (100+ items).

**Acceptance:** No dropped frames >16ms on mid-range emulator (Pixel 5 API 30 config).

---

## Phase 8: QA & Release Prep

**Goal:** Run full test suite, verify core flows, prepare for production signing.

### Step 8.1 — Run full unit test suite

```bash
./gradlew test
```
**Acceptance:** All tests pass. Coverage ≥80% on domain + data layers.

---

### Step 8.2 — Manual QA checklist

```
[ ] Catalog loads on first launch (network available)
[ ] Search filters by description/name in real time
[ ] Category filter updates list
[ ] Product detail shows all fields
[ ] Add to cart from detail screen
[ ] Add to cart from catalog card
[ ] Cart shows correct items and total
[ ] Quantity stepper + and - work
[ ] Swipe-to-delete item
[ ] Clear cart button empties list
[ ] WhatsApp button opens wa.me with correct message
[ ] Clipboard fallback copies message when wa.me is unavailable
[ ] App works in airplane mode (cached products shown)
[ ] App survives process death (cart persists)
[ ] Launch time < 2s on cold start
[ ] Network errors show error screen with retry
```

---

### Step 8.3 — Add release signing config stub

**Description:** Create `keystore.properties.example` and add signing config template to `composeApp/build.gradle.kts` (liability: you must replace with real keystore for release).

**Acceptance:** `./gradlew assembleRelease` succeeds (unsigned or debug-signed build).

---

## Execution Notes

- Work in the order **exactly as listed**. Each step is independently executable.
- Do not skip tests. Write tests in the same edit session as the production code whenever possible.
- If a step takes >30 minutes, break it into smaller commits.
- The `spec.md` (004_LUPE_Mobile_App.md) is the source of truth. This plan translates that spec into executable, order-independent steps.
- Keep PRs small. One feature / one file per commit when possible.
