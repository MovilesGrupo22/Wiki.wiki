# Sprint 4 Deliverable

---

# Project Resources

- **Flutter Repository:** [GitHub Repo](https://github.com/MovilesGrupo22/Flutter)
- **Kotlin Repository:** [GitHub Repo](https://github.com/MovilesGrupo22/Kotlin-app.git)

---

# Ethics

## Ethics Component Video

YouTube link: `<insert ethics video link>`

---

# Value Proposition

Our app creates value by making restaurant discovery faster, more reliable, and more personalized for users. The application allows users to browse restaurants, inspect detailed information, search and filter options, read reviews, save relevant restaurants, and return to recently viewed restaurants without having to repeat the same search process. By combining an intuitive user experience with local storage, caching, eventual connectivity, and asynchronous processing, the app improves the way users compare restaurants and make food-related decisions.

At the same time, the platform generates important behavioral and operational insights that can help restaurant owners or app administrators understand how users interact with the service. Data such as restaurant visits, ratings, reviews, search behavior, filters, saved restaurants, and recently viewed restaurants can support better recommendations, visibility strategies, and business decisions. These insights also support a sustainable revenue model based on promoted restaurant visibility, analytics services, and sponsored recommendations, while keeping the app useful and accessible for regular users.

The value proposition is supported by the implemented features, the implemented business questions, the proposed revenue model, and the collected data. The data is used to improve reliability, optimize the user experience, support restaurant discovery, and provide business value without breaking the user flow.

---

# Micro-Optimization Strategies

## A. Profiling BEFORE Optimization

### Scenario

We profiled the Home screen reload when returning to Home during normal navigation.

### Tooling

- Flutter DevTools
- Performance tab
- CPU Profiler tab
- Profile mode
- Android arm64 device
- Impeller renderer

### BEFORE Profiling Evidence

<img width="700" alt="Home Profiling Before Optimization" src="<insert image link>" />

### Analysis Before Optimization

DevTools showed visible UI jank when Home was loaded again. The app still had a high average FPS, around 117-118 FPS, but some individual frames exceeded the frame budget.

Worst relevant frame:

```text
Frame: 10861
Build: 10.8 ms
Layout: 5.6 ms
Raster: 2.6 ms
```

At around 120 FPS, the frame budget is approximately 8.33 ms. Build + Layout took around 16.4 ms, which explains the jank.

CPU Profiler also showed that most time was spent in Flutter's frame pipeline:

```text
_drawFrame: 65.20 ms
SchedulerBinding.handleDrawFrame: 65.20 ms
WidgetsBinding.drawFrame: 61.34 ms
ComponentElement.performRebuild: 2.42 ms
```

The bottleneck was mainly UI rebuild and layout work, not GPU rasterization. The Home screen was doing unnecessary work when returning to the view, especially because restaurant data, filters, and UI elements were being processed too frequently.

---

## B. Optimization Implementation

The optimization focused on reducing rebuild and layout work in `HomeScreen`.

### 1. Removed duplicated stream-driven rebuilds

Before, Home used both a manual stream subscription and a `StreamBuilder`. Now Home keeps one source of state through the stream subscription.

```dart
_streamSubscription = _restaurantsStream.listen((restaurants) {
  _setRestaurants(restaurants);
  _applyFiltersAsync();
  _loadTrendingRestaurants(sourceRestaurants: restaurants);
  unawaited(LocalDatabaseService.instance.insertRestaurants(restaurants));
});
```

### Problem Solved

- Avoids duplicated stream-driven rebuilds.
- Reduces unnecessary UI work.
- Keeps restaurant state updates centralized.
- Allows local persistence to run without blocking the user interface.

---

### 2. Cached filter options

Categories and price options are now calculated only when restaurant data changes, instead of during every build.

```dart
void _setRestaurants(List<Restaurant> restaurants) {
  setState(() {
    _allRestaurants = restaurants;
    _categoryOptions = _repository.extractCategories(restaurants);
    _priceOptions = _repository.extractPriceRanges(restaurants);
  });
}
```

### Problem Solved

- Avoids recalculating categories and prices during every rebuild.
- Reduces CPU work during Home rendering.
- Makes the filter UI more stable and efficient.

---

### 3. Lazy restaurant list rendering

The restaurant list was changed from eager widget creation to `ListView.builder`.

```dart
ListView.builder(
  itemCount: itemCount,
  itemBuilder: (context, index) {
    final restaurant = _filteredRestaurants[index - headerWidgets.length];
    return _buildRestaurantListItem(context, restaurant);
  },
)
```

### Problem Solved

- Prevents the app from building every restaurant card at once.
- Reduces build and layout time.
- Improves scalability as the restaurant list grows.

---

### 4. Ignored stale filter results

If multiple filter operations run close together, only the latest result updates the UI.

```dart
final runId = ++_filterRunId;
final result = await RestaurantFilterIsolate.run(params);
if (!mounted || runId != _filterRunId) return;
```

### Problem Solved

- Prevents outdated filtering results from updating the UI.
- Avoids inconsistent restaurant lists.
- Improves responsiveness when the user changes filters quickly.

---

### 5. Reduced repaint impact

Restaurant cards were isolated with `RepaintBoundary` to reduce unnecessary repaint work.

```dart
RepaintBoundary(
  child: RestaurantCard(
    restaurant: restaurant,
  ),
)
```

### Problem Solved

- Reduces unnecessary raster work.
- Keeps restaurant card rendering more isolated.
- Improves scrolling stability.

---

## C. Profiling AFTER Optimization

### AFTER Profiling Evidence

<img width="700" alt="Home Profiling After Optimization" src="<insert image link>" />

### Analysis After Optimization

After implementing the changes, CPU Profiler showed much lower self-time values in the recorded sample.

Relevant CPU Profiler values after optimization:

```text
_reportTaskEvent: 7.35 ms
FlutterView._render: 4.01 ms
PlatformDispatcher._scheduleFrame: 3.67 ms
Object.runtimeType: 3.34 ms
Element.findAncestorWidgetOfExactType: 1.67 ms
```

The Performance tab still reported some jank frames during the run, but the timeline showed the Home frame work distributed more cleanly through the pipeline. The list is now lazy-rendered, so Home no longer builds every restaurant card at once when returning to the screen.

Average FPS remained high:

```text
After average FPS: around 118 FPS
```

---

## D. Result

The optimization reduced unnecessary Home rebuild work by:

- Removing the duplicated `StreamBuilder` rebuild path.
- Avoiding repeated category and price extraction inside `build`.
- Lazily building restaurant cards.
- Preventing stale isolate results from updating the UI.
- Isolating restaurant cards with `RepaintBoundary`.

The main improvement is reduced UI-thread work during Home reload. Some jank remains, but the expensive full-list rebuild pattern was removed, making the screen more scalable as the number of restaurants grows.

---

## E. Files Changed

- `lib/features/home/home_screen.dart`

---

# Multi-Threading / Concurrency Strategy

## Home Filtering with Isolate / Async Filtering

### Explanation

The Home screen uses an asynchronous filtering flow to avoid blocking the UI when filters are applied to the restaurant list. The filtering process is executed outside the direct build flow and only the latest valid result is used to update the interface.

### Justification

This improves responsiveness because filtering restaurant data can become expensive as the list grows. By preventing stale results from updating the UI, the app avoids inconsistent states and unnecessary rebuilds.

### Evidence

<img width="350" alt="Home Filtering Evidence" src="<insert image link>" />

### Multi-threading / Concurrency

The app uses asynchronous execution for restaurant filtering. A run id is used to ignore stale results when multiple filter operations happen close together.

```dart
final runId = ++_filterRunId;
final result = await RestaurantFilterIsolate.run(params);
if (!mounted || runId != _filterRunId) return;
```

### Eventual Connectivity

If the restaurant data has already been cached or stored locally, filters can still be applied to the available local dataset.

### Caching

The feature works with the current restaurant list already loaded into the app state or local snapshot, reducing unnecessary remote requests during filtering.

### Local Storage

The feature does not directly persist filter results, but it can operate on restaurant data that was previously stored locally.

---

## Local Database Writes

### Explanation

Local database writes, such as saving recently viewed restaurants or storing restaurant snapshots, are executed asynchronously.

### Justification

This prevents the UI from freezing when the app stores data locally after the user opens a restaurant detail or when restaurant data is refreshed.

### Evidence

<img width="350" alt="Local Database Async Evidence" src="<insert image link>" />

### Code Evidence

```dart
unawaited(LocalDatabaseService.instance.insertRestaurants(restaurants));
```

---

# Sprint 4 Feature: Recently Viewed Restaurants

## Feature Summary

We implemented a new feature that keeps track of the restaurants recently opened by the user.

This helps users return quickly to restaurants they were exploring without searching again.

---

## New View

New screen:

```text
RecentlyViewedScreen
Route: /recently-viewed
```

The screen shows the last restaurants opened by the user and allows opening the restaurant detail again. It also includes an option to clear the local history.

---

## Local Storage Strategy

The feature uses SQLite through `LocalDatabaseService`.

A new table was added:

```sql
recently_viewed (
  restaurant_id TEXT PRIMARY KEY,
  viewed_at INTEGER NOT NULL
)
```

When a restaurant detail is opened, the app stores it locally:

```dart
LocalDatabaseService.instance.recordRecentlyViewed(restaurant);
```

The app keeps the latest 20 recently viewed restaurants.

---

## Eventual Connectivity

The feature works with locally cached restaurant data. Once a restaurant has been opened and stored, it can appear in the Recently Viewed screen even if the device later has limited connectivity.

---

## Caching

The feature benefits from locally available restaurant snapshots. If the restaurant was already loaded and stored, the app can reuse the available local information instead of requiring a full remote reload.

---

## Multi-threading / Concurrency

The database write is executed asynchronously, so storing the recently viewed restaurant does not block the UI when the user opens a restaurant detail.

---

## Files Changed

- `lib/features/recently_viewed/recently_viewed_screen.dart`
- `lib/data/services/local_database_service.dart`
- `lib/features/restaurant/restaurant_detail_screen.dart`
- `lib/features/home/home_screen.dart`
- `lib/app/routes.dart`

---

# Sprint 4 Feature: Dark Mode and Context-Aware Brightness

## Explanation

The app now includes a dark mode that can be changed from the user profile. Additionally, the app can respond to context-aware brightness behavior, activating dark mode when low light is detected.

## Justification

This improves accessibility and comfort by adapting the interface to the user's environment. It also supports user preference because the mode can be changed from the profile instead of being fixed.

## Evidence

<img width="350" alt="Dark Mode Evidence" src="<insert image link>" />

## Local Storage

The selected theme preference can be stored locally so the app remembers the user's selected mode after closing and reopening the app.

## Eventual Connectivity

This feature does not depend on internet connectivity because it uses local preferences and device context.

## Caching

No remote cache is required. The relevant value is a lightweight local preference.

## Multi-threading / Concurrency

The feature reacts to sensor/context changes without blocking the UI.

---

# Sprint 4 Feature: Connectivity Indicator

## Explanation

The app includes a visual connectivity indicator in the top section of the interface. The indicator changes depending on whether the device is online or offline.

## Justification

This improves transparency because users can understand whether the app is connected before performing actions that depend on internet access. It also supports eventual connectivity by making the connectivity state visible instead of letting actions fail silently.

## Evidence

<img width="350" alt="Connectivity Indicator Evidence" src="<insert image link>" />

## Eventual Connectivity

The indicator supports offline-aware behavior across the app by clearly communicating the current connection state.

## Multi-threading / Concurrency

Connectivity monitoring runs asynchronously and updates the UI when the network state changes.

## Local Storage

No persistent local storage is required for the indicator itself.

## Caching

No cache is required for the indicator itself, but it helps the user understand when cached or local fallback data may be shown.

---

# Sprint 4 Feature: Protected Offline Views

## Explanation

Several views that require internet access now include offline protection. When the device is offline, the app shows a clear message or notice instead of failing silently.

## Justification

This improves reliability because users receive direct feedback when a network-dependent action cannot be completed. It also prevents broken flows in login, remote data loading, review submission, or other online-only features.

## Evidence

<img width="350" alt="Protected Offline Views Evidence" src="<insert image link>" />

## Eventual Connectivity

The app detects when there is no connection and either uses a local fallback or blocks the action with a clear message.

## Local Storage

Some protected flows use local drafts or local snapshots when available.

## Caching

Some protected flows use cached restaurant data or locally stored snapshots.

## Multi-threading / Concurrency

Connectivity checks and remote calls are handled asynchronously to avoid blocking the UI.

---

# Implemented Features

| Implemented Feature | Sprint | Local Storage Strategy(ies) | Multi-threading Strategy(ies) | Caching Strategy(ies) | Eventual Connectivity Strategy(ies) |
|---|---:|---|---|---|---|
| Users can register with email and password. Input is validated, the account is created, and the user can access the app. | 2 | Flutter: SharedPreferences or local auth state for session continuity. Kotlin: no dedicated persistent local storage is required for registration itself. | Flutter: Future/async calls for authentication flow. Kotlin: Firebase authentication is executed asynchronously from ViewModels using coroutines and `viewModelScope.launch`. | Flutter: local session state cached for continuity. Kotlin: no dedicated cache is used for registration itself. | Network-only authentication is protected with offline notices or local continuation when available. Kotlin: registration is network-dependent, but failures are surfaced through the async error flow without blocking the UI. |
| Users can login with email and password. Input is validated and the user can enter the home page in their own account. | 2 | Flutter: SharedPreferences persists login/session state. Kotlin: user-related continuity is partially supported through Firestore local cache and app-side session state. | Flutter: async/await for login and session restore. Kotlin: login flow is handled asynchronously using coroutines and Firebase `await()` calls. | Flutter: session state cached locally. Kotlin: user/profile reads can later fall back to cached Firestore data where available. | Login is protected when offline; the app shows clear feedback instead of failing silently. Kotlin: login is still network-dependent, but downstream profile/user reads can reuse cached Firestore data. |
| Users can browse restaurants from the Home screen. | 2 | Flutter: restaurant snapshots can be inserted into local database. Kotlin: `DataStore` persists the last selected Home filter, and repositories keep last-known restaurant data in memory. | Flutter: remote data is loaded asynchronously through repositories/streams. Kotlin: restaurant loading runs asynchronously with coroutines in `HomeViewModel` using `viewModelScope.launch` and reactive `StateFlow`. | Flutter: restaurant list cache/local snapshot. Kotlin: restaurant list uses memory cache with TTL and Firestore cache fallback. | Cached or locally available restaurants are shown when connection is limited. Kotlin: Home follows a network-first strategy with fallback to `Source.CACHE` and last-known in-memory restaurant data. |
| Users can open restaurant detail pages. | 2 | Flutter: opened restaurants can be recorded locally. Kotlin: Sprint 4 also records recently viewed restaurant snapshots locally through `DataStore`. | Flutter: detail loading and local writes are asynchronous. Kotlin: detail loading uses coroutines and asynchronous Firebase calls, and local writes such as recently viewed persistence are also asynchronous. | Flutter: detail data can be reused from local snapshots. Kotlin: restaurant detail can reuse repository cache and Firestore cache when available. | If the restaurant was previously loaded, local data can support limited offline behavior. Kotlin: cached/local repository data can support degraded detail reads. |
| Users can search restaurants and filter the list. | 2 | Flutter: filters operate on loaded or locally available restaurant data. Kotlin: filtering operates on already loaded restaurant data, and Home restores the last selected filter from `DataStore`. | Flutter: async filtering and isolate strategy for expensive filtering. Kotlin: search and filtering are handled asynchronously through ViewModel coroutines and reactive UI state updates. | Flutter: current restaurant list/local snapshot reduces repeated remote requests. Kotlin: filtering reuses the already loaded and cached restaurant dataset instead of forcing a new remote request. | Filters can still be applied to available local data when offline. Kotlin: search/filter flows can work over locally available restaurant data when fresh network data is not available. |
| Users can read and create reviews. | 2 | Flutter: review drafts can be stored locally when submission is not possible. Kotlin: no full local draft queue is implemented for reviews. | Flutter: review submission is handled asynchronously. Kotlin: review reads and writes use coroutines and Firebase `await()` calls. | Flutter: cached/local draft support. Kotlin: review lists can fall back to Firestore cache and last-known in-memory review data. | Offline review submission is protected with warning, draft, or pending sync behavior. Kotlin: review reading has offline-aware fallback, but write-side offline behavior is still limited and does not implement a full deferred sync queue. |
| Users can save or favorite restaurants. | 3 | Flutter: favorite IDs or saved state can be stored locally. Kotlin: no dedicated persistent local favorites database is implemented; favorites rely mainly on backend user data plus cache fallback. | Flutter: favorite updates are handled asynchronously. Kotlin: favorite actions are performed asynchronously from ViewModels using coroutines. | Flutter: favorite state can be cached locally. Kotlin: user and restaurant data can be reused from Firestore cache and repository fallback. | Local state can be preserved and reconciled when internet returns. Kotlin: favorite-related reads benefit from cached user/restaurant data, but write-side offline behavior is still limited. |
| Search history is stored after user searches. | 3 | Flutter: search terms are saved in local storage. Kotlin: no dedicated local search history persistence is currently implemented. | Flutter: local reads/writes are asynchronous. Kotlin: search state is still handled asynchronously in the ViewModel layer. | Flutter: recent searches are reused locally. Kotlin: current search operates over the loaded restaurant dataset and repository cache. | Search history remains available without internet. Kotlin: filtering/searching can still work over already loaded restaurant data, but local search history itself is not persisted. |
| Local restaurant snapshots are stored for offline fallback. | 3 | Flutter: restaurant snapshots are stored in local database. Kotlin: last-known restaurant/user/review snapshots are kept through repository memory state and Firestore local persistence. | Flutter: inserts are executed asynchronously using `unawaited(...)` where useful. Kotlin: repositories use suspend functions, coroutines, and Firebase `await()` to retrieve data asynchronously. | Flutter: network then local fallback. Kotlin: memory cache, TTL-based restaurant cache, and Firestore local cache are used together. | If the network fails, the app can use locally available restaurant data. Kotlin: repositories follow a network-first strategy with `Source.CACHE` fallback and last-known in-memory fallback. |
| Review drafts are preserved locally. | 3 | Flutter: draft review service stores unfinished content. Kotlin: no local review draft persistence is currently implemented. | Flutter: local draft saves are asynchronous. Kotlin: review flows still run asynchronously through coroutines. | Flutter: local draft cache. Kotlin: read-side review fallback uses Firestore cache and in-memory repository state. | Prevents lost content when internet is unavailable. Kotlin: this exact draft-preservation strategy is not implemented for reviews. |
| Recently viewed restaurants are stored and shown in a new screen. | 4 | Flutter: SQLite table `recently_viewed` stores restaurant id and timestamp. Kotlin: `DataStore` stores a local snapshot for each recently viewed restaurant, including id, name, category, rating, price range, image URL, open status, and viewed timestamp. | Flutter: local database writes are asynchronous and do not block UI. Kotlin: local writes are performed asynchronously from the detail flow and the screen state is exposed through coroutines and `StateFlow`. | Flutter: local-first strategy using restaurant snapshots. Kotlin: the feature uses a lightweight local snapshot cache for recently opened restaurants. | Previously opened restaurants remain available with limited connectivity. Kotlin: the recently viewed list remains available from device-local storage even with limited connectivity. |
| Home filtering is optimized with async/isolate processing. | 4 | Flutter: operates on local or already loaded restaurant data. Kotlin: Home filtering operates on already loaded restaurant data and reuses persisted filter state from `DataStore`. | Flutter: `RestaurantFilterIsolate.run(params)` and stale result protection with `_filterRunId`. Kotlin: Home uses coroutines and reactive state updates; Sprint 4 also introduced micro-optimizations such as lifecycle-aware collection and stable lazy-list keys to reduce reload cost. | Flutter: avoids repeated remote calls by filtering current/local dataset. Kotlin: filtering works over the already loaded restaurant dataset and benefits from restaurant caching and cached images in Home. | Filters work on available local data if offline. Kotlin: Home filters can still operate over the available local/cached restaurant list. |
| Dark mode can be changed from the user profile and can react to low light. | 4 | Flutter: theme preference stored locally. Kotlin: no equivalent Kotlin Sprint 4 dark-mode local preference feature is currently implemented. | Flutter: sensor/context reactions update UI without blocking. Kotlin: not implemented as a dedicated Kotlin feature. | Flutter: local preference reused across sessions. Kotlin: not implemented as a dedicated Kotlin feature. | Does not require internet connection. Kotlin: not implemented as a dedicated Kotlin feature. |
| Connectivity indicator shows online/offline status. | 4 | No persistent storage required. Kotlin: no equivalent dedicated connectivity indicator feature is currently implemented. | Flutter: connectivity monitoring runs asynchronously. Kotlin: network-dependent flows are still handled asynchronously through coroutines and repository reads. | No cache required directly. Kotlin: repositories still rely on cache fallback even without a dedicated indicator. | User can understand when cached/local fallback behavior may be used. Kotlin: no dedicated indicator is currently shown, but repository fallback strategies still support degraded behavior. |
| Protected offline views show notices when internet is required. | 4 | Flutter: local drafts or snapshots are used where available. Kotlin: local snapshots and cached repository data are used where available, especially in restaurant, review, user, recently viewed, and meal-planner flows. | Flutter: connectivity checks and remote calls are asynchronous. Kotlin: remote calls, listeners, and fallback reads are handled asynchronously through coroutines, flows, and Firebase `await()` calls. | Flutter: cached restaurant data/local snapshots are used when possible. Kotlin: restaurant cache, Firestore cache, image cache, and local `DataStore` snapshots are used where applicable. | Network-only actions are blocked with feedback or replaced with local fallback when possible. Kotlin: key read flows degrade through cache fallback, although write-side eventual connectivity remains less robust than read-side behavior. |
| Community feed shows recent reviews in real time. | 4 | Flutter: if implemented in Flutter, local Firestore persistence or local snapshot strategy may support continuity. Kotlin: no dedicated app-managed local database is used for the feature itself. | Flutter: realtime updates typically rely on streams or listeners. Kotlin: `CommunityFeedRepositoryImpl` uses `callbackFlow` and Firestore listeners for reactive asynchronous updates. | Flutter: stream-backed cache if implemented. Kotlin: Firestore local cache can retain previously observed review feed data. | Realtime data can degrade to locally available information when connectivity is limited. Kotlin: previously cached Firestore feed data can still support degraded read behavior. |
| Restaurant image gallery supports multiple images per restaurant. | 4 | Flutter: if implemented, local image provider or disk cache may support continuity. Kotlin: no dedicated persistent app-managed storage is used for the gallery itself. | Flutter: image loading is asynchronous. Kotlin: gallery loading is driven asynchronously from ViewModel state and image loading pipeline. | Flutter: image cache if implemented. Kotlin: image caching uses a custom `LruCache<String, Bitmap>` in memory plus Coil disk/network cache. | Cached images can still be reused when connectivity is limited. Kotlin: previously cached gallery images remain available through the image caching stack. |
| Meal planner generates restaurant plans based on goals, tags, budget, and open-state preferences. | 4 | Flutter: if implemented, local persistence could store plan preferences or generated plans. Kotlin: `DataStore` stores saved meal plans and cached generated plans in `LocalUserPreferences`. | Flutter: async planning flow if implemented. Kotlin: the planner uses coroutines, `viewModelScope.launch`, cancellation-aware refreshes, and reactive `StateFlow` updates. | Flutter: plan reuse cache if implemented. Kotlin: generated plans are cached by `selectionKey`, avoiding unnecessary recomputation. | Plans can remain available locally if connectivity is reduced. Kotlin: cached or saved plans remain available locally even when fresh remote restaurant data is unavailable. |
| Analytics dashboard answers new business questions from app interaction data. | 4 | Flutter: if implemented, no dedicated persistent local storage may be required for dashboard state. Kotlin: no dedicated persistent local storage is required for dashboard state itself. | Flutter: analytics retrieval would be asynchronous. Kotlin: analytics retrieval uses coroutines, and category rating stats are computed through parallel Firestore reads with `async`/`await`. | Flutter: backend-driven analytics cache if implemented. Kotlin: analytics reads can reuse Firestore cache and last-known rating stats fallback. | Dashboard queries can degrade to cached analytics data when available. Kotlin: analytics queries partially support degraded reads through cache fallback, especially for category rating stats. |

---

# Views Delivered

## Kotlin Views

### `<Kotlin View Name>`

## Explanation

`<explain what the view shows and what the user can do.>`

## Justification

`<explain why this view is new and why it matters for Sprint 4.>`

## Evidence

<img width="350" alt="Kotlin View Evidence" src="<insert image link>" />

---

### `<Kotlin View Name>`

## Explanation

`<explain what the view shows and what the user can do.>`

## Justification

`<explain why this view is new and why it matters for Sprint 4.>`

## Evidence

<img width="350" alt="Kotlin View Evidence" src="<insert image link>" />

---

## Flutter Views

### Recently Viewed Screen

## Explanation

The `RecentlyViewedScreen` shows the restaurants that the user has opened recently. From this screen, the user can open a restaurant detail again or clear the local history.

## Justification

This view supports faster navigation and improves the comparison flow between restaurants. It also demonstrates local persistence because the data remains available after navigating away from the detail screen.

## Evidence

<img width="350" alt="Recently Viewed Screen Evidence" src="<insert image link>" />

---

### Profile Theme Settings

## Explanation

The profile view includes an option to change the app theme. The user can switch the visual mode from the profile, and the app can also react to low-light context.

## Justification

This view improves personalization and accessibility by allowing users to control how the app looks depending on preference or environment.

## Evidence

<img width="350" alt="Profile Theme Settings Evidence" src="<insert image link>" />

---

### Connectivity Indicator in Top Bar

## Explanation

The app includes a visual indicator that shows whether the user is online or offline.

## Justification

This improves user feedback and supports eventual connectivity by making the network state visible before the user performs network-dependent actions.

## Evidence

<img width="350" alt="Connectivity Indicator Evidence" src="<insert image link>" />

---

# Business Questions

| Business Question | Type | Sprint |
|---|---|---:|
| `<Sprint 2 BQ>` | `<Type>` | 2 |
| `<Sprint 2 BQ>` | `<Type>` | 2 |
| `<Sprint 3 BQ>` | `<Type>` | 3 |
| `<Sprint 3 BQ>` | `<Type>` | 3 |
| What are the most recently explored restaurants by users? | Type 4 – Benefits from Data | 4 |
| Which restaurants are more frequently revisited by users? | Type 4 – Benefits from Data | 4 |
| How fast does the Home screen load when users return to the restaurant list? | Type 1 – App Telemetry | 4 |
| How many review drafts are created but not submitted because of offline usage? | Type 3 – Feature Analysis | 4 |
| Which filters are most commonly applied by users when searching for restaurants? | Type 3 – Feature Analysis | 4 |
| How often do users attempt network-dependent actions while offline? | Type 2 – User Experience | 4 |

---

# Sprint 4 Business Questions Explanation

## BQ 1: What are the most recently explored restaurants by users?

**Type:** Type 4 – Benefits from Data

**Justification:**  
This question helps identify which restaurants users repeatedly inspect or compare before making a decision. This information can support restaurant visibility analysis, recommendation improvements, and business decisions about promoted restaurants or user interest trends.

**Evidence:**  

<img width="350" alt="Recently Viewed BQ Evidence" src="<insert image link>" />

---

## BQ 2: Which restaurants are more frequently revisited by users?

**Type:** Type 4 – Benefits from Data

**Justification:**  
This question helps understand which restaurants remain relevant after the first interaction. A restaurant that is repeatedly revisited may represent higher user interest, stronger comparison value, or better visibility inside the app.

**Evidence:**  

<img width="350" alt="Revisited Restaurants BQ Evidence" src="<insert image link>" />

---

## BQ 3: How fast does the Home screen load when users return to the restaurant list?

**Type:** Type 1 – App Telemetry

**Justification:**  
This question evaluates app performance from a telemetry perspective. It helps determine whether the Home screen reload and filtering optimizations improved responsiveness and reduced UI-thread work.

**Evidence:**  

<img width="350" alt="Home Performance BQ Evidence" src="<insert image link>" />

---

## BQ 4: How many review drafts are created but not submitted because of offline usage?

**Type:** Type 3 – Feature Analysis

**Justification:**  
This question helps evaluate whether the review draft feature is useful and whether users are frequently affected by connectivity problems during review submission.

**Evidence:**  

<img width="350" alt="Review Draft BQ Evidence" src="<insert image link>" />

---
## BQ 5:  How many new users start using the application per month?

**Type:** Type 1 – App Telemetry

**Metric:** Monthly count of the `first_open` event.

**Rationale:** Firebase automatically records `first_open` when a user opens the app for the first time after installing or reinstalling it. This is used as a proxy for new app adoption.

**Dashboard implementation:** A Looker Studio time series chart groups Firebase Analytics data by month and filters events where `Event name = first_open`.

**Expected value:** This helps the team understand whether the app is gaining new users over time.
<img width="1076" height="635" alt="BQ1" src="https://github.com/user-attachments/assets/8a3fcda6-7b70-47b5-92ba-11fda17f1479" />

---

# Eventual Connectivity Strategies

## EC Scenario 1: Login / Register

| **Category** | **Description** |
|---|---|
| **Event description** | User attempts to log in or register without internet connection. |
| **System response** | The app detects the missing connection and shows an offline notice instead of failing silently. |
| **Possible Antipatterns** | Redirection without connectivity check, lost content, no feedback. |
| **Caching + Retrieving strategy** | Local state is checked when possible; network-only authentication is protected with user feedback. |
| **Storage Type** | SharedPreferences / local auth state service. |
| **Stored data type** | Lightweight session or login state metadata. |

**Evidence:**  

<img width="350" alt="Login Offline Evidence" src="<insert image link>" />

---

## EC Scenario 2: Restaurant Data

| **Category** | **Description** |
|---|---|
| **Event description** | User opens the Home screen or restaurant list with limited connectivity. |
| **System response** | The app shows cached or locally available restaurant data when possible. |
| **Possible Antipatterns** | Empty screen without explanation, lost content, network-only dependency. |
| **Caching + Retrieving strategy** | Network then local fallback. |
| **Storage Type** | SQLite / local snapshot service. |
| **Stored data type** | Restaurant model snapshots. |

**Evidence:**  

<img width="350" alt="Restaurant Offline Evidence" src="<insert image link>" />

---

## EC Scenario 3: Recently Viewed Restaurants

| **Category** | **Description** |
|---|---|
| **Event description** | User wants to reopen a restaurant that was previously viewed. |
| **System response** | The app loads recently viewed restaurants from local storage. |
| **Possible Antipatterns** | Lost content, empty state without explanation. |
| **Caching + Retrieving strategy** | Local first. |
| **Storage Type** | SQLite. |
| **Stored data type** | Restaurant id and viewed timestamp. |

**Evidence:**  

<img width="350" alt="Recently Viewed Offline Evidence" src="<insert image link>" />

---

## EC Scenario 4: Reviews

| **Category** | **Description** |
|---|---|
| **Event description** | User writes or attempts to submit a review while offline. |
| **System response** | The app stores a local draft or shows a clear warning depending on the available implementation. |
| **Possible Antipatterns** | Lost content, no feedback, repeated submission. |
| **Caching + Retrieving strategy** | Draft locally / queue pending sync / online only with notice. |
| **Storage Type** | SharedPreferences / SQLite / local draft service. |
| **Stored data type** | Review draft or pending review data. |

**Evidence:**  

<img width="350" alt="Review Offline Evidence" src="<insert image link>" />

---

## EC Scenario 5: Favorites / Saved Restaurants

| **Category** | **Description** |
|---|---|
| **Event description** | User tries to save, unsave, or view favorite restaurants while offline. |
| **System response** | The app uses local state when available and shows feedback if a remote sync is required. |
| **Possible Antipatterns** | Lost content, inconsistent state, no feedback. |
| **Caching + Retrieving strategy** | Local first with pending synchronization when needed. |
| **Storage Type** | SharedPreferences / SQLite / local state service. |
| **Stored data type** | Favorite restaurant identifiers or local favorite state. |

**Evidence:**  

<img width="350" alt="Favorites Offline Evidence" src="<insert image link>" />

---

## EC Scenario 6: Connectivity Indicator

| **Category** | **Description** |
|---|---|
| **Event description** | User navigates through the app while the connection changes. |
| **System response** | The app updates the connectivity indicator to show whether the device is online or offline. |
| **Possible Antipatterns** | No feedback, hidden network failure. |
| **Caching + Retrieving strategy** | Not applicable directly; it supports the visibility of online/offline state. |
| **Storage Type** | None. |
| **Stored data type** | None. |

**Evidence:**  

<img width="350" alt="Connectivity Indicator Evidence" src="<insert image link>" />

---

# Local Storage Strategies

## Recently Viewed Restaurants

### Explanation

The app stores the restaurants opened by the user in a local SQLite table. This allows the app to preserve recently viewed restaurants across sessions.

### Justification

This data is lightweight and useful for the user experience. It does not require a remote request every time the user wants to return to a previously opened restaurant.

### Storage Type

SQLite through `LocalDatabaseService`.

### Stored Data

Restaurant id and viewed timestamp.

```sql
recently_viewed (
  restaurant_id TEXT PRIMARY KEY,
  viewed_at INTEGER NOT NULL
)
```

### Evidence

<img width="350" alt="Recently Viewed Storage Evidence" src="<insert image link>" />

---

## Review Drafts

### Explanation

The app can store unfinished review drafts locally when the user writes a review but cannot submit it immediately.

### Justification

This avoids losing user-written content when connectivity fails or when the user leaves the screen before submitting.

### Storage Type

SharedPreferences / local draft service.

### Stored Data

Restaurant id, review text, rating, timestamp, and pending state.

### Evidence

<img width="350" alt="Review Draft Storage Evidence" src="<insert image link>" />

---

## Search History

### Explanation

The app stores recent search terms entered by the user.

### Justification

This improves usability because users can repeat previous searches faster and the app can provide a more personalized discovery experience.

### Storage Type

SharedPreferences / local search history service.

### Stored Data

Search query strings and timestamps.

### Evidence

<img width="350" alt="Search History Storage Evidence" src="<insert image link>" />

---

## User Preferences

### Explanation

The app stores lightweight user preferences such as theme mode or local UI settings.

### Justification

This allows the app to preserve the user's preferred experience across sessions.

### Storage Type

SharedPreferences.

### Stored Data

Theme mode, dark mode preference, or context-aware theme preference.

### Evidence

<img width="350" alt="User Preferences Storage Evidence" src="<insert image link>" />

---

# Caching Strategies

## Restaurant Data Cache

### Explanation

The app stores restaurant snapshots locally so that restaurant information can be reused without depending only on the remote database.

### Justification

This improves loading time and supports limited offline behavior when restaurant data was already loaded before.

### Caching Strategy

Network then local fallback.

### Evidence

<img width="350" alt="Restaurant Cache Evidence" src="<insert image link>" />

---

## Recently Viewed Restaurants Cache

### Explanation

The recently viewed feature reuses local restaurant information to display restaurants that the user already opened.

### Justification

This avoids unnecessary repeated lookups and improves the continuity of the restaurant exploration flow.

### Caching Strategy

Local-first strategy using SQLite.

### Evidence

<img width="350" alt="Recently Viewed Cache Evidence" src="<insert image link>" />

---

## Home Restaurant List Cache

### Explanation

The Home screen can reuse previously loaded restaurant data to avoid fetching everything again unnecessarily.

### Justification

This improves loading time and makes the app more resilient when the network is slow or temporarily unavailable.

### Caching Strategy

Network then cache / local fallback.

### Evidence

<img width="350" alt="Home Cache Evidence" src="<insert image link>" />

---

## Image or Media Cache

### Explanation

Restaurant images or other media assets can be cached by Flutter image loading mechanisms or a cache package.

### Justification

This reduces repeated downloads and improves perceived performance while scrolling or reopening restaurant detail screens.

### Caching Strategy

Memory cache / disk cache depending on the image loading implementation.

### Evidence

<img width="350" alt="Image Cache Evidence" src="<insert image link>" />

---

# Performance Analysis: Before vs After Micro-Optimization Implementation

## Before

<img width="700" alt="Before Micro-Optimization" src="<insert image link>" />

## After

<img width="700" alt="After Micro-Optimization" src="<insert image link>" />

The performance analysis images summarize the impact of the implemented micro-optimizations by comparing execution metrics before and after the changes. The profiling shows that the Home screen optimization reduced unnecessary UI-thread work by removing duplicated stream-based rebuilds, caching filter options, lazily rendering restaurant cards, ignoring stale filter results, and reducing repaint impact through `RepaintBoundary`.

Although the total perceived FPS remained high, the internal distribution of work improved. The optimized implementation reduces build and layout pressure, avoids repeated filtering calculations, and makes the Home screen more scalable as the restaurant list grows. This confirms that multi-threading, caching, local storage, and eventual connectivity strategies are functioning together to improve responsiveness and reliability.

---

# Repositories

- **Kotlin:** https://github.com/MovilesGrupo22/Kotlin-app.git
- **Flutter:** https://github.com/MovilesGrupo22/Flutter

---

# Final Notes

The Sprint 4 implementation includes the required technical strategies:

- Micro-optimization with profiling before and after implementation.
- Multi-threading / asynchronous processing.
- Local storage.
- Caching.
- Eventual connectivity.
- New Sprint 4 views.
- New Sprint 4 business questions.
- Flutter and Kotlin repository references.
- Ethics component video.