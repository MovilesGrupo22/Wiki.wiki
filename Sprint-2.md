# 0. Project Resources

- **Project Management:** [GitHub Project Board](https://github.com/orgs/MovilesGrupo22/projects/1/views/1)
- **Flutter Repository:** [GitHub Repo](https://github.com/MovilesGrupo22/Flutter)
- **Kotlin Repository:** [GitHub Repo](https://github.com/MovilesGrupo22/Kotlin-app.git)
---

# 1. Ethics Video

YouTube link: [Sprint 2 ethics video](https://www.youtube.com/watch?v=damDcKAIAW0)

---

# 2. Business Questions (BQs)

In this section we explain the business questions that guide the development of our application.  
Since our current product is **Restaurandes**, these questions focus on restaurant discovery, user engagement, favorites, and reviews.

### BQ1: What are the most viewed food place pages in the app?
#### Type 2
#### Tool: Firebase Analytics + Restaurant Detail Flow
#### Rationale:
This question identifies which food places attract the highest level of user attention inside the app. High page views may indicate strong curiosity, better visibility, or effective positioning in the interface. Conversely, low visibility may reveal discoverability problems.
#### Current Implementation:
- The app includes a restaurant detail screen that users can open from the home screen, search results, favorites, map markers, and comparison flow.
- Each time a restaurant detail page is opened, the app logs a restaurant_view event through Firebase Analytics.
#### Pending Analytics Implementation:
- Dashboard or Firebase report to visualize the ranking of most viewed restaurants.

---

### BQ2: What are the most visited food places according to app interactions?
#### Type 2
#### Tool: Firebase Analytics + Firestore metadata
#### Rationale:
This question measures which establishments generate the highest number of interactions (clicks, detail views, favorites, navigation requests). It allows comparison between digital engagement and real world preferences.
#### Current Implementation:
- The app supports multiple interaction points with restaurants: detail page visits, favorite toggles, review creation, and directions requests.
- Restaurant detail views are tracked through Firebase Analytics.
- Favorite actions are stored in Firestore and also logged in Analytics.
#### Pending Analytics Implementation:
- A report that ranks food places according to total interaction volume.

---

### BQ3: Which filters (price, type of food, rating) are most frequently used by students when searching for a restaurant?
#### Type 2
#### Tool: Firebase Analytics + Search and Filter Flow
#### Rationale:
This question focuses on understanding which search filters students rely on most during restaurant discovery. Identifying the most frequently used filters allows us to prioritize interface elements, simplify navigation, and highlight the criteria that truly matter to users, making the search process faster and more intuitive.
#### Current Implementation:
- The app includes filter chips in the home screen, such as All, Open, and dynamic food categories.
- When a user selects a filter, the app logs the event through Firebase Analytics using filter_applied
#### Pending Analytics Enhancement:
- A log favorite/unfavorite events in Firebase Analytics for richer dashboards.

---

### BQ4: Which sections of the app (Home, Map, Search, Favorites) generate the highest user interaction?
#### Type 2
#### Tool: Firebase Analytics + Screen Navigation Flow
#### Rationale:
This question identifies which areas of the application concentrate the most user activity. High interaction in specific sections may indicate intuitive navigation and perceived usefulness, while low interaction may reveal discoverability or usability issues.
#### Current Implementation:
- The app already includes the main sections required for restaurant discovery: Home, Map, Search, Favorites, and Profile.
- The application logs section views through Firebase Analytics using screen_view.
#### Pending Enhancement:
- Compare total views and interactions per section to identify the highest engagement areas.
- Use the results to refine navigation priorities and improve low-performing sections.
---

### BQ5: What percentage of users who view a restaurant page end up saving it to Favorites?
#### Type 3
#### Tool: Firebase Analytics + Firestore
#### Rationale:
This question measures the conversion rate between viewing restaurant details and saving the place to Favorites. It evaluates whether the Favorites feature provides meaningful value to users or if it is underutilized.
#### Current Implementation:
- Users can open restaurant detail pages from the home screen, search results, favorites, map markers, and comparison screen.
- Each time a restaurant detail page is opened, the app logs a restaurant_view event in Firebase Analytics.
#### Pending Analytics Implementation:
- Build a report to identify which restaurant pages receive the highest number of views.

---

### BQ6: When deciding where to eat, do students prefer a map-based view or a filtered list of food places?
#### Type 3
#### Tool: Firebase Analytics + Screen Navigation Flow
#### Rationale:
This question compares two alternative navigation features, Map View and Filtered List View, to determine which interface supports decision-making more effectively.
#### Current Implementation:
- The app includes filter chips such as All, Open, TopRated, and food categories.
- The implementation logs filter usage through Firebase Analytics when users interact with the home screen filters.
#### Pending Analytics Implementation:
- Track and aggregate filter usage events to identify the most frequently used filters.
- Compare filter usage patterns to determine which search criteria are the most important for students.

# 3. Analytics Pipeline (AP)

![Diagrama sin título](https://github.com/user-attachments/assets/e3abdcde-55e3-4b73-8991-4e30f2571ddb)

[Analytics Pipeline](https://app.diagrams.net/?src=about)

## Pipeline Description

### 1. Data Sources
Our analytics system begins with data from three sources: the device's GPS sensor, which provides contextual location data used to detect nearby restaurants; the Firestore database, which stores the core collections of restaurants, reviews, and user profiles loaded at startup; and user interaction data, which captures every action the user performs inside the app, such as searches, filter selections, restaurant views, and favorite saves.

### 2. Integration and Ingestion Layer
In this layer we have two key components: the Firebase REST API and the ViewModels. Following the MVVM pattern, when the app starts or a user action is triggered, the Firebase API retrieves the relevant data from the data source and delivers it to the corresponding ViewModel (HomeViewModel, SearchViewModel, DetailViewModel), which begins processing it and exposing it to the UI.

### 3. Storage Layer
In this layer, an Adapter implemented via DTOs and Mappers transforms raw Firestore documents into structured domain objects that the app can work with. Once transformed, the data is available through Firebase Firestore DB (restaurants, users, reviews) and represented as App Models — clean Kotlin data classes such as Restaurant, User, Review, and Location — which serve as the foundation for all operations within the app.

### 4. Processing Layer
In this step, the AnalyticsViewModel calls the AnalyticsService, which uses the Firebase Analytics SDK to log user events such as restaurant_view, filter_applied, screen_view, restaurant_favorited, and user_session_start. These events are batched locally and sent to Firebase, which processes and aggregates them to answer the defined Business Questions across Types 1 through 5.

### 5. Presentation Layer
In this final layer, Firebase Analytics is responsible for displaying the results of user behavior. Through its Real-Time Analytics dashboard, it presents active user counts (BQ1 - WAU), most viewed restaurants (BQ2), section interaction heatmaps (BQ2), view-to-favorite conversion funnels (BQ3), and feature adoption rates for Compare and Dietary Tags (BQ3), as well as peak demand patterns (BQ4) and decision time impact metrics (BQ5).

# 4. Architectural Design

## General Architecture Style: **Layered Architecture with Repository + Service Pattern**

The current Flutter implementation is not structured as MVVM.  
The app follows a **layered architecture** organized around:

1. **UI / Presentation Layer**
2. **Repository Layer**
3. **Service Layer**
4. **Model Layer**
5. **Backend Layer (Firebase)**

This separation helps keep UI code cleaner and centralizes data access logic.

Meanwhile, the current Kotlin implementation is structured using a layered architecture combined with the MVVM pattern, Repository pattern, and Dependency Injection.

The app follows these main layers:

1. **UI / Presentation Layer**
2. **Domain Layer**
3. **Repository / Data Layer**
4. **Service Layer**
5. **Backend Layer (Firebase)**

---

## Architecture Overview

### UI / Presentation Layer
This layer contains all the screens and reusable widgets that the user interacts with.

Examples:
- `login_screen.dart` / `LoginScreen.kt`
- `register_screen.dart` / `RegisterScreen.kt`
- `home_screen.dart` / `HomeScreen.kt`
- `search_empty_screen.dart` / `SearchScreen.kt`
- `favorites_screen.dart` / `FavoritesScreen.kt`
- `profile_screen.dart` / `ProfileScreen.kt`
- `restaurant_detail_screen.dart` / `RestaurantDetailScreen.kt`
- `reviews_screen.dart` / `RestaurantReviewsScreen.kt`
- `write_review_screen.dart` / `RestaurantReviewsScreen.kt`
- `custom_bottom_navbar.dart` / `HomeScreen.kt`

#### Responsibility:
- Render visual components
- Handle navigation
- Trigger user actions such as login, search, favorite toggling, and review submission

---

### Repository Layer
The repository layer centralizes data orchestration between services and UI.

Example:
- `restaurant_repository.dart` / `RestaurantRepositoryImpl.kt`
- `UserRepositoryImpl.kt`
- `ReviewRepositoryImpl.kt`
- `LocationRepositoryImpl.kt`

#### Responsibilities:
- Fetch restaurants from Firestore
- Read and update user-specific state such as favorites
- Read and write reviews
- Access device location services
- Keep the rest of the app independent from low-level backend and Android data-source details


---

### Service Layer
The service layer connects directly with Firebase services.

Examples:
- `auth_services.dart`
- `restaurant_service.dart`
- `review_service.dart`
- `user_service.dart`
- `AnalyticsService.kt`

#### Responsibilities:
- Centralize analytics event logging
- Send events to Firebase Analytics
- Support the business questions implemented in the sprint
- Provide a simplified interface over Firebase Analytics usage

---

### Model Layer (Flutter)
This layer defines the app’s core entities.

Examples:
- `restaurant.dart`
- `review.dart` 
- `user_profile.dart`

#### Responsibilities:
- Represent the application data in a structured way
- Convert Firestore documents into strongly typed Dart objects

---

### Domain Layer (Kotlin)
This layer contains the core business logic of the application. It defines the entities, repository contracts, and use cases used by the app.

Examples:

`Restaurant.kt`
`Review.kt`
`User.kt`
`Location.kt`
`RestaurantRepository.kt`
`ReviewRepository.kt`
`UserRepository.kt`
`LocationRepository.kt`
`GetRestaurantsUseCase.kt`
`GetNearbyRestaurantsUseCase.kt`
`SearchRestaurantsUseCase.kt`
`ToggleFavoriteUseCase.kt`
`SignInUseCase.kt`

#### Responsibilities:

- Represent the core business entities of the app
- Define repository interfaces independently from Firebase or Android-specific code
- Encapsulate business actions through use cases
- Keep the business layer independent from UI and persistence details

---

### Backend Layer
The current backend is based on Firebase:
- **Firebase Authentication**
- **Cloud Firestore**

#### Responsibility:
- Store user credentials and session information
- Store restaurant data
- Store user profiles
- Store favorite restaurants
- Store reviews and aggregate metrics such as `rating` and `reviewCount`

---

## Proposed Architecture Diagram

![Sprint 2 Architecture](PASTE_ARCHITECTURE_IMAGE_LINK_HERE)

Diagram link: [Sprint 2 Architecture Design](PASTE_ARCHITECTURE_DIAGRAM_LINK_HERE)

---

## Data Flow

To show how data moves through the system, we propose the following sequence diagrams:

### Showing restaurant information
1. The user opens the Home, Search, Favorites, or Detail screen.
2. The screen requests data from `RestaurantRepository`.
3. The repository uses `RestaurantService` and `UserService`.
4. The services query Firestore.
5. Firestore returns raw documents.
6. The app converts them into `Restaurant` objects.
7. The UI renders the restaurant information.

### Writing a review
1. The user opens the restaurant detail screen.
2. The user navigates to the write review screen.
3. The form sends the review to `ReviewService`.
4. `ReviewService` creates the review document in Firestore.
5. A Firestore transaction updates the restaurant’s `rating` and `reviewCount`.
6. The updated data is shown in the reviews and detail sections.

### Managing favorites
1. The user taps the favorite icon.
2. The UI calls `RestaurantRepository.toggleFavorite`.
3. The repository delegates to `UserService`.
4. `UserService` updates the user document in Firestore.
5. The UI reloads data and reflects the new favorite state.

> **Status:** [PENDING] Add sequence diagrams as images.

---

## Design Patterns

### Repository
- **Definition:** Mediates between the application and the data sources, exposing a cleaner interface to the rest of the system.
- **In our architecture:** `restaurant_repository.dart` combines restaurant data with user favorites and exposes operations such as fetch, filter, and toggle favorite.
- **Why it matters:** It separates UI logic from persistence logic and improves maintainability.

### Service Layer
- **Definition:** Encapsulates communication with external services or backend APIs.
- **In our architecture:** `AuthServices`, `RestaurantService`, `ReviewService`, and `UserService` interact directly with Firebase.
- **Why it matters:** It prevents backend code from leaking into UI screens and keeps responsibilities separated.

### Singleton
- **Definition:** Ensures a single shared instance of an object.
- **In our architecture:** Firebase SDK access is handled through singleton-style instances such as `FirebaseAuth.instance` and `FirebaseFirestore.instance`.
- **Why it matters:** It avoids unnecessary duplication of backend connections and follows Firebase’s intended usage.

### Model Mapping / DTO-style conversion
- **Definition:** Converts raw backend documents into structured application objects.
- **In our architecture:** Methods such as `Restaurant.fromFirestore`, `Review.fromFirestore`, and `UserProfile.fromFirestore` transform Firestore data into Dart models.
- **Why it matters:** It keeps the rest of the application working with consistent, typed entities.

### Transaction-based consistency
- **Definition:** Ensures that multiple related backend updates happen atomically.
- **In our architecture:** `ReviewService.createReview()` uses a Firestore transaction to create a review and update the restaurant’s aggregate metrics together.
- **Why it matters:** It keeps `rating` and `reviewCount` consistent with the review data.

---

# 5. List of Implemented Features

Below, we classify the app functionalities according to the six required feature types.  
Whenever a feature is not yet implemented in the Flutter repository, it is explicitly marked as **[PENDING]**.

## 5.1 Flutter Features

### a. Functionality that uses at least one sensor in the phone

> **Status:** [PENDING] No phone sensor integration is evidenced in the current Flutter repository.

#### Current situation
- The app includes a `MapScreen`, but it is currently a **visual/mock map**, not a real GPS- or sensor-based implementation.
- No location package, motion sensor, camera, microphone, light sensor, or similar hardware sensor integration was found in the current codebase.

#### Planned extension
- Add geolocation to show nearby restaurants or location-aware recommendations.
- Use permissions and sensor APIs to make this section fully compliant.

---

### b. Functionality that answers type 2 questions (direct user experience improvement)

#### Feature 1: Multi-field restaurant search
**Explanation:**  
The app allows users to search restaurants by **name, category, address, and tags**.

**Justification:**  
This directly improves the user experience by reducing the time and effort needed to find relevant restaurants.

---

#### Feature 2: Favorite restaurants
**Explanation:**  
Users can save and remove restaurants from favorites from multiple places in the app, and they can later access them in a dedicated favorites section.

**Justification:**  
This improves usability by letting users quickly return to restaurants they care about.

---

#### Feature 3: Restaurant detail view
**Explanation:**  
Each restaurant has a dedicated detail screen that displays richer information such as image, description, category, rating, review count, address, opening hours, and tags.

**Justification:**  
This improves the decision-making experience by giving the user relevant information in one place.

---

#### Feature 4: Review reading and writing flow
**Explanation:**  
Users can browse recent reviews and submit their own reviews and ratings for restaurants.

**Justification:**  
This improves the product experience by supporting feedback, trust, and community-generated information.

---

### c. Functionality that is context-aware

#### Feature: Authenticated-user-aware personalization
**Explanation:**  
The app adapts some of its content according to the currently authenticated user.  
For example, favorites are loaded from the logged-in user document, and profile information is shown using the current user session.

**Justification:**  
This is a basic form of context awareness because the app behavior changes depending on **who the current user is**.

> **Note:** This is a valid but still limited form of context awareness.  
> **[PENDING]** Stronger context-aware features such as location, time, or environment-based adaptation are not yet implemented.

---

### d. Functionality considered a smart feature

#### Feature: Multi-attribute search and filtering
**Explanation:**  
The app does not search only by one field. Instead, it checks multiple restaurant attributes such as **name, category, address, and tags**, which helps users find relevant options more effectively.

**Justification:**  
This can be considered a lightweight smart feature because it uses structured restaurant metadata to improve relevance during search.

> **Note:** This is currently the closest implemented feature to a “smart” capability in the Flutter repo.  
> **[PENDING]** A stronger smart feature could be recommendation ranking, personalized suggestions, or location-aware restaurant suggestions.

---

### e. Functionality that allows user authentication

#### Feature: Firebase Authentication (login, register, logout)
**Explanation:**  
The app allows users to create an account, sign in with email and password, and log out.  
When a new user registers, the system also creates a Firestore user document with initial profile data.

**Justification:**  
This feature ensures secure access and user identity management, which is essential for personalized features such as favorites, profile, and reviews.

---

### f. Functionality that uses external services

#### Feature 1: Firebase Authentication
**Explanation:**  
The app uses Firebase Authentication to handle user registration, login, and session management.

**Justification:**  
This is an external backend service that provides secure authentication capabilities.

#### Feature 2: Cloud Firestore
**Explanation:**  
The app uses Cloud Firestore to store and retrieve restaurants, users, favorites, and reviews.

**Justification:**  
This is an external cloud database service that supports the application’s core functionality.

#### Feature 3: Remote image loading
**Explanation:**  
Restaurant images are loaded from remote URLs and rendered in the restaurant detail screen.

**Justification:**  
This depends on external network resources and improves the richness of the content shown to the user.

---

### Backend-Driven Features (Flutter)

| **Feature** | **Description** | **Justification** |
|-------------|-----------------|-------------------|
| **User registration** | Creates both the Firebase Auth account and an initial Firestore user document. | Supports authentication and initializes user profile data. |
| **User login/logout** | Uses Firebase Authentication for session handling. | Enables secure access and personalized experiences. |
| **Fetch restaurants** | Reads restaurant documents from Firestore. | Provides the core content of the app. |
| **Favorite toggle** | Updates the `favoriteRestaurants` list in the user document. | Supports personalization and engagement tracking. |
| **Fetch favorites** | Combines restaurant data with the user’s stored favorites. | Allows users to revisit saved restaurants quickly. |
| **Fetch reviews** | Retrieves the reviews associated with a restaurant. | Enriches restaurant detail pages with user feedback. |
| **Create review** | Stores a new review and updates aggregate restaurant metrics using a transaction. | Ensures consistency between individual reviews and summary metrics. |
| **Fetch profile** | Loads the current user profile from Firestore. | Supports profile display and personalized user context. |

---

## 5.2 Kotlin Features

### a. Functionality that uses at least one sensor in the phone
#### Feature : Real-time location usage in Map and Directions
**Explanation:**  
The app uses the device location sensor through Android location services to obtain the user’s current position. This location is shown on the map and is also used when opening directions to a selected restaurant.

**Justification:**  
This satisfies the sensor requirement because the application reads real-time geographic coordinates from the phone and uses them in the restaurant discovery flow. The sensor data supports nearby exploration and navigation-oriented interactions.

---

### b. Functionality that answers type 2 questions

#### Feature 1: Multi-field restaurant search

**Explanation:**
The app allows users to search restaurants by name, category, description, and tags. This helps users find relevant places more quickly and with less friction.

**Justification:**
This answers type 2 questions because it directly improves user experience by reducing the time and effort required to find restaurants.

---

#### Feature 2: Favorite restaurants

**Explanation:**
Users can save and remove restaurants from favorites and later access them in a dedicated favorites section.

**Justification:**
This supports type 2 questions because it improves usability and helps users return quickly to restaurants they care about.

---

#### Feature 3: Restaurant detail view

**Explanation:**
Each restaurant has a detail screen that displays richer information such as image, description, category, rating, review count, address, opening hours, and tags.

**Justification:**
This improves the decision-making experience by giving the user relevant information in one place.

---

#### Feature 4: Review reading and writing flow

**Explanation:**
Users can browse recent reviews and submit their own reviews and ratings for restaurants.

**Justification:**
This improves product experience by supporting feedback, trust, and community-generated information.

---

### c. Functionality that is context-aware

#### Feature: Location-aware restaurant exploration and navigation

**Explanation:**
The app adapts part of its behavior according to the user’s current geographic context. It can show the user’s current location on the map, load nearby restaurants, and open directions to a restaurant based on the user’s present position.

**Justification:**
This is a context-aware feature because the app changes what it shows and how it behaves depending on where the user is. The feature uses location as contextual information to support restaurant discovery and decision-making.

---

### d. Functionality considered a smart feature
#### Feature: Multi-attribute search and restaurant comparison

**Explanation:**
The app does not search only by one field. Instead, it checks multiple restaurant attributes such as name, category, description, and tags. In addition, the compare feature helps users evaluate two restaurants side by side using relevant attributes such as rating, price, distance, review count, and open status.

**Justification:**
This can be considered a lightweight smart feature because it uses structured restaurant metadata to improve relevance during search and to support better decision-making during comparison. It is not full recommendation intelligence, but it goes beyond a simple static list.

---

### e. Functionality that allows user authentication
#### Feature: Firebase Authentication (login, register, logout)

**Explanation:**
The app allows users to create an account, sign in with email and password, and log out. When a new user registers, the system also creates a Firestore user document with profile information.

**Justification:**
This feature ensures secure access and user identity management, which is essential for personalized features such as favorites, profile data, and review submission.

---

### f. Functionality that uses external services
#### Feature 1: Firebase services integration

**Explanation:**
The app uses Firebase Authentication, Firestore, and Firebase Analytics. Firestore stores restaurants, users, favorites, and reviews, while Analytics captures events for business questions.

**Justification:**
This satisfies the external services requirement because the app depends on cloud-based third-party services for authentication, persistence, and analytics.

---

#### Feature 2: Google Maps and navigation integration

**Explanation:**
The app uses Google Maps to display restaurant locations and the user’s position. It also opens directions in a map application for route guidance to a selected restaurant.

**Justification:**
This is an external service because the app relies on Google mapping and navigation infrastructure to support geolocation, exploration, and route guidance.

---

# 6. Current Gaps / Pending Work

This section is useful to keep the wiki honest and aligned with the current state of the repository.

## Flutter gaps identified from the current repository
- **Analytics instrumentation is not yet implemented** in the reviewed Flutter repo.
- **Phone sensors are not integrated yet**.
- **The map screen is currently mock/visual**, not based on real geolocation.
- **HomeFilteredScreen still uses dummy data** instead of Firestore.
- **No advanced recommendation engine** was found yet.
- **No explicit caching/offline layer** was found.

---

# 7. Evidence / Screenshots

## Flutter
- Login screen: 
<img width="246" height="524" alt="Login View" src="https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/Login_view.jpg?raw=true" />

- Register screen: 
<img width="248" height="529" alt="Register View" src="https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/Register_view.jpg?raw=true" />

- Home screen: 
<img width="254" height="528" alt="Home View" src="https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/Home_Screen.jpg?raw=true" />

- Search screen: 
<img width="250" height="528" alt="Search View" src="https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/Search_view.jpg?raw=true" />

- Favorites screen: 
<img width="244" height="528" alt="Favorites View" src="https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/Favorites_view.jpg?raw=true" />

- Profile screen: 
<img width="253" height="516" alt="Profile View" src="https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/Profile_view.jpg?raw=true" />

- Restaurant detail screen: 
<img width="249" height="520" alt="Restaurant Detail View" src="https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/Details_view.jpg?raw=true" />

<img width="249" height="520" alt="Restaurant Detail View2" src="https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/Details_view2.jpg?raw=true" />

- Reviews screen: 
<img width="248" height="522" alt="Reviews view" src="https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/Reviews_view.jpg?raw=true" />

- Write a review screen:
<img width="250" height="522" alt="Write reviews view" src="https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/Write_Review_view.jpg?raw=true" />

- Map screen: 
<img width="250" height="522" alt="Map view" src="https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/Map_view.jpg?raw=true" />

- Map Details screen:
<img width="250" height="522" alt="image" src="https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/Detail_map_view.jpg?raw=true" />

- Compare restaurants screen: 
<img width="252" height="529" alt="Compare View" src="https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/Compare_view.jpg?raw=true" />

<img width="252" height="529" alt="Compare View2" src="https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/Compare_view2.jpg?raw=true" />

## Kotlin
- Login screen: 
<img width="246" height="524" alt="Captura de pantalla 2026-03-20 024505" src="https://github.com/user-attachments/assets/a9cb1862-e595-471b-87b4-a43c630b6cdc" />

- Register screen: 
<img width="248" height="529" alt="Captura de pantalla 2026-03-20 024517" src="https://github.com/user-attachments/assets/fbf5cc0d-6f6f-463c-8d66-34500e15c8c6" />

- Home screen: 
<img width="254" height="528" alt="Captura de pantalla 2026-03-20 024825" src="https://github.com/user-attachments/assets/509cf83a-3b62-4d48-bacc-b5e81397889b" />

- Search screen: 
<img width="250" height="528" alt="Captura de pantalla 2026-03-20 024101" src="https://github.com/user-attachments/assets/408880a2-5f21-4a3a-a473-5d1e9ffc8d56" />

- Favorites screen: 
<img width="244" height="528" alt="Captura de pantalla 2026-03-20 024121" src="https://github.com/user-attachments/assets/a98b9e8e-a137-4ea2-a3e0-bf998b45bff3" />

- Profile screen: 
<img width="253" height="516" alt="Captura de pantalla 2026-03-20 024139" src="https://github.com/user-attachments/assets/ad8ebec1-a445-49b6-bfad-0a66d924c506" />

- Restaurant detail screen: 
<img width="249" height="520" alt="Captura de pantalla 2026-03-20 024155" src="https://github.com/user-attachments/assets/075bc196-5e21-4b54-be3d-6edb63ff7dab" />

- Reviews screen: 
<img width="248" height="522" alt="Captura de pantalla 2026-03-20 024218" src="https://github.com/user-attachments/assets/7d48b973-4198-4af2-a9d6-bace85679b43" />

- Write a review screen:
<img width="250" height="522" alt="image" src="https://github.com/user-attachments/assets/331fb36c-ffb6-4f3f-976e-2144bc130814" />

- Map screen: 
<img width="250" height="522" alt="image" src="https://github.com/user-attachments/assets/2035c794-17de-4bab-862f-c51189a21ba1" />

- Open Directions screen:
<img width="250" height="522" alt="image" src="https://github.com/user-attachments/assets/6edeffd9-d294-4558-8b72-66ee13eb9174" />

- Compare restaurants screen: 
<img width="252" height="529" alt="Captura de pantalla 2026-03-20 024402" src="https://github.com/user-attachments/assets/cf6945fe-214d-4999-81db-ec77f52ddcb0" />
