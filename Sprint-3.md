# Sprint 3 Deliverable

## Business Questions (Sprint 3)

In this section we present the business questions implemented for Sprint 3.  
Only include the **new Sprint 3 BQs** here.

### Flutter

<!-- Repeat this block once per team member / BQ -->
### BQ1: [Write the question here]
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
- **[Restaurant discovery and search]**  
  **Description:** [Users can browse restaurants, search by name/category/description/tags, and open restaurant details from the main flows of the app.]  
  **Status in Sprint 3:** [Improved]  
  **Screens / components involved:** [HomeScreen, HomeViewModel, SearchScreen, SearchViewModel, RestaurantDetailScreen, RestaurantRepositoryImpl]  

- **[Favorites and reviews]**  
  **Description:** [Users can save restaurants as favorites, remove them, read reviews, and create reviews that update restaurant metrics.]  
  **Status in Sprint 3:** [Improved]  
  **Screens / components involved:** [FavoritesScreen, FavoritesViewModel, RestaurantReviewsScreen, RestaurantReviewsViewModel, RestaurantDetailScreen, RestaurantDetailViewModel, UserRepositoryImpl, ReviewRepositoryImpl]

- **[Map-based exploration]**  
  **Description:** [Users can view restaurants on Google Maps, open details from markers, and use location-aware exploration.]  
  **Status in Sprint 3:** [Extended]  
  **Screens / components involved:** [MapScreen, MapViewModel, LocationRepositoryImpl, RestaurantRepositoryImpl]  

- **[Authentication and profile]**  
  **Description:** [Users can register, sign in, sign out, and access personalized profile data such as favorites and reviews.]  
  **Status in Sprint 3:** [Improved]  
  **Screens / components involved:** [LoginScreen, LoginViewModel, RegisterScreen, RegisterViewModel, ProfileScreen, ProfileViewModel, UserRepositoryImpl]  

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

#### Storage mechanism 1: [SharedPreferences / Room / DataStore / files / Firebase persistence / other]
- **What is stored:** [Write here]
- **Why this data is stored locally:** [Write here]
- **Persistence scope:** [Write here]
- **How it is read:** [Write here]
- **How it is updated:** [Write here]
- **Related features:** [Write here]
- **Relevant files / classes:** [Write here]

#### Storage mechanism 2: [SharedPreferences / Room / DataStore / files / Firebase persistence / other]
- **What is stored:** [Write here]
- **Why this data is stored locally:** [Write here]
- **Persistence scope:** [Write here]
- **How it is read:** [Write here]
- **How it is updated:** [Write here]
- **Related features:** [Write here]
- **Relevant files / classes:** [Write here]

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

#### Cache 1: [Image cache / video cache / memory cache / disk cache / LRU / other]
- **Cached resource:** [Write here]
- **Why caching is needed:** [Write here]
- **Cache type:** [Write here]
- **Eviction or invalidation rule:** [Write here]
- **Offline role:** [Write here]
- **Relevant files / classes:** [Write here]

#### Cache 2: [Image cache / video cache / memory cache / disk cache / LRU / other]
- **Cached resource:** [Write here]
- **Why caching is needed:** [Write here]
- **Cache type:** [Write here]
- **Eviction or invalidation rule:** [Write here]
- **Offline role:** [Write here]
- **Relevant files / classes:** [Write here]