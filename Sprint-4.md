# Sprint 4 Deliverable

# Project Resources

- **Flutter Repository:** [GitHub Repo](https://github.com/MovilesGrupo22/Flutter)
- **Kotlin Repository:** [GitHub Repo](https://github.com/MovilesGrupo22/Kotlin-app.git)

(All issues and milestones are at these repositories)

---

# Ethics Video

YouTube link: 

---

# Value Proposition

-----

# Home Profiling and Micro-Optimization

## Scenario

We profiled the Home screen reload when returning to Home during normal navigation.

Tooling:

- Flutter DevTools
- Performance tab
- CPU Profiler tab
- Profile mode
- Android arm64 device
- Impeller renderer

## Before Optimization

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

Interpretation: the bottleneck was mainly UI rebuild and layout work, not GPU rasterization.

## Implemented Micro-Optimization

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

### 4. Ignored stale filter results

If multiple filter operations run close together, only the latest result updates the UI.

```dart
final runId = ++_filterRunId;
final result = await RestaurantFilterIsolate.run(params);
if (!mounted || runId != _filterRunId) return;
```

## After Optimization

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

## Result

The optimization reduced unnecessary Home rebuild work by:

- removing the duplicated `StreamBuilder` rebuild path,
- avoiding repeated category and price extraction inside `build`,
- lazily building restaurant cards,
- preventing stale isolate results from updating the UI,
- isolating restaurant cards with `RepaintBoundary`.

The main improvement is reduced UI-thread work during Home reload. Some jank remains, but the expensive full-list rebuild pattern was removed, making the screen more scalable as the number of restaurants grows.

## Files Changed

- `lib/features/home/home_screen.dart`

----------------------------------------------

## Feature Summary

We implemented a new feature that keeps track of the restaurants recently opened by the user.

This helps users return quickly to restaurants they were exploring without searching again.

## New View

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

