# 1. Value Proposition

The RestaurantDetailScreen adds value by showing important real-time restaurant information before the user decides where to eat. Instead of choosing blindly or walking to a restaurant without knowing its current state, the user can check availability, menu status, location, and reviews from one screen.

This supports the value proposition of FoodGram because it reduces uncertainty, saves time, and helps students make a more informed restaurant decision.

This feature is also connected to the revenue model because restaurants can benefit from keeping their profiles updated with live information, menu availability, promotions, and relevant details that help attract users.

# 2. Micro-optimization strategies

## 2.1 Kotlin

### RestaurantDetailScreen optimization

The RestaurantDetailScreen was optimized because it displays several types of information at the same time: live availability, menu items, images, location, and reviews.

Before the optimization, opening the restaurant detail view could require repeated remote reads and image loading. This could increase loading time and network usage.

The optimization strategy used in Kotlin includes:

- **FastCache / LRU memory cache:** stores recently loaded restaurant images and menu information.
- **Room persistence:** stores restaurant detail data locally to reduce unnecessary remote reads.
- **Firestore Snapshot Listeners:** updates live data such as availability and dish status without reloading the whole screen.
- **FCM refresh strategy:** refreshes restaurant detail data only when this screen is active.

After the optimization, the screen loads information faster, reduces repeated network calls, and behaves better when the connection is unstable.

## 2.2 Flutter

# 3. New features in app

## 3.1 Kotlin

| ID | Feature | Description | Related Functionality | Sprint |
|----|---------|-------------|----------------------|--------|
| F20 | Live Availability Card | Shows available seats by calculating `numberOfSeats - seatsOccupied`, with a progress bar that changes when the restaurant is near full capacity. | Context-Aware Functionality | S4 |
| F21 | Real-Time Menu Availability | Displays dishes with `In Stock` and `Out of Stock` status so users know what is available before going to the restaurant. | Type 2 Business Question | S4 |
| F22 | Restaurant Detail Data Synchronization | Uses Firestore Snapshot Listeners and FCM refresh strategy to keep restaurant information updated while the detail screen is active. | Eventual Connectivity — Multi-threading | S4 |
| F23 | Restaurant Management View | Owner-side screen where restaurant managers can update live restaurant capacity. | Real-Time Information Feature | S4 |

## 3.2 Flutter

# 4. New views in app

## 4.1 Kotlin
| ID | View | Description | Implemented By |
|----|------|-------------|----------------|
| V04 | Restaurant Management View | Owner-side view that allows restaurant managers to update occupied seats using the Capacity Management Card. These updates are saved to Firestore and reflected in real time for users. | Frank Garcia |

# 5. New Bussines Questions

| ID | Business Question | Type | Rationale | Implemented By |
|----|-------------------|------|-----------|----------------|
| BQ1 | What is the average number of AI-powered meal analyses performed per active user per week, and which nutritional categories appear most frequently in the results? | Type 4 – Benefits from Data | Tracks AI meal analysis usage per user to identify premium tier candidates and justify a subscription model. The most frequent nutritional categories in results enable FoodGram to offer targeted visibility packages to aligned restaurants, creating a monetization channel based on real user behavior. | Sebastian Palma |
| BQ04 | What is the current occupancy level of the restaurant the user is considering before deciding where to eat? | Type 2 – Direct User Experience Improvement | Tracks whether users check live occupancy, available seats, menu stock, reviews, and location before choosing a restaurant. This helps evaluate if real-time restaurant details reduce uncertainty and support more informed decisions. | Frank Garcia |
# 6. List all the functionalities and design details 

## Features 

| ID | Feature | Description | Related Functionality | Sprint |
|----|---------|-------------|----------------------|--------|
| F01 | Real-Time User Location Tracking | Uses the phone's GPS sensor to retrieve the user's current location in real time. It is necessary to calculate distances to restaurants and to support nearby recommendations. | Sensor-Based Functionality | S2 |
| F02 | Category-Based Filtering | Allows users to filter restaurants by categories such as burgers, pizza, or fast food. Users immediately see only the restaurants that match their preferences. | Type 2 Business Question | S2 |
| F03 | Proximity-Based Sorting | Automatically sorts restaurants by distance based on the user's current location, helping users make faster decisions when they are between classes. | Context-Aware Functionality | S2 |
| F04 | Dynamic Restaurant Discovery | Updates restaurant markers and visible options dynamically according to filters and user location, automatically presenting the most relevant restaurants without user effort. | Smart Feature | S2 |
| F05 | Interactive Map View | Integrates Google Maps into the application, allowing users to explore restaurants visually on a live map with markers, geolocation support, and category-based display. | External Services | S2 |
| F06 | Bottom Carousel with Restaurant Details | Synchronizes map interaction with restaurant information such as name, distance, and rating, providing quick access to relevant details without leaving the map view. | User Experience Support Feature | S2 |
| F07 | Profile Management | Allows users to view and update their personal information, such as name, contact details, and nutritional goals, ensuring their profile remains accurate and up to date. | External Services | S2 |
| F08 | AI-Powered Calorie Estimation | Intelligent functionality that uses AI to estimate food calories and nutritional content from photos taken with the camera or selected from the gallery. | Smart Feature | S2 |
| F09 | User Authentication | A complete authentication system that allows secure registration, login, and logout while saving the user's authentication state across sessions. | Login Feature | S2 |
| F10 | Connection with Database | Connects the application to Firebase to ensure data persistence and real-time synchronization, guaranteeing consistency and reliability across the platform. | External Services | S2 |
| F11 | Restaurant Registration | Uses the device's camera during restaurant registration to capture photos of the establishment and menu items, which are stored and linked to the restaurant's profile. | Sensor-Based Functionality | S2 |
| F12 | Notifications | Sends notifications to inform users where their friends are currently having lunch, fostering real-time social interaction and shared dining experiences. | Type 2 Business Question | S2 |
| F13 | Offline Nutritional Goals Update | When the user has no internet connection and tries to update their nutritional goals, the app saves the changes locally and syncs them with the server automatically once the connection is back. | Eventual Connectivity — Local Storage | S3 |
| F14 | Offline Profile Update | When the user edits their profile without a network connection, the changes are saved locally and sent to the server as soon as internet access is available again. | Eventual Connectivity — Local Storage | S3 |
| F15 | Offline AI Nutritional Analysis | When the user takes a food photo without an internet connection, the app saves the request locally. Once the connection is restored, the analysis is processed automatically in the background and the user receives a notification when the result is ready. | Eventual Connectivity — Multi-threading — Local Storage | S3 |
| F16 | Offline Login | When the user opens the app without an internet connection, the app uses previously saved login data to grant access to features that do not require a network connection. | Eventual Connectivity — Local Storage | S3 |
| F17 | Food Image Caching in Meal Cards | Food images from analyzed meals are displayed and temporarily cached during the active app session. Once the app is restarted, the images are cleared from the cache. | Caching | S3 |
| F18 | Offline Restaurant Screen Access | Restaurant feed data (names, menus, ratings, images metadata) is cached locally in SQLite and displayed when there is no internet connection. Once the app restarts, the cached data remains available until it is refreshed or overwritten upon reconnection. | SQLite — Local Storage | S3 |
| F19 | Offline Restaurant/User Creation | Restaurant profiles and user account creation data are stored locally in file-based storage when there is no internet connection. Once synchronization is successful after reconnection, the local files are deleted or marked as synchronized. | File-Based Storage | S3 |

## Business Questions

| ID | Business Question | Type | Rationale | Implemented By | Sprint |
|----|-------------------|------|-----------|----------------|--------|
| BQ01 | Which food categories have the highest demand from users relative to the number of available restaurants? | Type 3 – Features Analysis | Reveals supply-demand gaps by category, allowing FoodGram to prioritize outreach to restaurants in underserved segments and justify category-based positioning fees. | Sebastian Palma | S2 |
| BQ02 | What patterns of time and day of the week indicate when users are most likely to choose a restaurant? | Type 4 – Benefits from Data | Identifies peak decision-making moments to send targeted recommendations and allows restaurants to pay for premium visibility during high-conversion windows. | Sebastian Palma | S3 |
| BQ03 | What is the average number of AI-powered meal analyses performed per active user per week, and which nutritional categories appear most frequently in the results? | Type 4 – Benefits from Data | Tracks AI meal analysis usage per user to identify premium tier candidates and justify a subscription model. The most frequent nutritional categories in results enable FoodGram to offer targeted visibility packages to aligned restaurants, creating a monetization channel based on real user behavior. | Sebastian Palma | S4 |


# 7. Ethics video

