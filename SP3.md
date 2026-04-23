# 1) S2 features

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

### App Behavior and Functionality

* When updating nutritional goals or profiles: The UserPresenter checks for network availability before calling UserRepository. If there is no connection, it writes the UserProfile or NutritionGoals object to SQLite and immediately updates the UI with the new values. Upon reconnection, the listener reads all records, sending those that are not synchronizing.

* When opening the app offline: login_screen first checks SharedPreferences for the authentication token. If it exists, it navigates directly to the main screen without calling Fierbase Auth. Features that require a network connection display an informational banner saying "No internet connection," while those that do not remain fully functional.

* When attempting to analyze the calories in an image offline: tracker_user_screen detects the lack of connection before calling NutritionApiService. It displays the message "Your meal will be analyzed when connection is restored" to the user and persists the image to a SQLite table. Upon re-establishing the connection, the analysis is processed via multi-threading without requiring the user to return to the screen, and the food appears in the history.


# 3. Functionalities



# 4. Business questions
