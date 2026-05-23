![alt](url)# Sprint 4 Deliverable

---

# Project Resources

- [**Flutter Repository**](https://github.com/MovilesGrupo22/Flutter)
- [**Kotlin Repository**](https://github.com/MovilesGrupo22/Kotlin-app.git)

---

# Ethics

## Ethics Component Video

YouTube link: [`<Ethics video link>`](https://youtu.be/MajBQohjeL4)

---

# Value Proposition

Our app creates value by making restaurant discovery faster, more reliable, and more personalized for users. The application allows users to browse restaurants, inspect detailed information, search and filter options, read reviews, save relevant restaurants, and return to recently viewed restaurants without having to repeat the same search process. By combining an intuitive user experience with local storage, caching, eventual connectivity, and asynchronous processing, the app improves the way users compare restaurants and make food-related decisions.

At the same time, the platform generates important behavioral and operational insights that can help restaurant owners or app administrators understand how users interact with the service. Data such as restaurant visits, ratings, reviews, search behavior, filters, saved restaurants, and recently viewed restaurants can support better recommendations, visibility strategies, and business decisions. These insights also support a sustainable revenue model based on promoted restaurant visibility, analytics services, and sponsored recommendations, while keeping the app useful and accessible for regular users.

The value proposition is supported by the implemented features, the implemented business questions, the proposed revenue model, and the collected data. The data is used to improve reliability, optimize the user experience, support restaurant discovery, and provide business value without breaking the user flow.

---

# Micro-Optimization Strategies

## Flutter — Micro-Optimization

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
![alt](https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/bef%201.jpeg?raw=true)
[image link](https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/bef%201.jpeg?raw=true)

![alt](https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/bef%202.jpeg?raw=true)
[image link](https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/bef%202.jpeg?raw=true)

![alt](https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/bef%203.jpeg?raw=true)
[image link](https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/bef%203.jpeg?raw=true)

![alt](https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/bef%204.jpeg?raw=true)
[image link](https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/bef%204.jpeg?raw=true)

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

![alt](https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/aft%201.png?raw=true)
[imge link](https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/aft%201.png?raw=true)

![alt](https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/aft%202.png?raw=true)
[image link](https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/aft%202.png?raw=true)

![alt](https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/aft%203.png?raw=true)
[image link](https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/aft%203.png?raw=true)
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

## Kotlin — Micro-Optimization

### Herramienta utilizada

Android Studio Profiler — CPU Profiler (modo "Trace Java Methods") + Frame Rendering track en un dispositivo físico arm64 con Jetpack Compose.

---

### A. Profiling BEFORE Optimization

#### Scenario

We profiled the HomeScreen restaurant list during scrolling and when returning to Home after navigating to a detail screen.

#### BEFORE Profiling Evidence

<img width="1600" height="697" alt="1" src="https://github.com/user-attachments/assets/85fa04da-c41b-4447-8c1e-221fec40df23" />

#### Analysis Before Optimization

The profiler showed that during scroll, Compose was recomposing restaurant cards that had not changed. This happened because the `LazyColumn` did not have stable keys, so Compose could not distinguish items by identity and recomposed the entire visible range on each list update.

Additionally, the formatted rating string (`String.format("%.1f", rating)`) was being recalculated on every recomposition of the card, even when the rating had not changed.

Finally, the category filter was recomputing the full filtered list on every recomposition of the Home state, even when the selected category was the same.

| Metric | Baseline value |
|---|---|
| Trace duration | 30.89 s |
| Janky frames observed | Multiple visible jank markers across repeated Home return cycles |
| Main thread spikes | Present during Home reload |
| Visible jank during Home return | Yes |

---

### B. Optimization Implementation

#### 1. `key()` in LazyColumn

Without a key, Compose assigns identity by position. When items are inserted or reordered, it recomposes everything. With a key, Compose tracks each item by its real ID and only recomposes the one that changed.

**Before:**
```kotlin
LazyColumn {
    items(restaurants) { restaurant ->
        RestaurantCard(restaurant)
    }
}
```

**After:**
```kotlin
LazyColumn {
    items(restaurants, key = { it.id }) { restaurant ->
        RestaurantCard(restaurant)
    }
}
```

**Problem Solved:** Eliminates full-list recomposition when the dataset updates. Compose can now identify which card changed and only recompose that one.

#### 2. `remember` for expensive calculations

The rating format `String.format("%.1f", rating)` was executed on every recomposition of the card, even when the rating had not changed.

**Before:**
```kotlin
Text(text = String.format("%.1f", restaurant.rating))
```

**After:**
```kotlin
val formattedRating = remember(restaurant.rating) {
    String.format("%.1f", restaurant.rating)
}
Text(text = formattedRating)
```

**Problem Solved:** Avoids repeated string formatting. The value is cached per rating and only recalculated when the rating changes.

#### 3. `derivedStateOf` for filtered lists

The category filter recomputed the full filtered list on every recomposition of the Home state, even when the selected category had not changed.

**Before:**
```kotlin
val filtered = uiState.restaurants.filter {
    it.category == uiState.selectedCategory
}
```

**After:**
```kotlin
val filtered by remember(uiState.restaurants, uiState.selectedCategory) {
    derivedStateOf {
        uiState.restaurants.filter { it.category == uiState.selectedCategory }
    }
}
```

**Problem Solved:** Prevents the filter from running on every frame. `derivedStateOf` memoizes the result and only recomputes when the inputs change.

---

### C. Profiling AFTER Optimization

#### AFTER Profiling Evidence

<img width="1600" height="715" alt="2" src="https://github.com/user-attachments/assets/ad1f3c68-6e7a-4bff-b8a7-7a503f1ad231" />

#### Analysis After Optimization

After applying the three optimizations, the profiler showed a significant reduction in recomposition count during scroll. The `key()` change had the largest impact: Compose no longer recomposes stable cards when the list is partially updated. The `remember` and `derivedStateOf` changes reduced CPU allocations per frame.

| Metric | Baseline | Post-opt | Improvement |
|---|---|---|---|
| Trace duration | 30.89 s | 8.36 s | 72.9% shorter trace |
| Janky frames during repeated Home return | Multiple visible markers | Fewer visible markers | Qualitative improvement |
| Main thread spike on Home reload | Present | Reduced | Qualitative improvement |
| Visible jank when returning to Home | Yes | Less noticeable | Qualitative improvement |

---

### D. Result

The combination of `key()` + `remember` + `derivedStateOf` eliminated unnecessary recompositions in the restaurant list. The most impactful change was `key()`, which prevents Compose from discarding and recreating the state of visible items during scroll. `derivedStateOf` reduced filtering work by ensuring the calculation only happens when the input changes, not on every frame.

### E. Files Changed

- `ui/home/HomeScreen.kt`
- `ui/home/components/RestaurantCard.kt`
---


# Multi-Threading / Concurrency Strategy

## Flutter — Multi-Threading / Concurrency Strategy

## Home Filtering with Isolate / Async Filtering

### Explanation

The Home screen uses an asynchronous filtering flow to avoid blocking the UI when filters are applied to the restaurant list. The filtering process is executed outside the direct build flow and only the latest valid result is used to update the interface.

### Justification

This improves responsiveness because filtering restaurant data can become expensive as the list grows. By preventing stale results from updating the UI, the app avoids inconsistent states and unnecessary rebuilds.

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

### Code Evidence

```dart
unawaited(LocalDatabaseService.instance.insertRestaurants(restaurants));
```


---

## Kotlin — Multi-Threading / Concurrency Strategy

### Pattern 1: Parallel async in ViewModels (RestaurantDetailViewModel)

**Where it is used:** RestaurantDetailViewModel when loading the detail screen.

**What problem it solves:** Three independent I/O operations (restaurant data, current user, and reviews) were loaded sequentially. Running them in parallel cuts the total wait time to the duration of the slowest call instead of the sum of all three.

**Implementation summary:**
```kotlin
viewModelScope.launch {
    val offline = !isNetworkAvailable()

    val restaurantDeferred = async(Dispatchers.IO) {
        restaurantRepository.getRestaurantById(restaurantId)
    }
    val currentUserDeferred = async(Dispatchers.IO) {
        userRepository.getCurrentUser()
    }
    val reviewsDeferred = async(Dispatchers.IO) {
        reviewRepository.getReviewsByRestaurant(restaurantId)
    }

    val result      = restaurantDeferred.await()
    val currentUser = currentUserDeferred.await().getOrNull()
    val reviews     = reviewsDeferred.await().getOrDefault(emptyList())

    _uiState.value = RestaurantDetailUiState(
        restaurant = mergeRestaurantWithReviews(result.getOrNull()!!, reviews),
        isFavorite = currentUser?.favoriteRestaurants?.contains(restaurantId) == true,
        isOffline  = offline
    )
}
```

**UI / Main thread impact:** The UI thread is never blocked. `StateFlow` is thread-safe so it can be updated from any coroutine context.

**Relevant files:** `RestaurantDetailViewModel.kt`, `RestaurantRepositoryImpl.kt`, `ReviewRepositoryImpl.kt`, `UserRepositoryImpl.kt`

**Why this strategy is appropriate in Kotlin:** Kotlin coroutines with `async/await` provide structured concurrency inside `viewModelScope`. If one deferred throws, the scope cancels the others, preventing partial state updates.

---

### Pattern 2: callbackFlow + SnapshotListener (CommunityFeedRepository)

**Where it is used:** CommunityFeedRepositoryImpl — the repository that powers the real-time community feed.

**What problem it solves:** Firestore's `addSnapshotListener` uses a callback-based API. `callbackFlow` bridges that callback into a Kotlin `Flow` so the ViewModel can collect it with coroutines and expose it as `StateFlow` to the UI.

**Implementation summary:**
```kotlin
override fun getRecentFeed(): Flow<List<Review>> = callbackFlow {
    val listener = firestore
        .collection("reviews")
        .orderBy("createdAt", Query.Direction.DESCENDING)
        .limit(50)
        .addSnapshotListener { snapshot, error ->
            if (error != null) { close(error); return@addSnapshotListener }
            snapshot?.let { trySend(it.toObjects(Review::class.java)) }
        }
    awaitClose { listener.remove() }
}
```

**UI / Main thread impact:** The listener runs on the Firestore thread. `trySend` posts the data to the flow; the ViewModel collects it on the coroutine dispatcher and updates `StateFlow`, which Compose observes on the main thread.

**Relevant files:** `CommunityFeedRepositoryImpl.kt`, `CommunityFeedViewModel.kt`

**Why this strategy is appropriate in Kotlin:** `callbackFlow` is the idiomatic bridge between callback-based APIs and Kotlin coroutines. `awaitClose` guarantees the Firestore listener is removed when the flow is cancelled (e.g., when the screen is left), preventing memory leaks.

---

### Pattern 3: withContext(Dispatchers.IO) in repositories

**Where it is used:** All repository implementations — `RestaurantRepositoryImpl`, `ReviewRepositoryImpl`, `UserRepositoryImpl`.

**What problem it solves:** Firestore network calls cannot run on the main thread. `withContext(Dispatchers.IO)` switches the coroutine to the IO thread pool for the duration of the network call and then returns to the caller's context.

**Implementation summary:**
```kotlin
override suspend fun getRestaurants(): Result<List<Restaurant>> {
    return try {
        val snapshot = withContext(Dispatchers.IO) {
            firestore.collection("restaurants").get().await()
        }
        Result.success(snapshot.toRestaurants())
    } catch (e: Exception) {
        Result.failure(e)
    }
}
```

**UI / Main thread impact:** The main thread is free during every Firestore read. Results are returned as `Result<T>` so the ViewModel can distinguish success from failure without throwing.

**Relevant files:** `RestaurantRepositoryImpl.kt`, `ReviewRepositoryImpl.kt`, `UserRepositoryImpl.kt`

**Why this strategy is appropriate in Kotlin:** `withContext` is the standard way to perform dispatcher switching in Kotlin coroutines. It is lighter than `async/await` for single sequential operations and integrates naturally with `viewModelScope.launch`.
---

# Flutter — Sprint 4 Features

# Sprint 4 Feature: Recently Viewed Restaurants

## Feature Summary

We implemented a new feature that keeps track of the restaurants recently opened by the user.

This helps users return quickly to restaurants they were exploring without searching again.

## New View

![alt](https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/recent%20restaurants%20feature.jpg)
[imge link](https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/recent%20restaurants%20feature.jpg)


New screen:

```text
RecentlyViewedScreen
Route: /recently-viewed
```

The screen shows the last restaurants opened by the user and allows opening the restaurant detail again. It also includes an option to clear the local history.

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

## Eventual Connectivity

The feature works with locally cached restaurant data. Once a restaurant has been opened and stored, it can appear in the Recently Viewed screen even if the device later has limited connectivity.

## Files Changed

- `lib/features/recently_viewed/recently_viewed_screen.dart`
- `lib/data/services/local_database_service.dart`
- `lib/features/restaurant/restaurant_detail_screen.dart`
- `lib/features/home/home_screen.dart`
- `lib/app/routes.dart`

---
# Sprint 4 Feature: Meal Planner and Saved Meal Plans

## Explanation

The app now includes a Meal Planner feature that allows users to create and save meal plans based on selected restaurants or food options. Users can organize their plans with tags, review previously saved plans, and access them again from the Profile section.

This feature supports users who want to plan meals ahead of time instead of searching for restaurants repeatedly. Saved plans make the experience more personalized and help users keep track of their preferred food choices.

## Justification

This feature adds value because it extends the app from simple restaurant discovery to actual food planning. Users are not only browsing restaurants, but also creating reusable meal plans that match their preferences, routines, or dietary interests.

It improves usability by reducing repeated searches and giving users a persistent space where they can return to their saved plans. Adding access from the Profile also makes the feature easier to find, since saved content is connected to the user’s personal app experience.

## Evidence
![alt](https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/meal%20plans%201.jpg?raw=true)
[image link](https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/meal%20plans%201.jpg?raw=true)

![alt](https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/meal%20plans%202.jpg?raw=true)
[image link](https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/meal%20plans%202.jpg?raw=true)

![alt](https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/meal%20plans%203.jpg?raw=true)
[image link](https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/meal%20plans%203.jpg?raw=true)

## Eventual Connectivity

The Meal Planner supports eventual connectivity by keeping saved plans available locally when the device has limited or no internet connection. If the user has already created or saved a meal plan, the app can display it from local storage without depending on a remote request.

When the app is offline, network-dependent actions are protected with a clear message. The user can still access locally stored meal plans, while actions that require synchronization can be retried when connectivity is restored.

## Local Storage

Saved meal plans are stored locally so users do not lose their plans after closing the app or losing connection. The local data may include the plan name, selected restaurants or meals, tags, creation date, and any additional metadata needed to display the saved plan.

This local storage strategy improves continuity because the user can reopen the app and find the same saved plans from the Profile section.

## Caching

The feature can reuse locally available restaurant or meal information associated with each saved plan. If a restaurant or meal was already loaded before, the app can display the saved plan using cached or locally stored data instead of requesting all information again from the backend.

This reduces repeated network calls and improves loading time when opening saved meal plans.

## Multi-threading / Concurrency

Meal plan creation, saving, loading, and synchronization are handled asynchronously to avoid blocking the UI. Local database operations and remote calls are executed outside the direct build flow, so the user can continue interacting with the app while the plan is saved or loaded.

This keeps the Meal Planner responsive, especially when the saved plan includes several restaurants, tags, or related data.
---
# Sprint 4 Feature: Dark Mode and Context-Aware Brightness

## Explanation

The app now includes a dark mode that can be changed from the user profile. Additionally, the app can respond to context-aware brightness behavior, activating dark mode when low light is detected.

## Justification

This improves accessibility and comfort by adapting the interface to the user's environment. It also supports user preference because the mode can be changed from the profile instead of being fixed.

## Evidence

![alt](https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/dark%20view%201.jpg?raw=true)
[image link](https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/dark%20view%201.jpg?raw=true)

![alt](https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/dark%20view%202.jpg?raw=true)
[image link](https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/dark%20view%202.jpg?raw=true)

![alt](https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/dark%20view%203.jpg?raw=true)
[image link](https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/dark%20view%203.jpg?raw=true)

![alt](https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/dark%20view%204.jpg?raw=true)
[image link](https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/dark%20view%204.jpg?raw=true)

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

![alt](https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/conectivity%201.jpg?raw=true)
[image link](https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/conectivity%201.jpg?raw=true)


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

![alt](https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/offline%201.jpg?raw=true)
[image link](https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/offline%201.jpg?raw=true)

![alt](https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/offline%202.jpg?raw=true
[image link](https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/offline%202.jpg?raw=true)

![alt](https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/offline%203.jpg?raw=true)
[image link](https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/offline%203.jpg?raw=true)

## Eventual Connectivity

The app detects when there is no connection and either uses a local fallback or blocks the action with a clear message.

## Local Storage

Some protected flows use local drafts or local snapshots when available.

## Caching

Some protected flows use cached restaurant data or locally stored snapshots.

## Multi-threading / Concurrency

Connectivity checks and remote calls are handled asynchronously to avoid blocking the UI.

---
# Sprint 4 Feature: Smart Quick Picks

## Feature Summary

We implemented a new feature called **Smart Quick Picks**, which recommends the most suitable restaurants for the user at the current moment.

Instead of showing only a static restaurant list, this feature ranks restaurants using contextual and quality-based factors such as open status, rating, review count, price range, favorite status, tags, and the current time of day.

This helps users make faster food decisions, especially when they want a quick recommendation for breakfast, lunch, an afternoon break, or dinner.

## New View

![alt](https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/smart%20quick%20pick2.png?raw=true)  
[image link](https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/smart%20quick%20pick2.png)

New screen:

```text
QuickPicksScreen
Route: /quick-picks
````

The screen displays a ranked list of restaurant recommendations. Each recommendation includes the restaurant card, a computed score, and explanation chips such as:

```text
Open now
Highly rated
Student-friendly price
Good for lunch
Good for breakfast
Good for dinner
Already in your favorites
```

## Multi-threading Strategy

This feature uses a background Dart isolate through Flutter’s `compute()` API.

The recommendation logic is executed outside the main UI isolate to avoid blocking the interface while the app scores and sorts the restaurant list.

The isolate receives a list of restaurants and the current hour, then calculates a recommendation score for each restaurant.

```dart
final results = await QuickPicksIsolate.run(
  restaurants: restaurants,
  hour: DateTime.now().hour,
);
```

The heavy computation is handled in:

```dart
compute(_calculateQuickPicksInIsolate, params)
```

This allows the app to process the restaurant ranking in the background while keeping the UI responsive.

## Scoring Criteria

Each restaurant receives a score based on the following criteria:

* Open restaurants receive a strong bonus.
* Higher-rated restaurants receive a higher score.
* Restaurants with more reviews receive a reliability bonus.
* Student-friendly prices receive a price bonus.
* Tags and categories are matched with the current time of day.
* Favorite restaurants receive a small personalization bonus.

Example scoring factors:

```text
Open status
Rating
Review count
Price range
Favorite status
Category
Tags
Current time of day
```

## Business Question Supported

This feature supports the following Sprint 4 business question:

```text
Which restaurants are most suitable to recommend to students at a given moment based on contextual and quality factors?
```

The feature answers this question by calculating a context-aware ranking and showing the best restaurant options for the current moment.

## UI / User Flow

The user can access the feature from the Home screen using the Smart Quick Picks icon.

Flow:

```text
HomeScreen
→ Smart Quick Picks button
→ QuickPicksScreen
→ Background isolate calculates ranking
→ Ranked restaurant recommendations are displayed
→ User can open RestaurantDetailScreen
```

## Files Changed

* `lib/data/services/quick_picks_isolate.dart`
* `lib/features/quick_picks/quick_picks_screen.dart`
* `lib/features/home/home_screen.dart`
* `lib/app/routes.dart`

## Why This Feature Matters

This feature improves the user experience because users do not need to manually inspect all restaurants or apply several filters to decide where to eat.

It provides explainable recommendations based on the current context and restaurant quality signals.

From a technical perspective, it also demonstrates a real multi-threading strategy in Flutter by moving ranking computation to a background isolate.

---

# Implemented Features

| Implemented Feature | Sprint | Local Storage Strategy(ies) | Multi-threading Strategy(ies) | Caching Strategy(ies) | Eventual Connectivity Strategy(ies) |
|---|---:|---|---|---|---|
| Users can register with email and password. Input is validated, the account is created, and the user can access the app. | 2 | Flutter: SharedPreferences or local auth state for session continuity. Kotlin: no dedicated persistent local storage is required for registration itself; auth-related continuity later relies on Firebase session state and app-side persisted preferences when available. | Flutter: Future/async calls for authentication flow. Kotlin: registration is executed asynchronously from ViewModels using coroutines, `viewModelScope.launch`, and Firebase `await()` calls. | Flutter: local session state cached for continuity. Kotlin: no dedicated cache is used for registration itself. | Network-only authentication is protected with offline notices or local continuation when available. Kotlin: registration is network-dependent, but failures are surfaced cleanly through async error handling without blocking the UI. |
| Users can login with email and password. Input is validated and the user can enter the home page in their own account. | 2 | Flutter: SharedPreferences persists login/session state. Kotlin: session continuity is supported through Firebase Auth state plus local app preferences and cached user reads when available. | Flutter: async/await for login and session restore. Kotlin: login flow uses coroutines, `viewModelScope.launch`, suspend functions, and Firebase `await()` calls. | Flutter: session state cached locally. Kotlin: user/profile reads later benefit from Firestore cache and repository fallback. | Login is protected when offline; the app shows clear feedback instead of failing silently. Kotlin: login itself is network-dependent, but user/profile reads can later reuse cached Firestore data. |
| Users can browse restaurants from the Home screen. | 2 | Flutter: restaurant snapshots can be inserted into local database. Kotlin: `DataStore` persists the last selected Home filter and repositories keep last-known restaurant state in memory. | Flutter: remote data is loaded asynchronously through repositories/streams. Kotlin: Home uses coroutines in `HomeViewModel`, `viewModelScope.launch`, `StateFlow`, and suspend repository/use case calls. | Flutter: restaurant list cache/local snapshot. Kotlin: restaurant list uses memory cache with TTL and Firestore cache fallback. | Cached or locally available restaurants are shown when connection is limited. Kotlin: Home uses network-first reads with fallback to `Source.CACHE` and last-known in-memory restaurant data. |
| Users can open restaurant detail pages. | 2 | Flutter: opened restaurants can be recorded locally. Kotlin: detail flow now also persists recently viewed restaurant snapshots locally through `DataStore`. | Flutter: detail loading and local writes are asynchronous. Kotlin: detail loading uses coroutines, `viewModelScope.launch`, async Firebase reads, and asynchronous local persistence for recently viewed items. | Flutter: detail data can be reused from local snapshots. Kotlin: detail reuses restaurant repository cache and Firestore cache where available. | If the restaurant was previously loaded, local data can support limited offline behavior. Kotlin: cached repository data and Firestore cache support degraded detail reads. |
| Users can search restaurants and filter the list. | 2 | Flutter: filters operate on loaded or locally available restaurant data. Kotlin: filtering operates on already loaded restaurant data, and the selected Home filter is persisted in `DataStore`. | Flutter: async filtering and isolate strategy for expensive filtering. Kotlin: search/filter flows use coroutines, `viewModelScope.launch`, `StateFlow`, and reactive UI updates without blocking the main thread. | Flutter: current restaurant list/local snapshot reduces repeated remote requests. Kotlin: filtering reuses the already loaded and cached restaurant dataset instead of forcing new remote requests. | Filters can still be applied to available local data when offline. Kotlin: search/filtering can still work over already loaded local/cached restaurant data. |
| Users can read and create reviews. | 2 | Flutter: review drafts can be stored locally when submission is not possible. Kotlin: no dedicated draft persistence is implemented, but review reads benefit from repository-level local fallback and app-side state. | Flutter: review submission is handled asynchronously. Kotlin: review reads and writes use coroutines, suspend functions, and Firebase `await()` calls from ViewModels/repositories. | Flutter: cached/local draft support. Kotlin: review lists can fall back to Firestore cache and last-known in-memory review state. | Offline review submission is protected with warning, draft, or pending sync behavior. Kotlin: review reading has fallback support, but write-side offline sync is still limited. |
| Users can save or favorite restaurants. | 3 | Flutter: favorite IDs or saved state can be stored locally. Kotlin: favorites are mainly persisted remotely as part of user data, while local continuity is supported through cached user/restaurant reads and app state. | Flutter: favorite updates are handled asynchronously. Kotlin: favorite actions use coroutines from ViewModels with asynchronous repository/Firebase updates. | Flutter: favorite state can be cached locally. Kotlin: user and restaurant data can be reused from Firestore cache and repository fallback. | Local state can be preserved and reconciled when internet returns. Kotlin: favorite-related reads degrade through cached user/restaurant data, but write-side offline reconciliation is still limited. |
| Search history is stored after user searches. | 3 | Flutter: search terms are saved in local storage. Kotlin: no dedicated local search-history persistence is currently implemented. | Flutter: local reads/writes are asynchronous. Kotlin: search state is still handled asynchronously in ViewModels through coroutines and reactive state updates. | Flutter: recent searches are reused locally. Kotlin: current search operates over the already loaded restaurant dataset and repository cache. | Search history remains available without internet. Kotlin: local search history itself is not persisted, but searching/filtering still works over available local/cached restaurant data. |
| Local restaurant snapshots are stored for offline fallback. | 3 | Flutter: restaurant snapshots are stored in local database. Kotlin: repository layers keep last-known restaurant/user/review data in memory and rely on Firestore local persistence for device-side cached documents. | Flutter: inserts are executed asynchronously using `unawaited(...)` where useful. Kotlin: repositories use coroutines, suspend functions, `await()`, and reactive flows such as `callbackFlow` where applicable. | Flutter: network then local fallback. Kotlin: memory cache, TTL-based restaurant cache, and Firestore local cache are used together. | If the network fails, the app can use locally available restaurant data. Kotlin: repositories follow a network-first strategy with `Source.CACHE` and in-memory fallback. |
| Review drafts are preserved locally. | 3 | Flutter: draft review service stores unfinished content. Kotlin: no local review draft storage is currently implemented. | Flutter: local draft saves are asynchronous. Kotlin: review flows still use asynchronous coroutines and repository calls. | Flutter: local draft cache. Kotlin: read-side review fallback uses Firestore cache and in-memory repository state. | Prevents lost content when internet is unavailable. Kotlin: this exact draft-preservation strategy is not implemented for reviews. |
| Recently viewed restaurants are stored and shown in a new screen. | 4 | Flutter: SQLite table `recently_viewed` stores restaurant id and timestamp. Kotlin: `DataStore` stores full local recently viewed restaurant snapshots in `LocalUserPreferences`, including metadata such as name, category, rating, image, open state, and timestamp. | Flutter: local database writes are asynchronous and do not block UI. Kotlin: writes are triggered asynchronously from the detail flow using coroutines, and the screen is powered by `StateFlow` and lifecycle-aware collection. | Flutter: local-first strategy using restaurant snapshots. Kotlin: the feature acts as a lightweight local snapshot cache for recently opened restaurants. | Previously opened restaurants remain available with limited connectivity. Kotlin: the recently viewed list remains available from device-local storage even without fresh network access. |
| Home filtering is optimized with async/isolate processing. | 4 | Flutter: operates on local or already loaded restaurant data. Kotlin: filtering operates on already loaded restaurant data and reuses persisted Home filter preferences from `DataStore`. | Flutter: `RestaurantFilterIsolate.run(params)` and stale result protection with `_filterRunId`. Kotlin: Home uses coroutines, `StateFlow`, lifecycle-aware state collection, stable lazy-list keys, and cached image loading to reduce UI-thread work during reloads. | Flutter: avoids repeated remote calls by filtering current/local dataset. Kotlin: filtering reuses the current cached dataset and Home now benefits from cached image loading through `CachedAsyncImage`. | Filters work on available local data if offline. Kotlin: Home filters still operate over the available cached/local dataset when fresh remote data is not available. |
| Smart Quick Picks recommends the best restaurants for the current moment. | 4 | Flutter: no new persistent local storage is required; it consumes already fetched restaurant data from Firestore/local repository state. | Flutter: `QuickPicksIsolate.run(...)` uses Flutter `compute()` to execute restaurant scoring in a background Dart isolate. The isolate ranks restaurants using open status, rating, review count, price range, favorite status, tags, and current time of day without blocking the UI thread. | Flutter: reuses existing restaurant caches and fetched restaurant list; the ranked result is held in UI state through a `FutureBuilder` during the screen session. | If restaurant data is already available locally or cached, the ranking can still be calculated from that available dataset. Network-dependent fresh reads are not required for the scoring process itself once restaurant data is loaded. |
| Dark mode can be changed from the user profile and can react to low light. | 4 | Flutter: theme preference stored locally. Kotlin: no equivalent Kotlin Sprint 4 dark-mode preference is currently implemented. | Flutter: sensor/context reactions update UI without blocking. Kotlin: no equivalent dedicated asynchronous dark-mode feature is currently implemented. | Flutter: local preference reused across sessions. Kotlin: no equivalent dedicated caching/local preference flow is currently implemented for dark mode. | Does not require internet connection. Kotlin: no equivalent dedicated dark-mode feature is currently implemented. |
| Connectivity indicator shows online/offline status. | 4 | No persistent storage required. Kotlin: no equivalent dedicated connectivity-indicator local storage is implemented. | Flutter: connectivity monitoring runs asynchronously. Kotlin: connectivity-sensitive reads still run asynchronously through coroutines, flows, and repository calls, even without a dedicated indicator. | No cache required directly. Kotlin: repository cache/fallback still exists independently of a dedicated indicator. | User can understand when cached/local fallback behavior may be used. Kotlin: there is no dedicated visual indicator, but offline-aware repository fallback still exists in core data flows. |
| Protected offline views show notices when internet is required. | 4 | Flutter: local drafts or snapshots are used where available. Kotlin: local snapshots and device-side cached data are used where available, especially in restaurants, reviews, users, recently viewed, and meal-planner flows. | Flutter: connectivity checks and remote calls are asynchronous. Kotlin: remote calls, listeners, and fallback reads are handled asynchronously through coroutines, `await()`, `StateFlow`, and `callbackFlow` where applicable. | Flutter: cached restaurant data/local snapshots are used when possible. Kotlin: restaurant cache, Firestore cache, image cache, and `DataStore` snapshots are reused where applicable. | Network-only actions are blocked with feedback or replaced with local fallback when possible. Kotlin: key read flows degrade through cache fallback, although write-side eventual connectivity remains less robust. |
| Community feed shows recent reviews in real time. | 4 | Flutter: if implemented in Flutter, local Firestore persistence or local snapshot strategy may support continuity. Kotlin: no dedicated app-managed local database is used for the feature itself, but it benefits from Firestore local persistence. | Flutter: realtime updates typically rely on streams or listeners. Kotlin: `CommunityFeedRepositoryImpl` uses `callbackFlow`, Firestore listeners, coroutine collection, and reactive UI state. | Flutter: stream-backed cache if implemented. Kotlin: Firestore local cache can retain previously observed community feed data. | Realtime data can degrade to locally available information when connectivity is limited. Kotlin: previously cached Firestore feed data can still support degraded read behavior. |
| Restaurant image gallery supports multiple images per restaurant. | 4 | Flutter: if implemented, local image provider or disk cache may support continuity. Kotlin: no dedicated persistent app-level gallery storage is used, but image availability later depends on cached content. | Flutter: image loading is asynchronous. Kotlin: gallery screen loads data asynchronously through a ViewModel, coroutines, and reactive Compose state, while image loading is asynchronous through Coil. | Flutter: image cache if implemented. Kotlin: image caching uses a custom `LruCache<String, Bitmap>` in memory plus Coil disk/network cache. | Cached images can still be reused when connectivity is limited. Kotlin: previously cached gallery images remain available through the image caching stack. |
| Meal planner generates restaurant plans based on goals, tags, budget, and open-state preferences. | 4 | Flutter: if implemented, local persistence could store plan preferences or generated plans. Kotlin: `DataStore` stores both saved meal plans and cached generated plans in `LocalUserPreferences`. | Flutter: async planning flow if implemented. Kotlin: the planner uses coroutines, `viewModelScope.launch`, cancellation-aware refresh jobs, and reactive `StateFlow` updates for plan generation and reuse. | Flutter: plan reuse cache if implemented. Kotlin: plans are cached by `selectionKey`, avoiding unnecessary recomputation for the same configuration. | Plans can remain available locally if connectivity is reduced. Kotlin: cached or saved plans remain available locally even when fresh remote restaurant data is unavailable. |
| Analytics dashboard answers new business questions from app interaction data. | 4 | Flutter: if implemented, no dedicated persistent local storage may be required for dashboard state. Kotlin: no dedicated dashboard-local persistence is required, but analytics queries can reuse cached app/backend data and last-known computed stats. | Flutter: analytics retrieval would be asynchronous. Kotlin: analytics retrieval uses coroutines, and category rating stats are computed through parallel Firestore reads with `async`/`await`. | Flutter: backend-driven analytics cache if implemented. Kotlin: analytics reads can reuse Firestore cache and last-known rating-stat fallback in memory. | Dashboard queries can degrade to cached analytics data when available. Kotlin: analytics queries partially support degraded reads through cache fallback, especially for category rating stats. |
---

# Views Delivered

## Flutter Views

### Recently Viewed Screen

#### Explanation

The RecentlyViewedScreen shows the restaurants that the user has opened recently. From this screen, the user can open a restaurant detail again or clear the local history.

#### Justification

This view is new in Sprint 4 and supports faster navigation by allowing users to return to restaurants they were previously exploring without searching again. It also demonstrates local persistence because recently viewed restaurants are stored locally and remain available after navigating away from the detail screen.

#### Evidence

<img width="350" alt="Recently Viewed Screen" src="https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/recent%20restaurants%20feature.jpg?raw=true" />

---

### Smart Quick Picks Screen

#### Explanation

The QuickPicksScreen shows context-aware restaurant recommendations for the current moment. It ranks restaurants using open status, rating, review count, price range, favorite status, tags, and the current time of day. Each recommendation includes a restaurant card, a computed score, and explanation chips such as “Open now”, “Highly rated”, “Student-friendly price”, or “Good for lunch”.

#### Justification

This view is new in Sprint 4 and represents a smart recommendation feature in the Flutter implementation. It improves the restaurant discovery experience by helping users decide faster without manually inspecting the full restaurant list. The recommendation ranking is calculated in a background Dart isolate using Flutter’s `compute()` API, so the UI remains responsive while the app scores and sorts restaurants.

#### Evidence

<img width="350" alt="Smart Quick Picks Screen" src="https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/smart%20quick%20pick2.png?raw=true" />

---

### Profile Theme Settings

#### Explanation

The profile view includes an option to change the app theme. The user can switch the visual mode from the profile, and the app can also react to low-light context by adapting the interface to a darker visual mode.

#### Justification

This view was extended in Sprint 4 to improve personalization and accessibility. It allows users to control the visual experience of the app according to preference or environmental conditions. Since the selected preference can be stored locally, the app can preserve the user’s theme choice across sessions.

#### Evidence

<img width="350" alt="Profile Theme Settings" src="https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/dark%20view%201.jpg?raw=true" />

---

### Connectivity Indicator in Top Bar

#### Explanation

The app includes a visual connectivity indicator in the top section of the interface. The indicator changes depending on whether the device is online or offline, allowing users to understand the current connection state before performing network-dependent actions.

#### Justification

This view-level improvement supports the eventual connectivity strategy by making connectivity visible to the user. Instead of allowing actions to fail silently, the app communicates whether it is online or working with limited connectivity, improving transparency and user trust.

#### Evidence

<img width="350" alt="Connectivity Indicator" src="https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/conectivity%201.jpg?raw=true" />

---

### Protected Offline Views

#### Explanation

Several Flutter views now include offline protection. When the device has no internet connection, the app shows a clear offline notice or fallback message instead of failing silently. These protected flows apply to screens or actions that depend on remote data, such as restaurant data loading, review submission, favorites, or other online-only features.

#### Justification

This is a cross-cutting Sprint 4 improvement that makes the eventual connectivity strategy visible in the user interface. It prevents broken flows by informing the user when data may be stale, cached, locally stored, or temporarily unavailable due to connectivity issues.

#### Evidence

<img width="350" alt="Protected Offline Views" src="https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/offline%201.jpg?raw=true" />

---

### Meal Planner and Saved Meal Plans Screen

#### Explanation

The Meal Planner view allows users to create and access saved meal plans based on selected restaurants or food options. Users can organize plans with tags, review previously saved plans, and access them again from the Profile section.

#### Justification

This view is new in Sprint 4 and extends the app from restaurant discovery to food planning. It improves usability by reducing repeated searches and giving users a persistent space where they can return to saved plans. It also supports local continuity because saved plans can remain available when connectivity is limited.

#### Evidence

<img width="350" alt="Meal Planner Screen" src="https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/meal%20plans%201.jpg?raw=true" />

---

## Kotlin Views

### Recommendations Screen

#### Explanation

The RecommendationsScreen shows personalized restaurant suggestions based on the categories the user has explored most and their favorite restaurants. It displays a ranked list of recommended restaurants with their key attributes (name, category, rating, price range, open status).

#### Justification

This view is new in Sprint 4 and represents the main smart feature of the Kotlin implementation. It uses parallel coroutines to compute recommendations efficiently and gives users a personalized starting point for restaurant discovery.

#### Evidence

<img width="350" alt="Recommendations Screen" src="<insert image link>" 
<img width="1599" height="999" alt="image" src="https://github.com/user-attachments/assets/8ba977ac-56b8-4473-a51e-f9e9c654d4d5" />
/>

---

### Restaurant Gallery Screen

#### Explanation

The RestaurantGalleryScreen allows users to browse multiple photos of a restaurant. Images are displayed in a scrollable grid and are loaded with an LruCache in memory for instant rendering of previously seen photos.

#### Justification

This view is new in Sprint 4 and improves the restaurant detail experience by giving users visual context before visiting a place. The LruCache ensures that navigating back and forth between images does not trigger repeated network requests.

#### Evidence

<img width="350" alt="Gallery Screen" src="<insert image link>" />

---

### Community Feed Screen (with EC)

#### Explanation

The CommunityFeedScreen displays recent reviews from all users in real time. It uses a Firestore SnapshotListener wrapped in a callbackFlow so that the feed updates automatically as new reviews are created. When the device is offline, Firestore's local SDK cache delivers the last known feed without any additional code.

#### Justification

This view was extended in Sprint 4 with explicit eventual connectivity support. The offline banner is shown when there is no network, and the locally cached feed remains readable so users are not left with an empty screen.

#### Evidence
<img width="273" height="569" alt="Captura de pantalla 2026-05-22 234641" src="https://github.com/user-attachments/assets/89cef9e2-6dc3-42e1-b2e5-51f022f17afa" />

---

### Offline Banners (all major views)

#### Explanation

HomeScreen, RestaurantDetailScreen, FavoritesScreen, and CommunityFeedScreen now display a red banner at the top of the screen when the device has no internet connection. The banner informs the user that cached or locally stored data is being shown.

#### Justification

This is a cross-cutting Sprint 4 improvement that makes the eventual connectivity strategy visible to the user across all critical flows. Without this indicator, users would not know why data might be stale or why certain actions are unavailable.

#### Evidence

<img width="350" alt="Offline Banner" src="<insert image link>" />
## Flutter Views

### Recently Viewed Screen

#### Explanation

The `RecentlyViewedScreen` shows the restaurants that the user has opened recently. From this screen, the user can open a restaurant detail again or clear the local history.

#### Justification

This view supports faster navigation and improves the comparison flow between restaurants. It also demonstrates local persistence because the data remains available after navigating away from the detail screen.

#### Evidence

<img width="267" height="574" alt="Captura de pantalla 2026-05-22 234720" src="https://github.com/user-attachments/assets/03a99311-a85b-4621-ab0d-c3ff4852dbe5" />


---

### Profile Theme Settings

#### Explanation

The profile view includes an option to change the app theme. The user can switch the visual mode from the profile, and the app can also react to low-light context.

#### Justification

This view improves personalization and accessibility by allowing users to control how the app looks depending on preference or environment.

#### Evidence

<img width="350" alt="Profile Theme Settings Evidence" src="<insert image link>" />

---

### Connectivity Indicator in Top Bar

#### Explanation

The app includes a visual indicator that shows whether the user is online or offline.

#### Justification

This improves user feedback and supports eventual connectivity by making the network state visible before the user performs network-dependent actions.

#### Evidence

<img width="350" alt="Connectivity Indicator Evidence" src="<insert image link>" />

---

# Business Questions

| Business Question | Type | Sprint |
|---|---|---:|
| What are the most viewed food place pages in the app? | Type 2 – User Experience | 2 |
| What are the most visited food places according to app interactions? | Type 2 – User Experience | 2 |
| Which filters (price, type of food, rating) are most frequently used by students when searching for a restaurant? | Type 2 – User Experience | 2 |
| Which sections of the app (Home, Map, Search, Favorites) generate the highest user interaction? | Type 2 – User Experience | 2 |
| What percentage of users who view a restaurant page end up saving it to Favorites? | Type 3 – Feature Analysis | 2 |
| When deciding where to eat, do students prefer a map-based view or a filtered list of food places? | Type 3 – Feature Analysis | 2 |
| Which restaurants are most frequently compared by students? | Type 3 – Feature Analysis | 3 |
| What are the peak demand time slots for each type of food across the week? | Type 4 – Benefits from Data | 3 |
| Which restaurants are most suitable to recommend to students at a given moment based on contextual and quality factors? | Type 2 – User Experience | 4 |
| What are the most recently explored restaurants by users? | Type 4 – Benefits from Data | 4 |
| Which restaurants are more frequently revisited by users? | Type 4 – Benefits from Data | 4 |
| How fast does the Home screen load when users return to the restaurant list? | Type 1 – App Telemetry | 4 |
| How many review drafts are created but not submitted because of offline usage? | Type 3 – Feature Analysis | 4 |
| Which filters are most commonly applied by users when searching for restaurants? | Type 3 – Feature Analysis | 4 |
| How often do users attempt network-dependent actions while offline? | Type 2 – User Experience | 4 |
| From which section can I access more restaurant details? (Kotlin) | Type 2 – User Experience | 4 |
| What is the average rating per restaurant category? (Kotlin) | Type 4 – Benefits from Data | 4 |
| What time of day are the most reviews submitted? (Kotlin) | Type 4 – Benefits from Data | 4 |
---

## Flutter — Sprint 4 Business Questions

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

<img width="983" height="377" alt="BQ1" src="https://github.com/user-attachments/assets/0e36b164-76c4-41f8-8cf6-ea99eabb7621" />

---
## BQ 6: How many active users does the application have over time?

**Data source:** Firebase Analytics, visualized in Looker Studio.

**Type:** 1

**Metric:** Active users.

**Implementation:** Firebase Analytics automatically tracks user activity when users open and interact with the application. The data is consumed in Looker Studio through the Google Analytics connector.

**Purpose:** This business question helps measure real usage of the application over time. While the `first_open` event shows new users, active users shows whether people continue using the app after installing it.

**Expected value:** The team can identify whether user activity is increasing, decreasing, or remaining stable during the evaluated period.
<img width="983" height="377" alt="BQ2" src="https://github.com/user-attachments/assets/5fdd76cc-0d19-48b6-953b-f3f8b5f4b99b" />

---
## BQ7: Which restaurants are most suitable to recommend to students at a given moment based on contextual and quality factors?

**Type:** Type 2 – User Experience

**Justification:**  
This question helps improve the restaurant discovery experience by providing students with context-aware recommendations instead of requiring them to manually inspect the full restaurant list. The feature considers multiple factors that influence user decision-making, such as whether the restaurant is currently open, its rating, review count, price range, favorite status, and relevance to the current time of day.

This supports a faster and more personalized user experience because students often need quick food recommendations depending on the moment, such as breakfast, lunch, afternoon break, or dinner. By ranking restaurants according to these contextual and quality factors, the app can guide users toward better options with less effort.

**Implementation:**  
This BQ is answered through the **Smart Quick Picks** feature. The app fetches restaurant data from Firestore and sends the restaurant list to a background Dart isolate using Flutter’s `compute()` API. The isolate calculates a score for each restaurant and returns the best-ranked options to the UI.

The scoring considers:
- Open status
- Restaurant rating
- Review count
- Price range
- Favorite status
- Tags and categories related to the current time of day

**Where it is shown:**  
The result is shown in the **Smart Quick Picks** screen, accessed from the Home screen. Each recommendation displays the restaurant card, a score, and explanation chips such as `Open now`, `Highly rated`, `Student-friendly price`, or `Good for lunch`.

**Relevant files/classes:**
- `lib/data/services/quick_picks_isolate.dart`
- `lib/features/quick_picks/quick_picks_screen.dart`
- `lib/features/home/home_screen.dart`
- `lib/app/routes.dart`

---

## Kotlin — Sprint 4 Business Questions

### BQ-1: From which section can I access more restaurant details?

**Type:** Type 2 – Direct User Experience Improvement

**Firestore collection:** `navigation_events`

**Rationale:** Understanding from which screen (Home, Map, Search, Recommendations, Recently Viewed, Meal Planner) users open restaurant details reveals which discovery flows are most valuable. This guides future UI prioritization and feature investment.

**Implementation:** Every time the user opens RestaurantDetailScreen, the app records the source screen:

```kotlin
// Called from each screen that navigates to detail
analyticsService.logNavigationEvent(
    restaurantId = restaurantId,
    sourceScreen = "Home" // or "Map", "Search", "Recommendations", etc.
)
```

**Where results are shown:** Analytics screen, grouped by `sourceScreen` with a count per source.

---

### BQ-2: What is the average rating per restaurant category?

**Type:** Type 4 – Benefits from Data

**Firestore collections:** `reviews` + `restaurants`

**Rationale:** Aggregating reviews by restaurant category reveals which food types consistently receive better ratings. This can inform which categories to promote and helps restaurant owners understand competitive benchmarks.

**Implementation:** Ratings are aggregated at query time from Firestore restaurant data:

```kotlin
suspend fun getCategoryRatingStats(): Map<String, Double> {
    val restaurants = restaurantRepository.getRestaurants().getOrDefault(emptyList())
    return restaurants
        .filter { it.rating > 0 }
        .groupBy { it.category }
        .mapValues { (_, list) -> list.map { it.rating }.average() }
}
```

**Where results are shown:** Analytics screen — card showing average rating per category with horizontal bars sorted descending.

---

### BQ-3: What time of day are the most reviews submitted?

**Type:** Type 4 – Benefits from Data

**Firestore collection:** `review_time_stats`

**Rationale:** Knowing when users are most active creating reviews reveals peak engagement windows. Restaurants and the platform can schedule promotions or notifications aligned with these patterns.

**Implementation:** When a review is created, the app classifies the current time into a slot and increments a Firestore counter:

```kotlin
fun getTimeSlot(hour: Int): String = when (hour) {
    in 6..11  -> "morning"
    in 12..17 -> "afternoon"
    in 18..21 -> "evening"
    else      -> "night"
}

// Firestore document: review_time_stats/{dayOfWeek}_{timeSlot}
firestore.collection("review_time_stats")
    .document(dayOfWeek + "_" + timeSlot)
    .set(mapOf("count" to FieldValue.increment(1)), SetOptions.merge())
```

**Where results are shown:** Analytics screen — grouped card with time slot distribution (morning, afternoon, evening, night) showing total review submissions per slot.
<img width="234" height="85" alt="Captura de pantalla 2026-05-22 234545" src="https://github.com/user-attachments/assets/ea5e0e43-a9e2-4701-983f-4a4d9759fe82" />

---

# Eventual Connectivity Strategies

## Flutter — Eventual Connectivity Strategy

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

## Kotlin — Eventual Connectivity Strategy

Network state is detected using `ConnectivityManager` with `NetworkCapabilities`:

```kotlin
private fun isNetworkAvailable(): Boolean {
    val cm = context.getSystemService(Context.CONNECTIVITY_SERVICE) as ConnectivityManager
    val network = cm.activeNetwork ?: return false
    val caps = cm.getNetworkCapabilities(network) ?: return false
    return caps.hasCapability(NetworkCapabilities.NET_CAPABILITY_INTERNET)
}
```

### Protected Views

| View | Offline behavior |
|---|---|
| HomeScreen | Displays a red offline banner and serves restaurants from the TTL in-memory cache or Firestore SDK local cache |
| RestaurantDetailScreen | Shows an offline banner with the restaurant data already loaded in the LruCache or Firestore cache |
| CommunityFeedScreen | The Firestore SnapshotListener automatically delivers data from the SDK local cache; no extra code needed |
| RestaurantGalleryScreen | Images already downloaded remain available from Coil's disk cache |
| RecentlyViewedScreen | Shows restaurants saved in Room — fully available without network |
| FavoritesScreen | Favorite list falls back to last-known in-memory user snapshot |

### Offline Banner (example in HomeScreen)

```kotlin
if (uiState.isOffline) {
    Surface(
        modifier = Modifier.fillMaxWidth(),
        color = MaterialTheme.colorScheme.errorContainer
    ) {
        Row(
            modifier = Modifier.padding(horizontal = 16.dp, vertical = 8.dp),
            verticalAlignment = Alignment.CenterVertically,
            horizontalArrangement = Arrangement.spacedBy(8.dp)
        ) {
            Icon(
                Icons.Default.WifiOff,
                contentDescription = null,
                tint = MaterialTheme.colorScheme.onErrorContainer
            )
            Text(
                text = "Sin conexión — mostrando datos en caché",
                style = MaterialTheme.typography.bodySmall,
                color = MaterialTheme.colorScheme.onErrorContainer
            )
        }
    }
}
```

### EC Scenario — Restaurant Listing (Kotlin)

| Category | Description |
|---|---|
| Feature / flow | Restaurant browsing and detail view |
| Event description | User opens the app or navigates to Home/Detail with no internet |
| Connectivity issue | Network unavailable; Firestore request times out |
| System response | Repository catches the exception and falls back to in-memory TTL cache, then to Firestore Source.CACHE |
| Offline behavior | Previously fetched restaurants remain visible; restaurant detail shows cached data |
| Recovery behavior | Next successful fetch refreshes the in-memory cache; TTL is reset |
| Possible antipatterns avoided | No crash on network failure; no empty screen; no UI thread blocking |
| Caching + retrieval strategy | Network-first → in-memory TTL cache → Firestore disk cache |
| Storage type | In-memory list + Firestore SDK local persistence |

### EC Scenario — Recently Viewed (Kotlin)

| Category | Description |
|---|---|
| Feature / flow | Recently Viewed screen |
| Event description | User opens the Recently Viewed screen while offline |
| Connectivity issue | No internet connection |
| System response | Room DAO is queried directly; no network call is needed |
| Offline behavior | Full list of recently viewed restaurants is shown from local Room database |
| Recovery behavior | No recovery needed — Room is always available |
| Possible antipatterns avoided | Empty screen without explanation; network dependency for local history |
| Caching + retrieval strategy | Local-first (Room) |
| Storage type | Room (SQLite) |

### EC Scenario — Community Feed (Kotlin)

| Category | Description |
|---|---|
| Feature / flow | CommunityFeedScreen |
| Event description | User opens the feed while offline |
| Connectivity issue | No internet connection |
| System response | Firestore SnapshotListener delivers data from the SDK local cache automatically |
| Offline behavior | Last known feed is shown without any extra offline-specific code |
| Recovery behavior | When connection returns, the listener delivers the latest data in real time |
| Possible antipatterns avoided | Empty feed when offline; no feedback to user |
| Caching + retrieval strategy | Firestore SDK offline persistence (automatic) |
| Storage type | Firestore SDK local disk cache |
---

# Local Storage Strategies

## Flutter — Local Storage Strategy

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

## Kotlin — Local Storage Strategy

Room Database is used as the relational local storage strategy. Room was chosen over DataStore because it supports complex queries (`ORDER BY`, `LIMIT`, future joins) and is the standard Android solution for structured persistent data.

### Database Schema

**Database name:** `RestaurandesDatabase` (version 1)

```
Table: recently_viewed
┌─────────────┬──────────┬──────────────────────────────────┐
│ Column      │ Type     │ Description                      │
├─────────────┼──────────┼──────────────────────────────────┤
│ id          │ TEXT PK  │ Restaurant ID                    │
│ name        │ TEXT     │ Name                             │
│ category    │ TEXT     │ Category                         │
│ priceRange  │ TEXT     │ Price range                      │
│ rating      │ REAL     │ Average rating                   │
│ imageUrl    │ TEXT     │ Main image URL                   │
│ isOpen      │ INTEGER  │ Current open/closed state        │
│ viewedAt    │ INTEGER  │ Last access timestamp (ms)       │
└─────────────┴──────────┴──────────────────────────────────┘
```

### Entity

```kotlin
@Entity(tableName = "recently_viewed")
data class RecentlyViewedEntity(
    @PrimaryKey val id: String,
    val name: String,
    val category: String,
    val priceRange: String,
    val rating: Double,
    val imageUrl: String,
    val isOpen: Boolean,
    val viewedAt: Long = System.currentTimeMillis()
)
```

### DAO

```kotlin
@Dao
interface RecentlyViewedDao {
    @Query("SELECT * FROM recently_viewed ORDER BY viewedAt DESC LIMIT 20")
    fun getAll(): Flow<List<RecentlyViewedEntity>>

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insert(entity: RecentlyViewedEntity)

    @Query("DELETE FROM recently_viewed")
    suspend fun deleteAll()
}
```

### Data Flow

Every time the user opens a restaurant detail screen, the restaurant is automatically saved to Room. The RecentlyViewedScreen observes the DAO `Flow` in real time: any change is immediately reflected in the UI without a manual reload.

### Why Room over DataStore

- Room supports `ORDER BY viewedAt DESC LIMIT 20` natively in the query.
- Future features (search in history, date filtering) can be added as new DAO queries without schema migrations in simple cases.
- DataStore is better suited for single-value preferences (booleans, strings), not for lists of structured objects.
---

# Caching Strategies

## Flutter — Caching Strategy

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

## Kotlin — Caching Strategy

Three complementary cache levels are implemented:

### Level 1 — TTL Cache in memory (RestaurantRepositoryImpl)

Cache of the full restaurant list with a 5-minute time-to-live. Avoids re-downloading the entire collection on every navigation.

```kotlin
private companion object {
    const val CACHE_TTL_MS = 5 * 60 * 1000L // 5 minutes
}

private var cachedRestaurants: List<Restaurant> = emptyList()
private var cacheTimestamp: Long = 0L

private fun isCacheValid() =
    cachedRestaurants.isNotEmpty() &&
    (System.currentTimeMillis() - cacheTimestamp) < CACHE_TTL_MS
```

**Eviction policy:** Time-based — the cache is considered stale after 5 minutes and the next call forces a fresh Firestore read.

**Offline role:** If the network goes down within the TTL window, the cached list is returned without any network call.

### Level 2 — LruCache in memory (RestaurantRepositoryImpl)

Cache of individual restaurant objects using `android.util.LruCache`. When the user opens a detail screen for a restaurant they already visited, it is served instantly from memory without a network call.

```kotlin
private companion object {
    const val LRU_MAX_SIZE = 50 // max 50 restaurants in memory
}

private val restaurantLruCache = object : LruCache<String, Restaurant>(LRU_MAX_SIZE) {
    override fun sizeOf(key: String, value: Restaurant): Int = 1
}
```

**Query flow:**
```
getRestaurantById(id)
  │
  ├─ LRU hit?  → returns immediately (O(1), no network)
  │
  └─ LRU miss → Firestore (Dispatchers.IO) → saves in LRU → returns
```

**Eviction policy:** LRU (Least Recently Used) — when the cache reaches 50 entries, the least recently accessed restaurant is evicted to make room for the new one.

### Level 3 — Coil disk cache (images)

Coil automatically caches images to disk. Restaurant photos that have been downloaded once are available without an internet connection. The gallery screen benefits especially from this: photos navigated during a session stay on disk for later access.

### Cache Level Summary

| Level | Type | What it caches | Persistence | Size |
|---|---|---|---|---|
| TTL Cache | Memory | Full restaurant list | 5 minutes | Unlimited |
| LruCache | Memory | Individual restaurants | App session | 50 entries |
| Coil disk cache | Disk | Images | Permanent (until cleared) | ~250 MB |
| Firestore SDK cache | Disk | Firestore documents | Permanent | Managed by SDK |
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