# Sprint 3 Deliverable

# Project Resources

- **Flutter Repository:** [GitHub Repo](https://github.com/MovilesGrupo22/Flutter)
- **Kotlin Repository:** [GitHub Repo](https://github.com/MovilesGrupo22/Kotlin-app.git)

(All issues and milestones are at these repositories)

---

# Ethics Video

YouTube link: [Sprint 3 ethics video](https://www.youtube.com/watch?v=D5DFimvHmmU)

---

## Business Questions (Sprint 3)

In this section we present the business questions implemented for Sprint 3.  


### Flutter

### BQ1: Which restaurants are most frequently compared by students?

#### Type
Type 3

#### Tool
Firebase Analytics / BigQuery / Dashboard

#### Rationale
Understanding which restaurants students compare most frequently helps identify which options generate the most interest and indecision among users. This information is valuable for product decisions such as improving the compare feature, highlighting popular restaurants, or adjusting the restaurant catalog based on actual user interest patterns.

#### Data source / pipeline
The data comes from the `compare_used` event logged in Firebase Analytics every time a user compares two restaurants. This event includes `primary_restaurant_id` and `secondary_restaurant_id` as parameters. Firebase exports these events daily to BigQuery, where a view (`view_most_compared_restaurants`) aggregates the total number of times each restaurant appears in a comparison — either as primary or secondary — and joins with `restaurant_view` events to retrieve the restaurant name.

#### Implementation
- Event logged: `compare_used` with parameters `primary_restaurant_id` and `secondary_restaurant_id`
- BigQuery view: `view_most_compared_restaurants` — uses a `UNION ALL` to count each restaurant's appearances as both primary and secondary in comparisons, then groups by `restaurant_id` and joins with `restaurant_view` events to retrieve `restaurant_name`
- Metric: `times_compared` — total number of times a restaurant appeared in any comparison

#### UI / where it is shown
Displayed in the Looker Studio dashboard through a horizontal bar chart showing `restaurant_name` vs `times_compared` ordered descending, and a supporting table with the exact counts per restaurant.
<img width="1018" height="645" alt="image" src="https://github.com/user-attachments/assets/1d4a089a-8a69-4d3a-8ae8-ca855d17e640" />


---

### BQ2: What are the peak demand time slots for each type of food across the week?

#### Type
Type 4 (Data-driven analytics using events)

#### Tool
Firebase Analytics + Firestore + BigQuery + Looker Studio

#### Rationale
This business question aims to identify patterns in user behavior related to restaurant browsing and demand over time. By understanding peak demand time slots for different food categories (e.g., fast food, coffee, healthy food), the application can optimize recommendations, improve user experience, and support better decision-making for both users and vendors.

This insight is particularly useful for:
- Highlighting trending food categories at specific times
- Improving search and filtering relevance
- Supporting future smart features such as time-based recommendations

#### Data source / pipeline
The data pipeline follows a multi-stage architecture:

1. **Event Generation (Flutter App)**
   - Events such as `restaurant_view` are triggered when users interact with restaurant content.
   - Each event includes metadata such as:
     - category
     - timestamp
     - restaurant_id

2. **Firebase Analytics**
   - Collects raw user interaction events from the mobile app.
   - Ensures real-time tracking of user behavior.

3. **Firestore (Processed Layer)**
   - Custom logic processes events and aggregates them into structured documents.
   - Data is stored in collections such as:
     - `food_demand_events`
     - `food_demand_time_slots`
   - Each document includes:
     - category
     - day_of_week
     - time_slot
     - total_demand_events

4. **BigQuery**
   - Firestore data is exported using the Firestore → BigQuery extension.
   - Enables querying large-scale aggregated data.
   - Used as the main analytical layer.

5. **Looker Studio**
   - Connects directly to BigQuery.
   - Used to visualize demand patterns through dashboards.

#### Implementation
The implementation consists of three main components:

1. **Event Logging in Flutter**
   - When a user views a restaurant, an analytics event is triggered:
     ```dart
     analytics.logEvent(
       name: 'restaurant_view',
       parameters: {
         'restaurant_id': restaurant.id,
         'category': restaurant.category,
       },
     );
     ```

2. **Time Slot Classification**
   - Based on the device timestamp, each event is categorized into time slots such as:
     - Morning (06:00–12:00)
     - Afternoon (12:00–18:00)
     - Evening (18:00–22:00)
     - Night (22:00–06:00)

   - Additionally, the system extracts:
     - Day of week
     - Numeric weekday value

3. **Firestore Aggregation**
   - Events are processed and stored in documents like:
     ```
     friday_2200-0600_night_americana
     ```
   - Each document updates:
     - total_demand_events (incremented per event)

4. **BigQuery Integration**
   - Firestore data is exported automatically via extension.
   - Tables such as:
     - `firestore_export.posts_raw_latest`
   - These are queried to build analytical views.

5. **Looker Dashboard**
   - Visualizations include:
     - Peak demand per category
     - Demand by time slot
     - Demand by weekday

#### UI / where it is shown
The results of this business question are presented in the analytics dashboard:

- **Looker Studio Dashboard**
  - Displays:
    - Peak demand time slots per food category
    - Weekly patterns of usage
    - Comparative demand across categories

- **Potential in-app usage (future work)**
  - This data can be used to:
    - Show "Trending now" sections
    - Recommend restaurants based on current time
    - Highlight popular categories dynamically

<img width="1018" height="645" alt="image" src="https://github.com/user-attachments/assets/1d4a089a-8a69-4d3a-8ae8-ca855d17e640" />

This integration ensures that insights are not only visualized externally but can also enhance the in-app user experience.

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

- **Peak demand analytics (time-slot based)**
**Description**: Tracks user interaction events (restaurant_view) and aggregates them by food category, day of the week, and time slot (morning, afternoon, evening, night) to identify peak demand patterns.  
**Status in Sprint 3**: New — implemented a full analytics pipeline from Firebase Analytics to Firestore and BigQuery, enabling time-based demand analysis per category.  
**Screens / components involved**: RestaurantDetailScreen, RestaurantService, analytics logging layer, Firestore collections (food_demand_events, food_demand_time_slots)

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

- **Food demand time-slot aggregation (analytics pipeline)**  
**Description:** A data aggregation layer that processes raw analytics events into structured demand metrics grouped by category, weekday, and time slot. Each event updates a corresponding Firestore document (e.g., friday_2200-0600_night_americana) with an incremented demand counter.  
**Why it matters for Sprint 3:** Implements a Type 2 Business Question using a real analytics pipeline, transforming raw events into meaningful insights for visualization and decision-making.  
**Screens / components involved:** analytics event logging (restaurant_view), Firestore collections (food_demand_events, food_demand_time_slots), BigQuery export, Looker dashboard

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

#### EC Scenario 1: Home — Restaurant List Browsing

| Category | Description |
|---|---|
| **Feature / flow** | Home screen — restaurant list browsing |
| **Event description** | User opens the app or is actively browsing the restaurant list when the network is lost |
| **Connectivity issue** | No internet / network drops mid-session |
| **System response** | `ConnectivityService.isOnlineStream` emits `false`; `HomeScreen` cancels the Firestore stream subscription and calls `_loadFromLocalIfOffline()` |
| **Offline behavior** | Restaurant list is loaded from SQLite `restaurants` table; filters continue to work via the background isolate; `OfflineBanner` is shown |
| **Recovery behavior** | When the stream emits `true` again, `HomeScreen` re-subscribes to `restaurantsStream()`; Firestore data resumes and SQLite is refreshed with the new batch |
| **Possible antipatterns avoided** | Error screen that blocks navigation; empty list with no explanation; polling the network every N seconds |
| **Caching + retrieval strategy** | Network-first falling back to cache (SQLite); on reconnection, network resumes as primary and cache is updated |
| **Storage type** | SQLite (sqflite) |
| **Stored data type** | JSON-mapped objects (`restaurants` table rows) |

#### EC Scenario 2: Favorites — Viewing Saved Restaurants

| Category | Description |
|---|---|
| **Feature / flow** | Favorites screen — viewing the user's saved restaurants |
| **Event description** | User navigates to the Favorites tab while offline, or loses connection while already on the screen |
| **Connectivity issue** | No internet |
| **System response** | `_isOffline = true`; `_loadFavorites()` calls `_loadFavoritesFromLocal()` instead of the Firestore repository |
| **Offline behavior** | Favorite IDs are read from SQLite `user_favorites`; full restaurant objects are read from SQLite `restaurants`; the list is shown with an `OfflineProtectedNotice`; the heart toggle is disabled with a SnackBar |
| **Recovery behavior** | `ConnectivityService.isOnlineStream` fires `true`; `_loadFavorites()` switches back to the Firestore repository and refreshes the list |
| **Possible antipatterns avoided** | Silent failure when toggling favorites offline; showing an empty screen with no message; crashing on a null Firestore response |
| **Caching + retrieval strategy** | Cache-first (SQLite) when offline; network-first (Firestore) when online |
| **Storage type** | SQLite (sqflite) — two tables: `restaurants` and `user_favorites` |
| **Stored data type** | Objects (`restaurants`) and key pairs (`user_id`, `restaurant_id`) |



#### EC Scenario 3: [Feature / flow name]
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

#### EC Scenario 4: Offline-safe analytics event tracking

| Category | Description |
|----------|------------|
| Feature / flow | Restaurant interaction tracking (restaurant_view events) |
| Event description | Each time a user opens a restaurant detail screen, an analytics event is logged with category and timestamp |
| Connectivity issue | User may be offline when the event is triggered |
| System response | Firebase Analytics queues events locally on the device |
| Offline behavior | Events are stored temporarily and not lost |
| Recovery behavior | Events are automatically sent to Firebase when connectivity is restored |
| Possible antipatterns avoided | Avoids blocking UI or losing analytics data when offline |
| Caching + retrieval strategy | Firebase internal event queue (managed by SDK) |
| Storage type | Local SDK-managed temporary storage |
| Stored data type | Analytics events (restaurant_view with parameters) |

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

#### Strategy 1: Stream + StreamSubscription

- **Where it is used:** `HomeScreen` (Firestore restaurant stream), `ConnectivityService` (network state stream), `FavoritesScreen` (connectivity subscription)
- **What problem it solves:** The app needs to react to two external event sources — Firestore data pushes and network state changes — without blocking the UI or polling at a fixed interval.
- **Implementation summary:** `ConnectivityService` wraps `connectivity_plus` and exposes a `Stream<bool>` mapped from `onConnectivityChanged`. `HomeScreen` and `FavoritesScreen` subscribe via `StreamSubscription`; each emission triggers a `setState` that switches the data source (Firestore vs SQLite). Subscriptions are cancelled in `dispose()` to prevent memory leaks.
- **Main thread / UI impact:** The Dart event loop delivers stream events between frames on the main thread, so no UI work is blocked. Heavy work triggered by an emission is handed off to an isolate (Strategy 2).
- **Relevant files / classes:** `lib/data/services/connectivity_service.dart`, `lib/features/home/home_screen.dart`, `lib/features/favorites/favorites_screen.dart`, `RestaurantService.restaurantsStream()`
- **Why this strategy is appropriate in Flutter:** Dart's `Stream` API integrates natively with `StreamBuilder` and `StreamSubscription`; it is the idiomatic mechanism for push-based reactive updates in Flutter, and it composites naturally with `async/await` in the same codebase.

#### Strategy 2: Background Isolate (compute)

- **Where it is used:** `RestaurantFilterIsolate` called from `HomeScreen._applyFiltersAsync()`
- **What problem it solves:** Applying four simultaneous filters (category, price range, open-only, top-rated) over potentially hundreds of restaurant objects is a CPU-bound operation. Running it on the main isolate causes frame drops at 60 fps.
- **Implementation summary:** A top-level function `_filterRestaurantsInIsolate(Map<String, dynamic> params)` receives the full restaurant list and all active filter values, applies `.where()` conditions, and returns the filtered list. It is invoked via `compute()`, which spawns a new Dart isolate for each call.
- **Main thread / UI impact:** The main thread is completely free while the isolate runs. The UI remains responsive at 60 fps; the list updates only after the isolate returns the filtered result.
- **Relevant files / classes:** `lib/data/services/restaurant_filter_isolate.dart`, `lib/features/home/home_screen.dart`
- **Why this strategy is appropriate in Flutter:** `compute()` is Flutter's high-level API for one-shot CPU-intensive tasks; it abstracts `Isolate.spawn` and message-port boilerplate. It is the recommended approach for tasks that would otherwise jank the UI, such as JSON parsing or list processing.

#### Strategy 3: Future + async/await + Future.wait (parallel I/O)

- **Where it is used:** All services and screens — Firestore reads, SQLite queries, cache lookups, connectivity checks
- **What problem it solves:** I/O operations (Firestore, SQLite, SharedPreferences) are inherently asynchronous. Blocking the main thread waiting for them would freeze the UI. Additionally, some screens need two independent reads that have no dependency on each other.
- **Implementation summary:** All service methods are `async` and return `Future<T>`. Independent reads are combined with `Future.wait([...])` to execute them in parallel. Every `await` that precedes a `setState` or a `Navigator` call is guarded with `if (!mounted) return` to prevent calling `setState` on a disposed widget.
- **Main thread / UI impact:** `async/await` yields control back to the event loop at each `await`, so the UI thread is never blocked. `Future.wait` halves the waiting time when two SQLite reads are needed simultaneously (e.g., offline favorites load).
- **Relevant files / classes:** `lib/features/favorites/favorites_screen.dart` (`Future.wait` for offline load), `lib/features/restaurant/restaurant_detail_screen.dart`, `lib/data/services/local_database_service.dart`, `lib/data/services/restaurant_service.dart`
- **Why this strategy is appropriate in Flutter:** `async/await` is the standard Dart concurrency model for I/O-bound work; it is non-blocking, readable, and composable. `Future.wait` is the idiomatic way to run multiple independent futures in parallel without introducing manual `Isolate` coordination.

#### Strategy 4: Async event logging + Firestore aggregation

- **Where it is used:** RestaurantDetailScreen (event trigger), analytics service, Firestore aggregation logic  
- **What problem it solves:** Logging analytics events and updating demand metrics should not block the UI thread  
- **Implementation summary:** Event logging is executed asynchronously using Firebase Analytics (non-blocking). Firestore updates (aggregation of time slots) are also handled asynchronously, ensuring UI responsiveness  
- **Main thread / UI impact:** No blocking occurs; user interactions remain smooth even when events are being processed and sent  
- **Relevant files / classes:** analytics service layer, RestaurantDetailScreen, Firestore integration logic  
- **Why this strategy is appropriate in Flutter:** Flutter’s async/await model allows non-blocking I/O operations; Firebase SDK already operates asynchronously, making it ideal for background analytics processing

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

#### Storage mechanism 1: SharedPreferences

- **What is stored:** Active filter state — selected category (`String`), open-only flag (`bool`), top-rated flag (`bool`), and selected price range (`String`).
- **Why this data is stored locally:** Without persistence, every app restart resets the user's filters to their defaults, forcing them to re-select preferences every session. SharedPreferences provides instant key-value storage for lightweight primitive data.
- **Persistence scope:** Long-term — survives app restarts and device reboots; cleared only on app uninstall.
- **How it is read:** `_loadSavedPreferences()` is called inside `HomeScreen.initState()` before the first Firestore emission; all four values are read and applied immediately.
- **How it is updated:** Each filter toggle calls the corresponding `PreferencesService.save*()` method in a fire-and-forget pattern (not `await`ed) so the UI is never delayed by the write.
- **Related features:** Restaurant list filtering (HomeScreen), category chips, open-only toggle, top-rated toggle, price range selector.
- **Relevant files / classes:** `lib/data/services/preferences_service.dart`, `lib/features/home/home_screen.dart`

#### Storage mechanism 2: SQLite (sqflite)

- **What is stored:** Full restaurant catalog (`restaurants` table — id, name, category, rating, price range, open status, image URL, address, tags, cached_at timestamp) and user favorite IDs (`user_favorites` table — user_id, restaurant_id composite key).
- **Why this data is stored locally:** To guarantee offline browsing. Firestore requires an internet connection; SQLite provides a deterministic, always-available local copy of the data the user last saw online.
- **Persistence scope:** Long-term — survives app restarts; `cached_at` timestamp is stored for a future expiration policy. Data is overwritten on each Firestore emission via `ConflictAlgorithm.replace`.
- **How it is read:** `getRestaurants()` returns the full list (offline home and favorites). `getRestaurantById(id)` performs a `WHERE id = ?` primary-key lookup (O(1)) for the detail screen. `getFavoriteIds(userId)` returns favorite IDs for the offline favorites path.
- **How it is updated:** `insertRestaurants(List<Restaurant>)` is called inside the Firestore stream listener on every emission, using `batch.commit(noResult: true)` for efficiency. `insertFavorite / removeFavorite` are called inside `UserService.toggleFavoriteRestaurant()` immediately after the Firestore write, wrapped in a `try/catch` to avoid interrupting the primary operation.
- **Related features:** Offline home screen, offline favorites screen, offline restaurant detail, offline-aware favorite toggle.
- **Relevant files / classes:** `lib/data/services/local_database_service.dart`, `lib/features/home/home_screen.dart`, `lib/features/favorites/favorites_screen.dart`, `lib/features/restaurant/restaurant_detail_screen.dart`, `lib/data/services/user_service.dart`

#### Storage mechanism 3: Analytics event buffering (Firebase SDK)

- **What is stored:** Pending analytics events generated by user interactions  
- **Why this data is stored locally:** To prevent data loss when the device is offline  
- **Persistence scope:** Short-term — until events are successfully sent to Firebase servers  
- **How it is read:** Managed internally by Firebase Analytics SDK (not directly accessed by the app)  
- **How it is updated:** Each call to analytics.logEvent() adds a new event to the local queue  
- **Related features:** Demand analysis (BQ2), user interaction tracking  
- **Relevant files / classes:** analytics logging layer, RestaurantDetailScreen  

This mechanism complements SQLite and SharedPreferences by ensuring that analytics data is reliable even under intermittent connectivity.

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

#### Cache 1: LRU In-memory Cache — Restaurant Objects

- **Cached resource:** Individual `Restaurant` objects, keyed by restaurant ID.
- **Why caching is needed:** Every time the user opens a `RestaurantDetailScreen`, the app would otherwise re-fetch the restaurant from Firestore. With an LRU cache, the second and subsequent opens of the same restaurant are served in O(1) from memory, with zero network cost.
- **Cache type:** In-memory, LRU (Least Recently Used) eviction, implemented with `LinkedHashMap` (from `dart:collection`) to preserve access order. Capacity: 30 entries.
- **Eviction or invalidation rule:** Capacity-based: when the cache reaches `maxSize = 30`, the least recently accessed entry is removed automatically. Explicit invalidation: `RestaurantService.invalidateCache()` is called when the user toggles a favorite.
- **Offline role:** When a restaurant was accessed during an online session, it stays in the LRU for the rest of that session. If the connection drops, `_fetchRestaurant()` hits the LRU first and returns the object without touching the network or SQLite.
- **Relevant files / classes:** `lib/data/services/lru_cache.dart`, `lib/data/services/restaurant_service.dart`

#### Cache 2: LRU In-memory Cache — User Profiles

- **Cached resource:** `UserProfile` objects, keyed by user UID.
- **Why caching is needed:** `getCurrentUserProfile()` and `getFavoriteRestaurantIds()` were both reading from Firestore on every call. Since favorite IDs are a field of the `UserProfile` document, a single LRU hit bypasses both reads entirely.
- **Cache type:** In-memory, LRU eviction, same `LruCache<K, V>` implementation. Capacity: 10 entries.
- **Eviction or invalidation rule:** Capacity-based (10 profiles). Explicit invalidation: `_profileCache.remove(uid)` is called inside `toggleFavoriteRestaurant()` so the next profile read fetches the updated document from Firestore instead of serving stale favorite data.
- **Offline role:** If the profile was read during an online session, it remains in the LRU and can be used to retrieve favorite IDs without Firestore during the same session.
- **Relevant files / classes:** `lib/data/services/lru_cache.dart`, `lib/data/services/user_service.dart`

#### Cache 3: 60-second List Cache — Full Restaurant List

- **Cached resource:** The complete `List<Restaurant>` returned by the last Firestore query, held in `RestaurantService._cache`.
- **Why caching is needed:** Multiple widgets can trigger `getRestaurants()` within a short window (e.g., on tab switches). A TTL-based in-memory cache prevents redundant Firestore reads when the data is unlikely to have changed.
- **Cache type:** In-memory, TTL-based (Time-To-Live = 60 seconds). Implemented with a `DateTime _cacheTime` field; the cache is considered stale if `DateTime.now().difference(_cacheTime).inSeconds > 60`.
- **Eviction or invalidation rule:** Time-based: expires after 60 seconds. Explicit invalidation: `invalidateCache()` sets `_cache = null` immediately (e.g., after a favorite toggle).
- **Offline role:** Acts as the second fallback layer in the cascade (after LRU, before Firestore). If a list was fetched within the last 60 seconds and the connection drops, screens that call `getRestaurants()` can still receive data without touching SQLite.
- **Relevant files / classes:** `lib/data/services/restaurant_service.dart`

#### Cache 4: Disk Image Cache — CachedNetworkImage

- **Cached resource:** Restaurant cover images fetched from their remote URL.
- **Why caching is needed:** Loading the same image from the network on every `RestaurantCard` render causes visible latency and unnecessary data usage, especially when scrolling through the list repeatedly.
- **Cache type:** Disk-based, managed by the `cached_network_image: ^3.4.1` library. Images are stored in the app's cache directory on first download and served from disk on all subsequent renders.
- **Eviction or invalidation rule:** Managed automatically by the library (OS cache pressure eviction). No manual invalidation is implemented; if the image URL changes in Firestore, the new URL triggers a fresh download.
- **Offline role:** Once an image has been downloaded during an online session, it is available from disk even without a network connection. `errorWidget` (image_not_supported icon) is shown if the image was never cached and the device is offline.
- **Relevant files / classes:** `lib/shared/widgets/restaurant_card.dart`

#### Cache 5: Aggregated analytics data (Firestore → BigQuery)

- **Cached resource:** Pre-aggregated demand metrics per category, day, and time slot  
- **Why caching is needed:** Instead of querying raw events repeatedly, aggregated data is stored once and reused for analytics dashboards  
- **Cache type:** Persistent (Firestore documents + BigQuery tables)  
- **Eviction or invalidation rule:** Incremental updates — values are updated on each new event rather than recomputed  
- **Offline role:** Aggregation continues once events are synced; no dependency on real-time queries  
- **Relevant files / classes:** Firestore collections (food_demand_time_slots), BigQuery export tables  

This reduces computational overhead and enables efficient dashboard queries.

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