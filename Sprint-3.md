# Sprint 3 Deliverable

## Business Questions (Sprint 3)

In this section we present the business questions implemented for Sprint 3.  
Only include the **new Sprint 3 BQs** here.

### Flutter

<!-- Repeat this block once per team member / BQ -->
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
### BQ1: [Write the question here]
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

## List of Features Delivered in Sprint 3

In this section we list **all the features delivered in Sprint 3**, including previously built features that are still part of the Sprint 3 delivery.

### Flutter

#### Continued features included in Sprint 3
- **[Feature name]**  
  **Description:** [What the feature does]  
  **Status in Sprint 3:** [Unchanged / Improved / Extended / Bug-fixed]  
  **Screens / components involved:** [List screens or widgets]  

- **[Feature name]**  
  **Description:** [What the feature does]  
  **Status in Sprint 3:** [Unchanged / Improved / Extended / Bug-fixed]  
  **Screens / components involved:** [List screens or widgets]  

#### New or extended Sprint 3 features
- **[Feature name]**  
  **Description:** [What was added or changed for Sprint 3]  
  **Why it matters for Sprint 3:** [Explain relevance]  
  **Screens / components involved:** [List screens or widgets]  

- **[Feature name]**  
  **Description:** [What was added or changed for Sprint 3]  
  **Why it matters for Sprint 3:** [Explain relevance]  
  **Screens / components involved:** [List screens or widgets]  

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

#### EC Scenario 1: [Feature / flow name]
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

#### Strategy 1: [Coroutine / Dispatcher / nested coroutines / Task / etc.]
- **Where it is used:** [Feature, service, repository, or screen]
- **What problem it solves:** [Why this strategy was needed]
- **Implementation summary:** [Short explanation of how it works]
- **UI / main thread impact:** [How it keeps the UI responsive]
- **Relevant files / classes:** [List files]
- **Why this strategy is appropriate in Kotlin:** [Technical justification]

#### Strategy 2: [Coroutine / Dispatcher / nested coroutines / Task / etc.]
- **Where it is used:** [Write here]
- **What problem it solves:** [Write here]
- **Implementation summary:** [Write here]
- **UI / main thread impact:** [Write here]
- **Relevant files / classes:** [Write here]
- **Why this strategy is appropriate in Kotlin:** [Write here]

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