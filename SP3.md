# 1) S2 features

# 2) Eventual connectivity

## Kotlin

managed Connectivity Scenarios
1. Offline-First Restaurant Access (Disconnected State): When the device is offline, the app retrieves restaurant metadata, menu items, and detailed descriptions from a local relational database rather than failing with a network timeout.
1. Persistent Social Feed Browsing: Previously fetched food posts and reviews are stored in the local database, allowing the user to scroll through their feed and view historical content without a cellular or Wi-Fi signal.
1. Resilient Media Rendering: To complement the text-based local database, high-resolution images for menus and banners are served from an LRU-managed disk cache, ensuring a complete visual experience during network outages.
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

1. Updating nutrition goals offline: When the user attempts to update their calorie, protein, carbohydrate, or fat goals from user_screen.dart without an internet connection, the app mitigates the risk of data loss by using relational local storage with SQLite and deferred synchronization once the connection is restored.

2. Updating profile information offline: When the user edits personal information from info_user_screen.dart without an available network connection, the app immediately saves the changes locally and automatically syncs them with Firestore when it detects that the connection has been restored. 

# 3. Functionalities

# 4. Business questions
