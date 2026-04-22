# 1) S2 features

# 2) Eventual connectivity

## Kotlin

1. Cache-First Detail Loading (Intermittent Connectivity): When a user navigates from the Map to the Restaurant Detail screen, the app manages the risk of network timeout by utilizing an "initial data" injection and an LRU Memory Cache.
1. Offline Social Feed Access (Disconnected State): Users can browse previously loaded food posts and reviews without an active connection by retrieving data from a high-capacity HashMap structure.
1. Persisted Media Rendering: Image resources for menus and restaurant banners are served from a disk-level cache when the network is unavailable, preventing UI "blanks" or broken image icons.

### Design Solutions and Implementation Arguments

* **Restaurant Details: android.util.LruCache<String, MapRestaurant>:**
  * Design Choice: We implement an LruCache to store the last 50 visited MapRestaurant objects, allocating 15% of the available application RAM.
  * Argument: This strategy manages the "Least Recently Used" items to prevent OutOfMemory (OOM) errors. By prioritizing recently viewed restaurants, we ensure that if a user loses connection while toggling between the Map and a specific Detail view, the data is served instantly (0ms latency). This is critical because restaurant details are high-revisit objects but limited in total count compared to posts.
* **Social Feed & Posts: android.util.HashMap<String, Post>:**
  * Design Choice: For the large collection of community posts and reviews, we utilize a HashMap for local state management within the repository.
  * Argument: As our collection of posts grows into the thousands, the HashMap provides constant-time performance (O(1)) for both get and put operations. By setting an appropriate initial capacity and load factor, we avoid the performance degradation seen in linear lists during offline searches or feed scrolling.
* **Image Handling: Picasso/Glide Strategy:**
  * Design Choice: We utilize the automatic defaults of the library (Picasso/Glide) to manage media, specifically the 3-download thread configuration and the disk cache (typically 2% of storage up to 50MB).
  * Argument: Using a library-managed LRU memory cache (15% of RAM) and an OkHttp-based disk cache (min 5MB) ensures that menu item images and restaurant banners persist across app restarts. This manages the "Offline Start" scenario where a user might want to check a menu they saw earlier while at a location with poor reception.

### App Behavior and Functionality

* On Detail Request: The RestaurantDetailViewModel first checks if initialData was passed from the Map (leveraging the existing memory state). If the network is unavailable, the repository attempts to pull the MapRestaurant from the LruCache.
* On Feed Scroll: The social feed populates from the HashMap. If a network call fails, the UI continues to display the persisted collection, and a "Retry" synchronization trigger is queued for when connectivity is restored.
* On Image Load: Picasso/Glide detects the offline state and pulls from the disk cache. If the image is not in the cache and the device is offline, a local placeholder resource is shown, maintaining the aesthetic integrity of the RestaurantDetail.kt layout.

## Flutter

1. Updating nutrition goals offline: When the user attempts to update their calorie, protein, carbohydrate, or fat goals from user_screen.dart without an internet connection, the app mitigates the risk of data loss by using relational local storage with SQLite and deferred synchronization once the connection is restored.

2. Updating profile information offline: When the user edits personal information from info_user_screen.dart without an available network connection, the app immediately saves the changes locally and automatically syncs them with Firestore when it detects that the connection has been restored. 

Translated with [DeepL.com](https://www.deepl.com/?utm_campaign=product&utm_source=web_translator&utm_medium=web&utm_content=copy_free_translation) (free version)

# 3. Functionalities

# 4. Business questions
