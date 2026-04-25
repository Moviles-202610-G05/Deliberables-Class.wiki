


# 1) Multithreading

## Restaurant Creation and Menu Upload via Async/Await

* Design Decision: A Future-based asynchronous execution model using async/await is implemented in Flutter to handle the sequential creation of a restaurant and its associated menu items. The system first executes presenterRestaurant.agregarRestaurante(...), and only if it returns a successful response (true), it proceeds to execute presenterMenu.crearPlatos(menuItems).

* Argument: Using Future with await allows non-blocking execution while preserving a strict order of operations between dependent tasks. This ensures that menu creation only occurs after the restaurant has been successfully registered, preventing inconsistent or orphaned data. The key advantage over synchronous execution is improved responsiveness of the UI thread, since the app remains interactive while network or database operations are processed asynchronously. In other words, when the user creates a restaurant and submits its menu, the system handles both operations in a controlled asynchronous flow, ensuring data integrity without freezing the interface or requiring manual retries.

## Image AI analysis and API call trheading

To prevent UI freezing and Application Not Responding (ANR) errors, we moved all heavy operations off the Main Thread.

* Dispatchers.IO: Both image processing (Base64 encoding) and API calls to OpenRouter are executed within the Dispatchers.IO context.

* Non-Blocking UI: The TrackerViewModel uses withContext(Dispatchers.IO) for data fetching and analysis, ensuring the user can still interact with the app while the background task completes.

* Asynchronous State Updates: Results are posted back to the UI state only after the background work is finished, maintaining a consistent single source of truth.

# 2) Eventual connectivity

## Kotlin

### Managed Connectivity Scenarios

1. Offline-First Restaurant Access (Disconnected State): When the device is offline, the app retrieves restaurant metadata, menu items, and detailed descriptions from a local relational database rather than failing with a network timeout.

2. Persistent Social Feed Browsing: Previously fetched food posts and reviews are stored in the local database, allowing the user to scroll through their feed and view historical content without a cellular or Wi-Fi signal.

3. Resilient Media Rendering: To complement the text-based local database, high-resolution images for menus and banners are served from an LRU-managed disk cache, ensuring a complete visual experience during network outages.

### Design Solutions and Implementation Arguments

* Restaurant Details & Social Feed: Local Relational Database (SQLite/Room)

  * Design Choice: We replace volatile memory structures with a persistent Relational Database. This local storage acts as a middleware cache for MapRestaurant, MenuItem, and Post entities.

  * Argument: While an LruCache or HashMap provides speed, they are wiped when the application process is killed. By using a relational database, we ensure Permanent Eventual Connectivity. A relational structure allows us to maintain complex data integrity (e.g., linking MenuItems to a specific RestaurantID) which is difficult to manage in a simple HashMap. This ensures that even after a phone restart, the user can access the details of restaurants they have previously interacted with.

* Memory Optimization: android.util.LruCache<K, V>

  * Design Choice: We maintain an LruCache layer (allocating 15% of RAM) as a "Fast-Cache" sitting above the local database.

  * Argument: Accessing a database on disk is slower than RAM. We use the LRU Cache to store the most active objects currently being viewed in the RestaurantDetailViewModel. This prevents "Least Recently Used" items from clogging memory while providing the $0ms$ latency required for high-performance UI transitions, only hitting the relational database when the memory cache misses.

* Image Handling: Picasso with OkHttp Disk Persistence

  * Design Choice: We utilize Picasso integrated with an OkHttp client configured with a dedicated disk cache (2% of storage, up to 50MB).

  * Argument: Image data is too large for a relational database. By using a standalone library with a disk cache, we manage eventual connectivity for media. Picasso’s internal LRU memory cache (15% of RAM) handles immediate scroll performance, while the disk cache manages the "Offline Start" scenario, ensuring that menu images persist even if the network is unavailable during the initial app launch.

### App Behavior and Functionality

* On Detail Request: The RestaurantDetailViewModel executes a "Double-Check" logic: it first attempts to populate from the LruCache. If empty, it queries the Local Relational Database. Simultaneously, it attempts a background Firebase fetch to update the local database, ensuring the user sees old data immediately rather than a loading spinner.

* On Feed Scroll: The social feed is loaded directly from the local database's Post table. If a network connection is detected, the app performs a delta-sync, downloading only new posts and inserting them into the relational structure, keeping the local state eventually consistent with Firestore.

* On Image Load: Picasso detects the offline state and resolves the image URI from the disk cache. If the image was never downloaded, a local placeholder is rendered to maintain the layout integrity of the RestaurantDetail.kt view.

## Flutter

### Managed Connectivity Scenarios

1. Updating nutrition goals offline: When the user attempts to update their calorie, protein, carbohydrate, or fat goals from user_screen.dart without an internet connection, the app mitigates the risk of data loss by using relational local storage with SQLite and deferred synchronization once the connection is restored.

2. Updating profile information offline: When the user edits personal information from info_user_screen.dart without an available network connection, the app immediately saves the changes locally and automatically syncs them with Firestore when it detects that the connection has been restored. 

3. Offline AI Nutritional Analysis: When a user captures or selects a food photo from tracker_user_screen.dart and there is no connection available to call the OpenRouter API, the app queues the pending request in local storage and automatically processes the analysis as soon as connectivity is restored, without losing the image or the user's attempt.

4. Offline Login: When a user opens the app without an internet connection, the app verifies the authentication token and basic user data previously stored in SharedPreferences, granting access to features that do not require a network connection.

5. Offline restaurant feed access: When the user wants to view the restaurant feed without an internet connection, the app mitigates the risk of service interruption by using relational local storage with SQLite to cache previously loaded restaurant data (such as names, menus, ratings, and images metadata), allowing the feed to remain accessible offline and automatically synchronizing fresh content once the connection is restored.

6. Offline restaurant or user creation: When the user attempts to create a new restaurant profile or user account without an internet connection, the app mitigates the risk of data loss by storing the submitted information locally in device files using file-based storage, preserving the pending registration data offline and automatically synchronizing it with the server once the connection is restored.

### Design Solutions and Implementation Arguments
 
* Nutritional Goals and User Profile via SQLite

  * Design Decision: A local relational database using SQLite is implemented to store both nutritional goals and profile information as records pending synchronization. These include an additional change (is_synchronized) to identify which records have already been sent to Firestore.

  * Argument: A relational database allows you to store the complete structure of an object, query specific fields, and manage multiple records pending synchronization in an organized manner. The key advantage over simply retrying the Firestore call is that SQLite survives app closure. In other words, if the user updates their profile, closes the app, and reopens it days later without having had an internet connection, the changes remain pending and are synchronized as soon as a network connection is available, without the user having to repeat the action.

* User Session with SharedPreferences

  * Design Decision: Upon successful first login, the user ID, authentication token, and basic data are persisted in SharedPreferences as key-value pairs of type <String, String>. This allows the app to be opened offline at any time to verify the existence of the local token without having to call Firestore.

  * Argument: Using a relational database to store a single key-value pair adds unnecessary complexity to setup and access. The main advantage, compared to not storing anything, is persistence after the application restarts. In other words, if the user previously logged in and reopens the application days later without an internet connection, the local token is still there, the application recognizes the session, and the user is taken directly to the home screen without getting stuck on the login page or having to wait for a Firebase call to complete.

* AI-powered Nutritional Analysis with a Pending Queue in SQLite

  * Design Decision: When a user attempts to analyze an image offline, the app serializes the image in base64 along with a timestamp and a pending status in a dedicated SQLite table. A listener monitors the network status; upon detecting a connection, it automatically processes the pending queue by calling the API and saving the result to Firestore as if the analysis had occurred in real time.

  * Argument:  The Cache Manager is designed to cache resources downloaded from the network, not to queue write operations that haven't yet been performed. SQLite's main advantage over simply displaying an error and asking the user to try again is that it preserves the complete state of a pending operation even after restarting the application. In other words, if the user scans a meal, loses the connection, closes the application, and reopens it hours later, the image and its metadata are still in the local table exactly as they were, and the scan is automatically completed the moment a connection is detected, without the user having to do anything or repeat the process.


* Restaurant screen via SQLite

  *Design Decision: A local relational database using SQLite is implemented to cache restaurant feed data, including restaurant names, categories, ratings, menus, and image references. Cached records include an additional flag is_updated to identify which content requires refreshing once connectivity is restored.

  *Argument: A relational database allows structured storage of multiple restaurant records, efficient querying, filtering, and organized offline access. The key advantage over depending entirely on live API calls is that SQLite survives app closure. In other words, if the user opens the restaurant feed, closes the app, and later reopens it without an internet connection, the previously loaded feed remains available and can be refreshed automatically as soon as a network connection is available, without the user having to reload the content manually.

*Restaurant or User Creation via File Storage

  *Design Decision: Local file-based storage is implemented to save pending restaurant registrations and user account creation requests when the device is offline. Each pending submission is stored as a structured file containing the entered data and a synchronization status field is_synchronized.

  *Argument: File storage is suitable for preserving complete form submissions as independent objects without requiring a relational structure. The key advantage over only retrying the remote request is that local files survive app closure and device restarts. In other words, if the user creates a restaurant profile or registers a new account, closes the app, and reopens it later without internet access, the submitted data remains safely stored and is synchronized automatically once a network connection becomes available, without the user having to repeat the registration process.

### App Behavior and Functionality

* When updating nutritional goals or profiles: The UserPresenter checks for network availability before calling UserRepository. If there is no connection, it writes the UserProfile or NutritionGoals object to SQLite and immediately updates the UI with the new values. Upon reconnection, the listener reads all records, sending those that are not synchronizing.

* When opening the app offline: login_screen first checks SharedPreferences for the authentication token. If it exists, it navigates directly to the main screen without calling Fierbase Auth. Features that require a network connection display an informational banner saying "No internet connection," while those that do not remain fully functional.

* When attempting to analyze the calories in an image offline: tracker_user_screen detects the lack of connection before calling NutritionApiService. It displays the message "Your meal will be analyzed when connection is restored" to the user and persists the image to a SQLite table. Upon re-establishing the connection, the analysis is processed via multi-threading without requiring the user to return to the screen, and the food appears in the history.

*When viewing the restaurant feed offline: The RestaurantPresenter checks for network availability before calling RestaurantRepository. If there is no connection, it retrieves the previously cached restaurant feed data from SQLite and immediately updates the UI with the available restaurants. Upon reconnection, the listener requests fresh data from the remote source, updates the local cache, and refreshes the UI with the latest restaurant information.

*When creating a restaurant or user offline: The RegistrationPresenter checks for network availability before calling RegistrationRepository. If there is no connection, it writes the RestaurantProfile or UserAccount object to local file storage and immediately updates the UI with a pending confirmation state. Upon reconnection, the listener reads all pending files, sending those that are not synchronized, and updates the UI once the creation process has been successfully completed.

# 3. Functionalities

| ID | Feature | Description | Related Functionality |
|----|---------|-------------|----------------------|
| F01 | Real-Time User Location Tracking | Uses the phone's GPS sensor to retrieve the user's current location in real time. It is necessary to calculate distances to restaurants and to support nearby recommendations. | S2 Feature — Sensor-Based Functionality |
| F02 | Category-Based Filtering | Allows users to filter restaurants by categories such as burgers, pizza, or fast food. Users immediately see only the restaurants that match their preferences. | S2 Feature — Type 2 Business Question |
| F03 | Proximity-Based Sorting | Automatically sorts restaurants by distance based on the user's current location, helping users make faster decisions when they are between classes. | S2 Feature — Context-Aware Functionality |
| F04 | Dynamic Restaurant Discovery | Updates restaurant markers and visible options dynamically according to filters and user location, automatically presenting the most relevant restaurants without user effort. | S2 Feature — Smart Feature |
| F05 | Interactive Map View | Integrates Google Maps into the application, allowing users to explore restaurants visually on a live map with markers, geolocation support, and category-based display. | S2 Feature — External Services |
| F06 | Bottom Carousel with Restaurant Details | Synchronizes map interaction with restaurant information such as name, distance, and rating, providing quick access to relevant details without leaving the map view. | S2 Feature — User Experience Support Feature |
| F07 | Profile Management | Allows users to view and update their personal information, such as name, contact details, and nutritional goals, ensuring their profile remains accurate and up to date. | S2 Feature — External Services |
| F08 | AI-Powered Calorie Estimation | Intelligent functionality that uses AI to estimate food calories and nutritional content from photos taken with the camera or selected from the gallery. | S2 Feature — Smart Feature |
| F09 | User Authentication | A complete authentication system that allows secure registration, login, and logout while saving the user's authentication state across sessions. | S2 Feature — Login Feature |
| F10 | Connection with Database | Connects the application to Firebase to ensure data persistence and real-time synchronization, guaranteeing consistency and reliability across the platform. | S2 Feature — External Services |
| F11 | Restaurant Registration | Uses the device's camera during restaurant registration to capture photos of the establishment and menu items, which are stored and linked to the restaurant's profile. | S2 Feature — Sensor-Based Functionality |
| F12 | Notifications | Sends notifications to inform users where their friends are currently having lunch, fostering real-time social interaction and shared dining experiences. | S2 Feature — Type 2 Business Question |
| F13 | Offline Nutritional Goals Update | When the user has no internet connection and tries to update their nutritional goals, the app saves the changes locally and syncs them with the server automatically once the connection is back. | Eventual Connectivity — Local Storage |
| F14 | Offline Profile Update | When the user edits their profile without a network connection, the changes are saved locally and sent to the server as soon as internet access is available again. | Eventual Connectivity — Local Storage |
| F15 | Offline AI Nutritional Analysis | When the user takes a food photo without an internet connection, the app saves the request locally. Once the connection is restored, the analysis is processed automatically in the background and the user receives a notification when the result is ready. | Eventual Connectivity — Multi-threading — Local Storage |
| F16 | Offline Login | When the user opens the app without an internet connection, the app uses previously saved login data to grant access to features that do not require a network connection. | Eventual Connectivity — Local Storage |
| F17 | Food Image Caching in Meal Cards | Food images from analyzed meals are displayed and temporarily cached during the active app session. Once the app is restarted, the images are cleared from the cache. | Caching |
| F18 |Offline Restaurant screen Access | Restaurant feed data (names, menus, ratings, images metadata) is cached locally in SQLite and displayed when there is no internet connection. Once the app restarts, the cached data remains available until it is refreshed or overwritten upon reconnection. | SQLite — Local Storage|
| F19 | Offline Restaurant/User Creation | Restaurant profiles and user account creation data are stored locally in file-based storage when there is no internet connection. Once synchronization is successful after reconnection, the local files are deleted or marked as synchronized. | File-Based Storage |

# 4. Business questions

| ID | Business Question | Type | Rationale | Implemented By |
|----|-------------------|------|-----------|----------------|
| BQ1 | What patterns of time and day of the week indicate when users are most likely to choose a restaurant? | Type 4 – Benefits from Data | Identifies the best moments to send recommendation notifications and allows restaurants to pay for visibility during peak decision-making hours | Sebastian Palma |
| BQ2 | What percentage of sessions experience an application crash, and on which screen does this occur most frequently?| Type 1 – App’s Telemetry | This will allow us to measure application stability and identify the most problematic parts of the product in order to prioritize solutions that directly improve the user experience. | Miguel Castillo |
| BQ3 | What is the similarity between user preferences on food and the labels of the food that it scan throug AI? | Type 4 – Benefits from Data | Identififes if user eating habits are following the user described preferences at the login stage. This is very useful as preferences of people change and we might advertise better deals | Juan Ardila |
| BQ4 | Which restaurant categories are selected most often by users? | Type 4 – Benefits from Data | This shows the most popular food types and helps prioritize categories in the app and promotions. | Angel Restrepo |

# 5. Ethics component

https://youtu.be/cOSU8-oDmpQ