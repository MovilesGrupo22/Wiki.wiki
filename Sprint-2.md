# Project Resources

- **Project Management:** [GitHub Project Board](https://github.com/orgs/MovilesGrupo22/projects/1/views/1)
- **Flutter Repository:** [GitHub Repo](https://github.com/MovilesGrupo22/Flutter)
- **Kotlin Repository:** [GitHub Repo](https://github.com/MovilesGrupo22/Kotlin-app.git)

---

# Ethics Video

YouTube link: [Sprint 2 ethics video](https://www.youtube.com/watch?v=damDcKAIAW0)

---

# Business Questions (BQs)

In this section we explain the business questions that guide the development of our application.  
Since our current product is **Restaurandes**, these questions focus on restaurant discovery, user engagement, favorites, and reviews.

These BQs were defined for the system as a whole. The current Kotlin implementation includes explicit Firebase Analytics integration. The current Flutter implementation already supports the corresponding user flows, Firestore-backed interactions, and screen structure needed to answer these questions, while explicit analytics event instrumentation remains the pending alignment step for full parity across both clients.

### BQ1: What are the most viewed food place pages in the app?
#### Type 2
#### Tool: Firebase Analytics + Restaurant Detail Flow
#### Rationale:
This question identifies which food places attract the highest level of user attention inside the app. High page views may indicate strong curiosity, better visibility, or effective positioning in the interface. Conversely, low visibility may reveal discoverability problems.
#### Current Implementation:
- The app includes a restaurant detail screen that users can open from the home screen, search results, favorites, and map markers.
- The underlying detail navigation flow is already implemented in both clients.
- In Kotlin, the restaurant detail flow is connected to Firebase Analytics.
- In Flutter, the detail screen, repository access, and navigation flows are already implemented and are ready for equivalent analytics instrumentation.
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
- Favorite actions are stored in Firestore.
- Review creation updates restaurant metrics in Firestore.
- In Kotlin, the corresponding interaction events are logged through Firebase Analytics.
- In Flutter, these interaction flows are already implemented and backed by Firestore.
#### Pending Analytics Implementation:
- A report that ranks food places according to total interaction volume.

---

### BQ3: Which filters (price, type of food, rating) are most frequently used by students when searching for a restaurant?
#### Type 2
#### Tool: Firebase Analytics + Search and Filter Flow
#### Rationale:
This question focuses on understanding which search filters students rely on most during restaurant discovery. Identifying the most frequently used filters allows us to prioritize interface elements, simplify navigation, and highlight the criteria that truly matter to users, making the search process faster and more intuitive.
#### Current Implementation:
- The app includes search and filter-oriented restaurant discovery flows.
- Flutter includes multi-field restaurant search and category-based filtered navigation.
- Kotlin includes the equivalent search experience with analytics support.
#### Pending Analytics Enhancement:
- Log filter selection events consistently across both clients.
- Build a report to identify the most frequently used criteria.

---

### BQ4: Which sections of the app (Home, Map, Search, Favorites) generate the highest user interaction?
#### Type 2
#### Tool: Firebase Analytics + Screen Navigation Flow
#### Rationale:
This question identifies which areas of the application concentrate the most user activity. High interaction in specific sections may indicate intuitive navigation and perceived usefulness, while low interaction may reveal discoverability or usability issues.
#### Current Implementation:
- The app already includes the main sections required for restaurant discovery: Home, Map, Search, Favorites, and Profile.
- Navigation is implemented through a reusable bottom navigation component in Flutter and equivalent screen navigation in Kotlin.
- Kotlin logs screen-related events through Firebase Analytics.
- Flutter already has the navigational structure and screen separation needed for equivalent instrumentation.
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
- Users can open restaurant detail pages from the home screen, search results, favorites, and map markers.
- Users can toggle favorites from home, favorites, and detail flows.
- Favorites are persisted in Firestore and reflected in the user-specific experience.
- Kotlin includes analytics support for this flow.
#### Pending Analytics Implementation:
- Build a report that compares restaurant page views against favorite conversions.
- Add the equivalent event instrumentation in Flutter for direct conversion measurement.

---

### BQ6: When deciding where to eat, do students prefer a map-based view or a filtered list of food places?
#### Type 3
#### Tool: Firebase Analytics + Screen Navigation Flow
#### Rationale:
This question compares two alternative navigation features, Map View and Filtered List View, to determine which interface supports decision-making more effectively.
#### Current Implementation:
- The app includes a map-based exploration view and filtered list navigation.
- Flutter includes a Google Maps-based restaurant exploration screen and a filtered list experience through category-based navigation and search.
- Kotlin includes equivalent restaurant discovery flows with analytics support.
#### Pending Analytics Implementation:
- Track and aggregate screen and feature usage events to compare map usage versus filtered-list usage.
- Use the results to determine which discovery strategy students prefer most.

---

# Analytics Pipeline (AP)

![Diagrama sin título](https://github.com/user-attachments/assets/e3abdcde-55e3-4b73-8991-4e30f2571ddb)

[Analytics Pipeline](https://app.diagrams.net/?src=about)

## Pipeline Description

### Data Sources
Our analytics system begins with data from multiple sources: the Firestore database, which stores the core collections of restaurants, reviews, and user profiles; authentication state, which identifies the active user session; and user interaction data, which captures every action the user performs inside the app, such as searches, section navigation, restaurant views, favorite saves, review submissions, and map interactions. In the Kotlin implementation, location-aware restaurant exploration also contributes contextual interaction data for analytics purposes.

### Integration and Ingestion Layer
This layer is responsible for moving operational data and interaction data into the application flow. In Flutter, repositories and services coordinate the retrieval of restaurant, review, and user information from Firebase. In Kotlin, the same process is coordinated through ViewModels, repositories, use cases, and services. In both implementations, Firebase services act as the bridge between application logic and cloud-backed data sources.

### Storage Layer
At this layer, operational application data is stored in Firebase Authentication and Cloud Firestore. Firestore stores restaurants, reviews, user profiles, and favorite references. Application models then represent that data in a structured way in each client. In Kotlin, domain entities and repository contracts keep the representation independent from infrastructure details. In Flutter, models such as `Restaurant`, `Review`, and `UserProfile` provide typed access to Firestore data.

### Processing Layer
The processing layer transforms user interactions into analytics events and application metrics. In Kotlin, `AnalyticsService` logs events such as restaurant detail views, screen visits, filter usage, favorites, and user session activity through Firebase Analytics. In Flutter, the corresponding application flows are already implemented and can be instrumented using the same event taxonomy. At this layer, raw application behavior is converted into the metrics needed to answer the business questions.

### Presentation Layer
In the final layer, Firebase Analytics presents the aggregated results of user behavior through dashboards and reports. These results can be used to analyze the most viewed restaurants, section engagement, favorite conversion behavior, filter adoption, and the relative usage of map-based versus list-based restaurant discovery. This layer provides the evidence needed to support the business questions of the sprint.

---

# Architectural Design

## General Architecture Style: **Layered Architecture with Repository + Service Pattern**

The current Flutter implementation is not structured as MVVM.  
The app follows a **layered architecture** organized around:

- **UI / Presentation Layer**
- **Repository Layer**
- **Service Layer**
- **Model Layer**
- **Backend Layer (Firebase)**

This separation helps keep UI code cleaner and centralizes data access logic.

Meanwhile, the current Kotlin implementation is structured using a layered architecture combined with the MVVM pattern, Repository pattern, and Dependency Injection.

The app follows these main layers:

- **UI / Presentation Layer**
- **Domain Layer**
- **Repository / Data Layer**
- **Service Layer**
- **Backend Layer (Firebase)**

### Architectural Rationale

The system was designed using a common mobile architecture that is independent of the implementation technology. Although two client applications are developed in different technologies, both follow the same architectural principles: separation of concerns, layered organization, reusable domain models, encapsulated data access, and cloud-backed persistence through Firebase services.

The proposed solution adopts a layered architecture to ensure that the system design remains independent from the implementation technology. This decision is especially appropriate because the project requires two mobile applications developed in different frameworks. By defining the architecture around layers rather than around a specific language, both implementations can preserve the same structural logic and quality attributes.

The architecture separates the user interface, application data coordination, service access, and backend infrastructure. This separation reduces coupling between responsibilities and makes the solution easier to understand, maintain, and evolve. The UI layer is responsible for interaction and presentation, the repository layer centralizes application-oriented data logic, the service layer encapsulates communication with backend services, and Firebase provides authentication and persistence infrastructure.

In addition, the use of models as shared conceptual entities allows both applications to represent the same business objects consistently, such as restaurants, reviews, and users, regardless of the technology used to implement them. This contributes to coherence between platforms and simplifies future maintenance and extension of the system.

Therefore, the selected architecture is justified because it supports cross-technology consistency, improves maintainability, promotes modularity, and facilitates the development of equivalent functionality in both mobile applications.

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

Examples:
- `restaurant_repository.dart` / `RestaurantRepositoryImpl.kt`
- `UserRepositoryImpl.kt`
- `ReviewRepositoryImpl.kt`
- `LocationRepositoryImpl.kt`

#### Responsibilities:
- Fetch restaurants from Firestore
- Read and update user-specific state such as favorites
- Read and write reviews
- Access device location services where supported by the implementation
- Keep the rest of the app independent from low-level backend and Android data-source details

---

### Service Layer
The service layer connects directly with Firebase services and external integrations.

Examples:
- `auth_services.dart`
- `restaurant_service.dart`
- `review_service.dart`
- `user_service.dart`
- `AnalyticsService.kt`

#### Responsibilities:
- Communicate directly with Firebase Authentication and Firestore
- Support restaurant, review, and user persistence flows
- Centralize analytics event logging in the Kotlin client
- Provide a simplified interface over backend and analytics operations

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

![Sprint 2 Architecture](https://github.com/MovilesGrupo22/Wiki/blob/main/imgs/Layer%20Architecture.jpg?raw=true)

Diagram link: [Sprint 2 Architecture Design](https://drive.google.com/file/d/1LoqOIfdf2UgpDGcZmPoUDPtp2U8jsqT9/view?usp=sharing)

---

## Data Flow

To show how data moves through the system, we propose the following sequence descriptions:

### Showing restaurant information
1. The user opens the Home, Search, Favorites, Map, or Detail screen.
2. The screen requests data from `RestaurantRepository`.
3. The repository uses `RestaurantService` and, when needed, `UserService`.
4. The services query Firestore.
5. Firestore returns raw documents.
6. The application converts them into `Restaurant` objects.
7. The UI renders the restaurant information.

### Writing a review
1. The user opens the restaurant detail screen.
2. The user navigates to the write review screen.
3. The form sends the review to `ReviewRepository`.
4. `ReviewRepository` delegates to `ReviewService`.
5. `ReviewService` creates the review document in Firestore.
6. A Firestore transaction updates the restaurant’s `rating` and `reviewCount`.
7. The updated data is shown in the reviews and detail sections.

### Managing favorites
1. The user taps the favorite icon.
2. The UI calls `RestaurantRepository.toggleFavorite`.
3. The repository delegates to `UserService`.
4. `UserService` updates the user document in Firestore.
5. The UI reloads data and reflects the new favorite state.

> **Status:** [PENDING] Add sequence diagrams as images.

---

## Design Patterns

### Layered architecture pattern
A layered architecture was selected because it organizes the solution according to responsibilities rather than implementation details. This makes the system easier to analyze, document, and replicate across different technologies. Since the project includes two mobile clients, the layered approach provides a stable conceptual structure that can be reproduced in both implementations.

**Why it helps:**
- separation of concerns
- lower coupling
- easier maintenance
- portability of design across Flutter and Kotlin

---

### Repository pattern
The repository pattern was chosen to decouple the application logic from the data source implementation. Instead of allowing the UI to communicate directly with Firebase, repositories provide an intermediate abstraction for retrieving, transforming, and organizing data according to the needs of the application. This improves maintainability and makes it easier to replace or extend the backend in the future.

**Why it helps:**
- hides backend complexity
- centralizes data access rules
- makes both apps follow the same data contract

---

### Service pattern
The service pattern was used to encapsulate direct interaction with external infrastructure such as authentication and database services. This keeps infrastructure-specific code isolated from the rest of the application and prevents backend access logic from being scattered throughout the system.

**Why it helps:**
- isolates Firebase operations
- reduces duplication
- improves clarity of responsibilities

---

### Model pattern / domain entities
Shared models were defined to represent the main entities of the system, such as users, restaurants, and reviews. These models provide a common conceptual structure for both mobile applications, allowing the same business information to be represented consistently across platforms.

**Why it helps:**
- consistency between apps
- clearer data contracts
- easier evolution of entities

---

### Component-based UI
The UI is structured through reusable components or screens to improve consistency and reduce duplication. Although each technology has its own implementation mechanism, the architectural principle remains the same: building the interface from modular and reusable presentation units.

**Why it helps:**
- reuse
- consistency
- easier testing and maintenance

---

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

# List of Implemented Features

Below, we classify the app functionalities according to the six required feature types.

## Flutter Features

### a. Functionality that uses at least one sensor in the phone

> **Status:** [PENDING] No phone sensor integration is evidenced in the current Flutter repository.

#### Current situation
- The current Flutter app includes a Google Maps-based restaurant exploration screen.
- However, the repository does not currently include a location package or explicit sensor-based integration such as GPS retrieval, motion, camera, microphone, or light sensor.
- The map currently shows restaurant locations loaded from backend data, but not the device’s current geographic position.

#### Planned extension
- Add geolocation to support current-location-based restaurant exploration.
- Request location permissions and use device coordinates to enable nearby restaurant features.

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

#### Feature 5: Map-based restaurant exploration
**Explanation:**  
The app includes a restaurant map that renders restaurant locations through Google Maps markers and lets the user open restaurant details from the map flow.

**Justification:**  
This improves restaurant discovery by giving users an alternative visual navigation path.

---

### c. Functionality that is context-aware

#### Feature: Authenticated-user-aware personalization
**Explanation:**  
The app adapts some of its content according to the currently authenticated user. For example, favorites are loaded from the logged-in user document, and profile information is shown using the current user session.

**Justification:**  
This is a basic form of context awareness because the app behavior changes depending on **who the current user is**.

> **Note:** This is a valid but still limited form of context awareness.  
> **[PENDING]** Stronger context-aware features such as location, time, or environment-based adaptation are not yet implemented in the current Flutter repository.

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

#### Feature 3: Google Maps integration
**Explanation:**  
The app uses Google Maps to display restaurant locations on a map screen using cloud-backed restaurant coordinate data.

**Justification:**  
This is an external service because the application depends on Google’s mapping infrastructure to provide restaurant exploration through map visualization.

#### Feature 4: External directions launch
**Explanation:**  
The detail screen includes a directions action that opens route guidance in an external maps application through `url_launcher`.

**Justification:**  
This relies on an external mapping and navigation service beyond the app itself.

#### Feature 5: Remote image loading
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
| **Map restaurant loading** | Reads restaurant documents with coordinates and renders them as markers in the map flow. | Connects the map feature to backend restaurant data rather than using a static local list. |

---

## Kotlin Features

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

# Evidence / Screenshots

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
