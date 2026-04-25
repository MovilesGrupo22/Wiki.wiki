# Sprint 3 Deliverable

## Business Questions (Sprint 3)

In this section we present the business questions implemented for Sprint 3.  


### Flutter

### BQ1: Which restaurants are most frequently compared by students?

#### Type
[Type 1 / Type 2 / Type 3 / Type 4 / Type 5]

#### Tool
[Firebase Analytics / Firestore / BigQuery / Dashboard / Other]

#### Rationale
[Explain why this question is relevant for the product, users, stakeholders, or decision-making.]

#### Data source / pipeline
[Explain which data is used to answer the question and how it flows into the analytics pipeline.]

#### Implementation
[Explain what events, collections, queries, aggregations, or metrics were implemented.]

#### UI / where it is shown
[Explain in which screen, dashboard, panel, or widget the answer is displayed.]

---

### BQ2: [Write the question here]
#### Type
[Type]

#### Tool
[Tool]

#### Rationale
[Write rationale here]

#### Data source / pipeline
[Write data source and pipeline explanation here]

#### Implementation
[Write implementation here]

#### UI / where it is shown
[Write UI explanation here]

---

### BQ3: [Write the question here]
#### Type
[Type]

#### Tool
[Tool]

#### Rationale
[Write rationale here]

#### Data source / pipeline
[Write data source and pipeline explanation here]

#### Implementation
[Write implementation here]

#### UI / where it is shown
[Write UI explanation here]

---

### Kotlin

<!-- Repeat this block once per team member / BQ -->
### BQ1: How often is the compare two places feature used before a final restaurant selection?
#### Type
Type 1 / Type 3

#### Tool
Firestore

#### Rationale
The comparison feature is one of the more complex interactions in the app. Understanding how frequently users engage with it before committing to a restaurant reveals whether it genuinely influences decision-making or goes largely unused. This justifies continued investment in the feature and informs whether the comparison flow needs to be simplified or made more prominent in the navigation.

#### Data source / pipeline
The app records an event each time a user opens the comparison screen and each time a comparison between two restaurants is completed. Separately, restaurant detail views are already tracked as part of the analytics pipeline. By correlating comparison events with subsequent restaurant selections, the data reflects how often the feature is part of the user's decision process before landing on a specific restaurant.

#### Implementation
Comparison usage events are stored in Firestore, accumulating a count of how many times the feature has been used. This count is surfaced alongside the existing restaurant analytics to give context on feature adoption relative to overall restaurant exploration activity.

#### UI / where it is shown
Shown in the Analytics screen as part of the feature usage section. Displays the total number of comparisons performed and contextualizes it against total restaurant detail views, giving a sense of what proportion of restaurant selections were preceded by a comparison.

---

### BQ2: Which food categories are most explored during each time slot of the day?
#### Type
Type 1 / Type 2

#### Tool
Firestore

#### Rationale
Students at Uniandes look for food at very different times of day depending on their schedule. Understanding that certain food types are mostly explored at breakfast and others at dinner reflects real demand patterns. This insight can drive UX improvements such as surfacing relevant categories at the right time of day in the app's home screen.

#### Data source / pipeline
When a user opens a restaurant detail, the app captures the food category of that restaurant and determines the current time slot (breakfast, lunch, snack, dinner, or night) based on the device's local time. This combination — category and time slot — is recorded as an event in Firestore, incrementing a counter for that specific pair. Over time, the collection accumulates a frequency map of which categories are explored at each hour range.

#### Implementation
A dedicated Firestore collection stores one document per category-and-time-slot combination. Each document holds the category name, the time slot label, and the exploration count. To answer the question, all documents are retrieved and grouped by time slot, then sorted by count within each group.

#### UI / where it is shown
Shown in the Analytics screen as a grouped card. Each time slot is displayed as a section with horizontal bars for each food category explored during that period, ordered from most to least explored.

<img width="246" height="263" alt="Captura de pantalla 2026-04-24 202618" src="https://github.com/user-attachments/assets/deb33ca0-360e-48a9-b088-e403e782d649" />
<img width="997" height="539" alt="Captura de pantalla 2026-04-24 203128" src="https://github.com/user-attachments/assets/350699c1-3884-4e9e-af5c-cfdf6eb6ee5e" />


---

### BQ3: What are the peak demand time slots for each type of food across the week?
#### Type
Type 1 / Type 4

#### Tool
Firestore

#### Rationale
Knowing that a food category is popular at lunch is useful, but knowing it peaks specifically on Fridays at lunch is actionable. Weekly patterns reveal structural behaviors tied to the university schedule — for example, students may seek comfort food on Mondays or opt for lighter options mid-week. This cross-dimensional insight allows restaurants to make staffing, menu, and promotion decisions aligned with real weekly demand.

#### Data source / pipeline
Every time a user opens a restaurant detail, the app records three dimensions simultaneously: the food category, the current time slot, and the current day of the week. This three-part combination is stored as a counter in Firestore, building a demand frequency map across all category-slot-day combinations over time.

#### Implementation
A dedicated Firestore collection stores one document per unique combination of food category, time slot, and day of the week. Each document accumulates a count of how many times users explored that category at that moment. To answer the question, all documents are grouped by category and the top combinations by count are identified, revealing the peak day and slot per food type.

#### UI / where it is shown
Shown in the Analytics screen as the last card. For each food category, the card highlights the single peak combination (day + time slot) and shows the top three most frequent combinations with proportional bars and their counts, along with a total visits figure for the category.

<img width="251" height="243" alt="Captura de pantalla 2026-04-24 202642" src="https://github.com/user-attachments/assets/5fc63b22-13e2-4e9b-a86f-e14c33113f0e" />
<img width="975" height="470" alt="Captura de pantalla 2026-04-24 203144" src="https://github.com/user-attachments/assets/d9f2e152-3887-4576-a91a-56f144268c84" />

---

## List of Features Delivered in Sprint 3

In this section we list **all the features delivered in Sprint 3**, including previously built features that are still part of the Sprint 3 delivery.

### Flutter

- **Restaurant list with filters**
  **Description:** Displays all restaurants fetched from Firestore. Supports filtering by category, price range, "open only", and top-rated toggle.
  **Status in Sprint 3:** Extended — filters are now persisted across sessions via SharedPreferences and applied in a background isolate.
  **Screens / components involved:** `HomeScreen`, `PreferencesService`, `RestaurantFilterIsolate`

- **Trending restaurants carousel**
  **Description:** Horizontal carousel showing the top-rated restaurants at the top of the home screen.
  **Status in Sprint 3:** Unchanged — still fetches from Firestore; benefits from the new LRU cache layer.
  **Screens / components involved:** `HomeScreen`, `RestaurantService`

- **Restaurant detail view**
  **Description:** Shows full restaurant information: name, address, category, rating, price range, tags, and a link to reviews.
  **Status in Sprint 3:** Extended — now falls back to SQLite when Firestore is unreachable; shows an `OfflineProtectedNotice` when data is served from local storage.
  **Screens / components involved:** `RestaurantDetailScreen`, `LocalDatabaseService`

- **Add / remove favorites**
  **Description:** User can mark or unmark a restaurant as a favorite using a heart toggle. State is persisted in Firestore.
  **Status in Sprint 3:** Extended — every toggle is now mirrored to the local SQLite `user_favorites` table so favorites are available offline.
  **Screens / components involved:** `FavoritesScreen`, `RestaurantDetailScreen`, `UserService`, `LocalDatabaseService`

- **Favorites screen**
  **Description:** Lists all restaurants the user has marked as favorites, pulled from Firestore.
  **Status in Sprint 3:** Extended — reads from SQLite when offline; blocks write operations offline with a SnackBar notice.
  **Screens / components involved:** `FavoritesScreen`, `LocalDatabaseService`, `ConnectivityService`

#### New or extended Sprint 3 features

- **Generic LRU in-memory cache**
  **Description:** A pure-Dart `LruCache<K, V>` backed by `LinkedHashMap`, with configurable capacity. Used by `RestaurantService` (30 slots) and `UserService` (10 slots) to serve repeated reads without hitting Firestore.
  **Why it matters for Sprint 3:** Implements the caching requirement; reduces Firestore reads on navigation by keeping recently accessed objects in O(1) memory.
  **Screens / components involved:** `lib/data/services/lru_cache.dart`, `RestaurantService`, `UserService`

- **Disk image cache**
  **Description:** `CachedNetworkImage` widget downloads each restaurant image once, saves it to disk, and serves subsequent renders from the local cache — no repeated network requests.
  **Why it matters for Sprint 3:** Implements the caching requirement for images; images remain visible even when the device goes offline after the first load.
  **Screens / components involved:** `lib/shared/widgets/restaurant_card.dart`

- **Filter state persistence (SharedPreferences)**
  **Description:** `PreferencesService` singleton saves the user's active filters (category, open-only, top-rated, price range) as key-value pairs. They are restored on the next app launch before the first Firestore emission.
  **Why it matters for Sprint 3:** Implements the local storage requirement; improves UX by not forcing the user to re-select their preferences every session.
  **Screens / components involved:** `lib/data/services/preferences_service.dart`, `HomeScreen`

- **SQLite local database**
  **Description:** `LocalDatabaseService` singleton (sqflite) with two tables: `restaurants` (full catalog snapshot) and `user_favorites` (per-user favorite IDs). Written on every Firestore emission; read when offline.
  **Why it matters for Sprint 3:** Implements both the local storage and eventual connectivity requirements; enables full offline browsing without Firestore.
  **Screens / components involved:** `lib/data/services/local_database_service.dart`, `HomeScreen`, `FavoritesScreen`, `RestaurantDetailScreen`

- **Reactive connectivity service**
  **Description:** `ConnectivityService` singleton wraps `connectivity_plus` and exposes a `Stream<bool>` (true = online) and a one-shot `Future<bool>`. Each screen subscribes to the stream and switches its data source accordingly.
  **Why it matters for Sprint 3:** Implements the eventual connectivity requirement; changes are detected in real time without polling.
  **Screens / components involved:** `lib/data/services/connectivity_service.dart`, all protected screens

- **Offline banner and offline notice widgets**
  **Description:** `OfflineBanner` — full-width amber banner shown at the top of `HomeScreen` while offline. `OfflineProtectedNotice` — inline card shown inside `FavoritesScreen` and `RestaurantDetailScreen` only when data is served from SQLite.
  **Why it matters for Sprint 3:** Fulfills the UX requirement of informing the user they are viewing cached data, without blocking navigation.
  **Screens / components involved:** `lib/shared/widgets/offline_banner.dart`, `lib/shared/widgets/offline_protected_notice.dart`

- **Background isolate for filter processing**
  **Description:** `RestaurantFilterIsolate` uses `compute()` to run the filter logic (category, price, open, top-rated) on a separate Dart isolate, keeping the main thread free during every filter change and every Firestore emission.
  **Why it matters for Sprint 3:** Implements the multi-threading requirement; prevents frame drops when filtering large restaurant lists.
  **Screens / components involved:** `lib/data/services/restaurant_filter_isolate.dart`, `HomeScreen`

---

### Kotlin

#### Continued features included in Sprint 3
- **Restaurant discovery and search**  
  **Description:** Users can browse restaurants, search by name/category/description/tags, and open restaurant details from the main flows of the app.
  **Status in Sprint 3:** Improved
  **Screens / components involved:** HomeScreen, HomeViewModel, SearchScreen, SearchViewModel, RestaurantDetailScreen, RestaurantRepositoryImpl  

- **Favorites and reviews**  
  **Description:** Users can save restaurants as favorites, remove them, read reviews, and create reviews that update restaurant metrics.     
  **Status in Sprint 3:** Improved  
  **Screens / components involved:** FavoritesScreen, FavoritesViewModel, RestaurantReviewsScreen, RestaurantReviewsViewModel, RestaurantDetailScreen, RestaurantDetailViewModel, UserRepositoryImpl, ReviewRepositoryImpl

- **Map-based exploration**  
  **Description:** Users can view restaurants on Google Maps, open details from markers, and use location-aware exploration.  
  **Status in Sprint 3:** Extended  
  **Screens / components involved:** MapScreen, MapViewModel, LocationRepositoryImpl, RestaurantRepositoryImpl  

- **Authentication and profile**  
  **Description:** Users can register, sign in, sign out, and access personalized profile data such as favorites and reviews.  
  **Status in Sprint 3:** Improved 
  **Screens / components involved:** LoginScreen, LoginViewModel, RegisterScreen, RegisterViewModel, ProfileScreen, ProfileViewModel, UserRepositoryImpl

#### New or extended Sprint 3 features
- **Local storage with DataStore for home filter persistence**  
  **Description:** The app now stores the last selected Home filter locally and restores it when the user opens the app again.  
  **Why it matters for Sprint 3:** This is a concrete local storage strategy required in Sprint 3 and improves continuity of the user experience.
  **Screens / components involved:** HomeScreen, HomeViewModel, LocalUserPreferences

- **Caching and eventual connectivity fallback for Firestore data**  
  **Description:** Restaurant, review, and user data now use offline/cache fallback strategies through Firestore cache and in-memory fallback. Restaurants also have a TTL-based cache in memory.
  **Why it matters for Sprint 3:** This directly supports Sprint 3 requirements for caching and eventual connectivity by keeping the app usable when connectivity is unstable or temporarily unavailable.
  **Screens / components involved:** RestaurantRepositoryImpl, ReviewRepositoryImpl, UserRepositoryImpl, HomeViewModel, SearchViewModel, FavoritesViewModel, RestaurantDetailViewModel

- **Analytics dashboard and internal restaurant analytics**  
  **Description:** The app now records restaurant views, favorites, and category/time-slot exploration data, and shows aggregated analytics inside the app. 
  **Why it matters for Sprint 3:** This extends the analytics pipeline and gives stronger support for business-question analysis and sprint evolution beyond Sprint 2.
  **Screens / components involved:** AnalyticsScreen, AnalyticsViewModel, RestaurantAnalyticsRepositoryImpl, RestaurantDetailViewModel, AnalyticsService

- **Biometric login and Google Sign-In**  
  **Description:** Authentication was extended with biometric session unlock and Google Sign-In. 
  **Why it matters for Sprint 3:** These are meaningful functional improvements over Sprint 2 and strengthen security, usability, and real-device readiness for the oral exam.
  **Screens / components involved:** MainActivity, BiometricAuthManager, LoginScreen, LoginViewModel, UserRepositoryImpl

- **Smart restaurant comparison**  
  **Description:** The comparison flow was extended so the app can suggest or compare restaurants using rating, open status, price, review count, favorites, and user distance. 
  **Why it matters for Sprint 3:** This is a stronger smart feature and shows feature evolution beyond the base Sprint 2 flow.  
  **Screens / components involved:** RestaurantComparisonScreen, RestaurantComparisonViewModel, LocationRepositoryImpl, RestaurantRepositoryImpl

---

## Eventual Connectivity Strategy

In this section we describe the eventual connectivity scenarios handled in Sprint 3 and how the app behaves in each case.

### Flutter

#### EC Scenario 1: [Feature / flow name]
| Category | Description |
|---|---|
| **Feature / flow** | [Authentication / Favorites / Reviews / Map / Search / etc.] |
| **Event description** | [What the user is trying to do] |
| **Connectivity issue** | [No internet / unstable internet / request timeout / partial data / etc.] |
| **System response** | [What the app does when connectivity is lost] |
| **Offline behavior** | [What still works offline] |
| **Recovery behavior** | [How the app syncs or retries when connection returns] |
| **Possible antipatterns avoided** | [List or explain] |
| **Caching + retrieval strategy** | [Cache-first / network-first / stale-while-revalidate / fallback / etc.] |
| **Storage type** | [SharedPreferences / Hive / files / memory / Firestore persistence / etc.] |
| **Stored data type** | [Key-value / JSON / objects / queue / etc.] |

#### EC Scenario 2: [Feature / flow name]
| Category | Description |
|---|---|
| **Feature / flow** | [Write here] |
| **Event description** | [Write here] |
| **Connectivity issue** | [Write here] |
| **System response** | [Write here] |
| **Offline behavior** | [Write here] |
| **Recovery behavior** | [Write here] |
| **Possible antipatterns avoided** | [Write here] |
| **Caching + retrieval strategy** | [Write here] |
| **Storage type** | [Write here] |
| **Stored data type** | [Write here] |

#### EC Scenario 3: [Feature / flow name]
| Category | Description |
|---|---|
| **Feature / flow** | [Write here] |
| **Event description** | [Write here] |
| **Connectivity issue** | [Write here] |
| **System response** | [Write here] |
| **Offline behavior** | [Write here] |
| **Recovery behavior** | [Write here] |
| **Possible antipatterns avoided** | [Write here] |
| **Caching + retrieval strategy** | [Write here] |
| **Storage type** | [Write here] |
| **Stored data type** | [Write here] |

---

### Kotlin

#### EC Scenario 1: Restaurant listing and detail
| Category | Description |
|---|---|
| **Feature / flow** | Restaurant browsing and detail view |
| **Event description** | User opens the app or navigates to Home/Map/Detail with no internet or intermittent connectivity |
| **Connectivity issue** | Network unavailable, Firestore request times out |
| **System response** | Repository catches the exception and falls back to Source.CACHE (Firestore disk cache), then to lastKnownRestaurants in memory |
| **Offline behavior** | Previously fetched restaurants remain visible; restaurant detail shows cached data |
| **Recovery behavior** | Next successful fetch updates cachedRestaurants and lastKnownRestaurants; TTL cache is invalidated after 5 minutes forcing a fresh fetch when connectivity returns |
| **Possible antipatterns avoided** | No crash on network failure; no empty screen; no blocking UI thread on network wait |
| **Caching + retrieval strategy** | Network-first with disk-cache fallback, then memory fallback |
| **Storage type** | Firestore local persistence (disk) + in-memory list |
| **Stored data type** | Firestore documents (restaurant objects) + List<Restaurant> in memory |

#### EC Scenario 2: User profile and favorites
| Category | Description |
|---|---|
| **Feature / flow** | Profile loading, adding/removing favorites |
| **Event description** | User opens profile or toggles a favorite while connectivity is lost |
| **Connectivity issue** | Firestore write or read fails due to no network |
| **System response** | UserRepositoryImpl falls back to lastKnownUser for profile reads. Favorite writes are attempted and silently fail if offline (operation not queued) |
| **Offline behavior** | Profile data remains visible using the last known user snapshot |
| **Recovery behavior** | Next successful getCurrentUser() call refreshes the user state from Firestore |
| **Possible antipatterns avoided** | No empty profile screen; no uncaught exception surfaced to user |
| **Caching + retrieval strategy** | Memory-first fallback for reads; best-effort write for favorites |
| **Storage type** | In-memory (MutableStateFlow<User?>) |
| **Stored data type** | User object |

#### EC Scenario 3: Reviews
| Category | Description |
|---|---|
| **Feature / flow** | Reading and writing reviews |
| **Event description** | User opens a restaurant's reviews screen or submits a review with no connectivity |
| **Connectivity issue** | Firestore read/write fails due to no network |
| **System response** | ReviewRepositoryImpl falls back to lastKnownReviewsByRestaurant for reads; write attempts return a failure result which the ViewModel surfaces as an error message |
| **Offline behavior** | Previously loaded reviews remain visible |
| **Recovery behavior** | Next successful fetch updates lastKnownReviewsByRestaurant |
| **Possible antipatterns avoided** | No blank review list; write failure is reported to the user rather than silently lost |
| **Caching + retrieval strategy** | Memory fallback for reads; optimistic UI not applied (write must succeed to confirm) |
| **Storage type** | In-memory map Map<String, List<Review>> |
| **Stored data type** | List<Review> per restaurantId |

---

## Multi-threading / Concurrency Strategy

In this section we describe the concurrency or multithreading strategies implemented in Sprint 3.

### Flutter

#### Strategy 1: [Future / async-await / handler / Stream / Isolate]
- **Where it is used:** [Feature, service, repository, or screen]
- **What problem it solves:** [Why this strategy was needed]
- **Implementation summary:** [Short explanation of how it works]
- **Main thread / UI impact:** [How it keeps the UI responsive]
- **Relevant files / classes:** [List files]
- **Why this strategy is appropriate in Flutter:** [Technical justification]

#### Strategy 2: [Future / async-await / handler / Stream / Isolate]
- **Where it is used:** [Write here]
- **What problem it solves:** [Write here]
- **Implementation summary:** [Write here]
- **Main thread / UI impact:** [Write here]
- **Relevant files / classes:** [Write here]
- **Why this strategy is appropriate in Flutter:** [Write here]

---

### Kotlin

#### Strategy 1:  Coroutines con viewModelScope.launch y Dispatchers.IO implícito vía await()
- **Where it is used:** All repository calls from ViewModels: HomeViewModel, RestaurantDetailViewModel, FavoritesViewModel, AnalyticsViewModel
- **What problem it solves:** Firestore network I/O cannot run on the main thread. Without this, the UI thread would block during any Firestore read/write and cause ANR.
- **Implementation summary:** Each ViewModel launches coroutines with viewModelScope.launch. Inside, suspend functions call .await() on Firestore Task objects (provided by kotlinx-coroutines-play-services), which suspends the coroutine without blocking the thread.
- **UI / main thread impact:** The UI thread is never blocked. _uiState is updated only after the coroutine resumes, which is safe to do from any thread because StateFlow is thread-safe.
- **Relevant files / classes:** HomeViewModel.kt, RestaurantDetailViewModel.kt, FavoritesViewModel.kt, AnalyticsViewModel.kt, all *RepositoryImpl.kt
- **Why this strategy is appropriate in Kotlin:** Kotlin coroutines are the idiomatic concurrency model for Android. viewModelScope ties the coroutine lifetime to the ViewModel, so all pending work is cancelled automatically when the screen is left.

#### Strategy 2: Parallel async queries con async / await en AnalyticsViewModel
- **Where it is used:** AnalyticsViewModel.loadData()
- **What problem it solves:** Loading BQ1, BQ2, BQ3, and BQ4 sequentially would take 4× the round-trip time. All four queries are independent, so they can run in parallel.
- **Implementation summary:** viewModelScope.launch starts 4 async blocks simultaneously. Each async block starts a separate coroutine that calls a repository method. All four are then awaited with .await() before building the final AnalyticsUiState.
- **UI / main thread impact:** Total load time is bounded by the slowest single query instead of the sum of all four. The loading spinner is shown until all four complete.
- **Relevant files / classes:** AnalyticsViewModel.kt, RestaurantAnalyticsRepositoryImpl.kt
- **Why this strategy is appropriate in Kotlin:** async/await inside a coroutineScope provides structured concurrency: if one query throws, the others are cancelled, avoiding partial state updates.

---

## Local Storage Strategy

In this section we describe the local storage mechanisms used in Sprint 3.

### Flutter

#### Storage mechanism 1: [SharedPreferences / Hive / files / Firestore persistence / other]
- **What is stored:** [Profile snapshot / filters / pending actions / cached entities / etc.]
- **Why this data is stored locally:** [Reason]
- **Persistence scope:** [Session only / app restart / long-term]
- **How it is read:** [Read flow]
- **How it is updated:** [Write/update flow]
- **Related features:** [Features that depend on it]
- **Relevant files / classes:** [List files]

#### Storage mechanism 2: [SharedPreferences / Hive / files / Firestore persistence / other]
- **What is stored:** [Write here]
- **Why this data is stored locally:** [Write here]
- **Persistence scope:** [Write here]
- **How it is read:** [Write here]
- **How it is updated:** [Write here]
- **Related features:** [Write here]
- **Relevant files / classes:** [Write here]

---

### Kotlin

#### Storage mechanism 1: DataStore
- **What is stored:** The last selected Home filter, using the key last_home_filter.
- **Why this data is stored locally:** To preserve the user’s preferred filter between app sessions and restore a more personalized Home experience.
- **Persistence scope:** Persistent local storage on the device across app restarts, tied to the app installation.
- **How it is read:** HomeViewModel calls localUserPreferences.getLastHomeFilter() when loading restaurants, and LocalUserPreferences reads it from the DataStore flow.
- **How it is updated:** HomeViewModel.filterByCategory() calls localUserPreferences.saveLastHomeFilter(category) whenever the user changes the Home filter.
- **Related features:** Home filtering, context-aware Home behavior, personalized restaurant discovery.
- **Relevant files / classes:** LocalUserPreferences.kt, HomeViewModel.kt

#### Storage mechanism 2: Firebase Firestore local persistence / cache
- **What is stored:** Cached Firestore documents for restaurants, users, and reviews, plus in-memory fallback copies such as lastKnownRestaurants, lastKnownReviewsByRestaurant, lastKnownReviewsByUser, and lastKnownUser.
- **Why this data is stored locally:** To support eventual connectivity, allow degraded offline reads, reduce dependence on immediate network access, and keep core app flows usable when connectivity is unstable.
- **Persistence scope:** Firestore cache persists locally on device according to Firebase persistence behavior; in-memory fallback lasts only during the current app process.
- **How it is read:** Repositories first try network reads and, if they fail, fall back to Source.CACHE or in-memory copies.
- **How it is updated:** The cache is refreshed automatically when Firestore reads succeed; in-memory fallback is updated after successful fetches and parsing.
- **Related features:** Restaurant listing, restaurant detail, favorites, reviews, profile loading, eventual connectivity support.
- **Relevant files / classes:** RestaurantRepositoryImpl.kt, ReviewRepositoryImpl.kt, UserRepositoryImpl.kt


---

## Caching Strategy

In this section we describe the caching strategies implemented in Sprint 3.

### Flutter

#### Cache 1: [Image cache / in-memory cache / LRU / query cache / map tiles / etc.]
- **Cached resource:** [What is cached]
- **Why caching is needed:** [Reason]
- **Cache type:** [Memory / disk / LRU / library-based / other]
- **Eviction or invalidation rule:** [When the cache is cleared or refreshed]
- **Offline role:** [How cache supports offline behavior]
- **Relevant files / classes:** [List files]

#### Cache 2: [Image cache / in-memory cache / LRU / query cache / map tiles / etc.]
- **Cached resource:** [Write here]
- **Why caching is needed:** [Write here]
- **Cache type:** [Write here]
- **Eviction or invalidation rule:** [Write here]
- **Offline role:** [Write here]
- **Relevant files / classes:** [Write here]

---

### Kotlin

#### Cache 1: Memory cache with TTL
- **Cached resource:** Restaurant lists loaded from Firestore.
- **Why caching is needed:** To avoid repeated network requests, improve response time in restaurant browsing flows, and reduce unnecessary backend access during short periods of repeated navigation.
- **Cache type:** In-memory cache with time-based expiration.
- **Eviction or invalidation rule:** The cache is considered valid only while it is not empty and the elapsed time is under CACHE_TTL_MS (5 minutes). After that, data is fetched again from Firestore.
- **Offline role:** If the network is unavailable, the repository can still return previously loaded restaurant data from memory as a degraded fallback.
- **Relevant files / classes:** RestaurantRepositoryImpl.kt

#### Cache 2: Firestore disk cache / offline cache
- **Cached resource:** Firestore documents for restaurants, restaurant details, users, and reviews.
- **Why caching is needed:** To support eventual connectivity, keep the app usable under unstable networks, and allow previously fetched backend data to remain available without immediate internet access.
- **Cache type:** Local persistent disk-backed cache managed by Firebase Firestore.
- **Eviction or invalidation rule:** Managed by Firebase Firestore persistence policies; in the app code, cache is used explicitly through Source.CACHE when online reads fail.
- **Offline role:** This is the main offline-read mechanism for restaurant lists, restaurant detail, reviews, and user profile fallback.
- **Relevant files / classes:** RestaurantRepositoryImpl.kt, ReviewRepositoryImpl.kt, UserRepositoryImpl.kt