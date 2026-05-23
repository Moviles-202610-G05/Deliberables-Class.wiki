# 1. Value Proposition

FoodGram solves an everyday problem for university students by combining restaurant discovery, real-time table availability, nearby restaurant navigation, AI-powered meal analysis, personalized nutrition goal tracking, a social feed of posts and reviews, and an offline dish-saving system into a single application. The platform is designed to simplify food-related decisions while creating a more social and personalized dining experience on campus.

All students have access to restaurant discovery features, including personalized restaurant recommendations that make choosing what to eat easier. Users can also check real-time seating availability at different restaurants, helping them avoid wasting time searching for a place to eat. Social notifications inform users where their friends are eating, allowing them to join others and create a more connected dining experience. In addition, students can browse posts and reviews shared by other users to evaluate the quality of both the food and the restaurant service before visiting.FoodGram also includes a map section where users can discover nearby restaurants and receive directions to reach them easily. Free accounts provide one basic AI-powered meal analysis per day, enabling students to monitor their eating habits and track personal nutrition goals. Restaurants benefit from dedicated business profiles where they can upload menus, showcase dishes, and promote their establishments directly to students.

Every interaction within the platform contributes to a continuously growing behavioral dataset stored in Firestore. This dataset records what students eat, which restaurants they interact with, when they make dining decisions, and which dishes they save. By analyzing this information, FoodGram can identify underrepresented food categories on campus, detect peak restaurant demand periods, and measure how strongly users rely on AI nutrition insights when making food choices. This dataset forms the foundation of FoodGram’s revenue model. A premium subscription unlocks unlimited AI meal analyses and detailed nutritional history, targeting health conscious students who value continuous progress tracking. Restaurants can pay for promoted placement at the top of the recommendation feed, supported by transparent click and interaction analytics that demonstrate the effectiveness of premium visibility. Additionally, aggregated demand trends generated from saved dishes and interaction timestamps are offered as premium analytics services to restaurant partners that otherwise lack access to campus specific behavioral insights.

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

### Restaurant Feed — Lazy Rendering (Sebastian Palma)

#### Scenario Definition

The following sequence of user actions was used to evaluate the performance 
of the restaurant feed screen:

1. Navigate to the Search screen
2. Wait for the restaurant list to fully load
3. Scroll slowly down through the full list
4. Scroll back up to the top

#### Performance Analysis — Before Optimization

##### GPU Rendering

The frame timeline was recorded across three moments of the scenario. The first capture shows the screen loading, where two prominent jank frames (orange bars) are visible as Flutter constructs the entire restaurant list at once, reaching spikes above 27ms against the 16ms budget required to maintain 60 FPS, with an average of 62 FPS that masks the initial cost. The second capture shows the scroll downward, where jank frames appear repeatedly and consistently throughout the motion, dropping the average to 58 FPS, confirming that the rendering thread is under continuous pressure as Flutter attempts to manage all card widgets simultaneously during scroll. The third capture shows the scroll upward, where jank frames persist at a similar frequency, maintaining 60 FPS average but with visible spikes that indicate the widget tree is still performing unnecessary work even when revisiting already-seen content.

<img width="1119" height="140" alt="image" src="https://github.com/user-attachments/assets/e59e9ee9-83fa-48c7-b495-a0f7976771c4" />

<img width="1119" height="140" alt="image" src="https://github.com/user-attachments/assets/1329c5e1-ddd4-488a-81aa-cb6458dd0ebd" />

<img width="1119" height="140" alt="image" src="https://github.com/user-attachments/assets/05431a04-c284-4174-b5ef-76ecfb27a2dc" />

##### Overdrawing

The overdraw analysis shows the screen rendering primarily at level 1 (blue), meaning each pixel is drawn approximately once across most of the interface. The slight purple tint visible in certain areas such as the category filter row and the restaurant cards indicates isolated level 2 overdraw, caused by layered decorations like background colors stacked on top of the scaffold. However, overdraw is not the primary source of the performance issue in this screen. The rendering cost is concentrated in widget construction rather than pixel painting.

<img width="572" height="1286" alt="image" src="https://github.com/user-attachments/assets/0f2f1363-e665-4537-81aa-f846de060ae1" />

##### Memory Management

The memory chart shows the heap growing steadily from the moment the restaurant list loads, with several Garbage Collection events triggered shortly after (pink triangles), indicating that the allocation rate was high enough to prompt the runtime to reclaim memory. The blue dots represent memory allocation events that cluster at the start of the scenario, consistent with Flutter instantiating all restaurant card widgets at once. The orange segments show the Dart heap growing and stabilizing at an elevated level throughout the scroll, rather than staying flat, which confirms that objects are being created and held in memory for widgets that are not yet visible on screen. In an optimized implementation, the heap should remain flat during scroll as only the visible cards are constructed and the rest are discarded.

<img width="1328" height="184" alt="image" src="https://github.com/user-attachments/assets/541f60e4-5c2c-4a19-8a76-02e32d2f1e07" />

##### Threading

The CPU flame chart recorded a total duration of 654.6ms with 381 samples at a 582Hz sampling rate, showing the UI thread under sustained load throughout the scenario. The dominant call stacks are RendererBinding.drawFrame, BuildOwner.buildScope, and PaintingContext.repaintComposited, which together indicate that Flutter is spending most of its time laying out and painting widgets on every frame. The presence of StatefulElement.performRebuild and Element.rebuild deep in the call tree confirms that the widget tree is being fully reconstructed during scroll rather than reusing existing elements. The ImageLoad entries visible mid-chart suggest that image decoding is also competing for UI thread time, adding to the frame budget pressure during scroll.

<img width="1117" height="559" alt="image" src="https://github.com/user-attachments/assets/3ec4dfdd-a743-46fd-a11b-5b1613221f6f" />

#### Problem Identification

The restaurant list is built using ListView.builder with shrinkWrap: true and NeverScrollableScrollPhysics() inside a SliverToBoxAdapter. While ListView.builder is designed to build items lazily, setting shrinkWrap: true forces Flutter to compute the full height of the list upfront. This completely defeats lazy rendering, meaning every RestaurantCard in the list is constructed and laid out simultaneously, regardless of whether it is visible on screen. With 20 to 30 restaurant cards, each containing images, text, badges, and nested widgets, this represents a significant and unnecessary amount of work on every frame.

<img width="886" height="898" alt="image" src="https://github.com/user-attachments/assets/a3461792-ed05-43c7-96ca-e79a8eee94d5" />

#### Optimization Applied

The fix consists of splitting the single `SliverToBoxAdapter` into two separate slivers within the existing `CustomScrollView`. The static content (the recommended section and spacing) remains in a `SliverToBoxAdapter`, while the restaurant list is moved into a `SliverList` with a `SliverChildBuilderDelegate`. This restores true lazy rendering, meaning Flutter now builds only the cards visible in the viewport on demand, discarding them when they scroll out of view and reconstructing them only when needed.

<img width="886" height="898" alt="image" src="https://github.com/user-attachments/assets/b29cf275-6160-47a7-ad70-325e398d5e04" />

#### Performance Results

##### GPU Rendering

The frame timeline shows a significant reduction in jank across all three moments of the scenario. The initial load still presents some jank frames as the first visible cards are constructed, averaging 57 FPS. However, the scroll downward and scroll upward captures show a completely clean timeline with no orange frames and a stable 59 FPS average, confirming that the rendering thread is no longer under pressure during scroll now that only the visible cards are being built on each frame.

<img width="1119" height="140" alt="image" src="https://github.com/user-attachments/assets/30984aeb-9c3b-4e37-9ede-3a2f1fb12dea" />

<img width="1119" height="140" alt="image" src="https://github.com/user-attachments/assets/f0490879-4ae8-4d76-aa5e-bc432c8bed69" />

<img width="1119" height="140" alt="image" src="https://github.com/user-attachments/assets/f79cdbbf-8b76-48a5-b1bf-c2975360e478" />

##### Overdrawing

The overdraw level remains at level 1 (blue), consistent with the before results. This confirms that overdraw was never the source of the performance issue and that the optimization did not introduce any additional pixel painting cost.

<img width="572" height="1286" alt="image" src="https://github.com/user-attachments/assets/f35c35f3-b5e0-4dfd-8225-903d4a586574" />

##### Memory Management

The heap profile shows a noticeably flatter line throughout the scenario compared to the before results. Memory allocations are concentrated at the initial load and remain stable during scroll, as Flutter is now only instantiating the cards currently visible on screen. The Garbage Collection events are still present but less frequent, indicating a lower allocation rate overall.

<img width="1328" height="184" alt="image" src="https://github.com/user-attachments/assets/bbcd2d55-efed-4738-99d5-0dca0c750cd3" />

##### Threading

The CPU flame chart recorded 173 samples compared to 381 before the optimization, with the sampling rate dropping from 582Hz to 197Hz across a similar duration. This represents a reduction of more than 50 percent in CPU activity during the scenario. The call tree no longer shows deep chains of StatefulElement.performRebuild entries during scroll, confirming that the widget tree is no longer performing full list reconstructions on 
every frame.

<img width="1117" height="559" alt="image" src="https://github.com/user-attachments/assets/52533162-9c53-439b-ad64-9743c95f459c" />


### Creating the menu (Miguel Castillo)

#### Scenario Definition

The following sequence of user actions was used to evaluate the performance 
of the restaurant feed screen:

1. Select the option to create a new restaurant and fill in the restaurant’s basic information.
2. Press the button to add a menu.
3. On the “Add Menu” screen, press the button to add a new plate.
4. Slect a photo of the plate and wait while the information is filled in automatically.
5. Then, add the plate to the menu.
6. View the plate in the menu list.

#### Performance Analysis — Before Optimization

##### GPU Rendering

Image 1 captures the moment the user navigates to the "Add Menu" screen showing a localized cluster of jank spikes around frames 933–935, likely triggered by the initial screen transition and widget tree construction, after which rendering stabilizes significantly. image 2 is notably the most problematic, showing sustained and consecutive jank frames from approximately frames 507 through 522, which is the most visually intensive step slectong a photo of the plate and waiting for the automatic information fill. Finally, Image 3 begins with a heavy burst of red frames before transitioning into a much smoother rendering pattern, indicating that the initial load of the menu list screen with the newly added plate triggers expensive layout and image rendering operations, but once the list is fully built and cached, performance recovers and the app approaches its 120 FPS target comfortably.


Image 1
<img width="1568" height="167" alt="image" src="https://github.com/user-attachments/assets/dc5607f3-5998-4dc0-8f60-16b71bee763c" />
Image 2
<img width="1176" height="230" alt="image" src="https://github.com/user-attachments/assets/c1a4eec0-8714-4717-ba11-96fe8cbb8322" />
Image 3
<img width="1603" height="190" alt="image" src="https://github.com/user-attachments/assets/511659fa-17b0-43c7-9e3e-4b67d2d5f91c" />





##### Overdrawing

The overdraw analysis reveals that the interface is mostly rendered at level 1 (blue), indicating that pixels are generally painted only once throughout the screen. This suggests that excessive pixel redrawing is not a significant issue in this case. Instead, the main performance bottleneck is related to the creation and rebuilding of widgets, which contributes more to the rendering overhead than the painting process itself in the diferent screens.

<img width="572" height="1286" alt="Screenshot_20260522-180947 foodgram" src="https://github.com/user-attachments/assets/d6289be7-0fbd-4b9a-936f-8b0d6e03b8fa" />

<img width="572" height="1286" alt="Screenshot_20260522-181526 foodgram" src="https://github.com/user-attachments/assets/fad59a43-ac9c-4429-b65c-2d0da112eada" />

##### Memory Management

The memory chart captured during the restaurant menu creation flow reveals two distinct Garbage Collection events, represented by the blue triangles, that align precisely with the two most computationally demanding moments of the process. The first GC event occurs immediately after the AI powered auto fill completes all the plate's fields, which is consistent with the expectation that the AI inference pipeline including image processing, model inference, and field population allocates a significant amount of short-lived objects in memory that the runtime must reclaim once the operation finishes. The second GC event is triggered at the moment the plate is added to the menu, suggesting that the persistence operation, state update, and possible UI rebuild involved in committing the new plate entry also generate enough memory pressure to force another garbage collection cycle. Notably, the blue area representing heap usage remains very low and stable throughout the entire flow, staying well below the orange dashed threshold line, which indicates that while the app does generate allocation bursts at key moments, it does not retain large amounts of memory and recovers cleanly after each GC event, a healthy memory behavior overall. Though the frequency and timing of GC events correlate directly with the jank spikes observed in the frame rendering charts for the same steps.

<img width="1632" height="224" alt="image" src="https://github.com/user-attachments/assets/cc5e32b1-f630-410a-a18f-a9529ea4bfd4" />


##### Threading

The CPU Flame Chart for the restaurant menu creation flow of execution shows that most processing time is spent in Flutter’s UI rendering pipeline, especially during frame drawing _drawFrame and related SchedulerBinding calls. A large portion of CPU usage comes from BuildOwner.buildScope and _flushDirtyElements, indicating frequent and heavy widget rebuilds triggered by the AI auto-fill updating multiple form fields at once. The chart also shows animated widgets, such as ListenableBuilder and CircularProgressIndicator contributing to continuous rebuild pressure. On the rendering side, functions like PipelineOwner.flushPaint and repaintCompositedChild suggest significant repainting of UI layers caused by those updates. Overall, the performance issue is mainly due to excessive widget rebuilding and repeated repaints, while the gaps in execution likely correspond to waiting periods such as network or AI processing.

<img width="1832" height="932" alt="image" src="https://github.com/user-attachments/assets/4725f2e5-e94e-450f-995f-9a02ba477b3a" />



#### Problem Identification

The Add Menu screen have a critical rendering anti-pattern, the menu item list is built using a spread operator (...menuItems.map(...)) directly inside a Column, which is itself wrapped inside a SliverToBoxAdapter. Unlike ListView.builder, a Column has absolutely no concept of viewport visibility or lazy instantiation it unconditionally constructs, lays out, and paints every single child widget in the list on every setState call, regardless of whether the item is visible on screen. This becomes especially destructive in this flow because setState is triggered aggressively, once when the AI auto-fill completes, once when the image is selected, once when the category dropdown changes, and once when the stock toggle is flipped meaning the entire item list is fully rebuilt multiple times during a single plate creation session. Additionally, the parent screen calls presenterMenu.darMenu() inside didChangeDependencies(), which fires on every dependency change causing redundant network fetches and additional setState calls that force yet another full rebuild of the Column and all its children. With each menu card containing a NetworkImage, nested Column widgets, and an IconButton, the cumulative layout and paint cost grows linearly with the number of dishes in the menu, directly producing the sustained jank bursts and deep repaint chains captured in both the frame rendering charts and the CPU Flame Chart.

<img width="621" height="469" alt="image" src="https://github.com/user-attachments/assets/953f7af6-39d5-413c-8141-d4b9091ba5da" />

<img width="281" height="112" alt="image" src="https://github.com/user-attachments/assets/3e1c200d-5088-468e-b8df-13ac63b4e120" />

<img width="842" height="446" alt="image" src="https://github.com/user-attachments/assets/a9f49be1-ae39-4db9-98cc-7c2e7bec6998" />



#### Optimization Applied

The optimizations applied to both screens targeted four specific sources of unnecessary rebuild and repaint work identified in the CPU Flame Chart and frame rendering charts. The most impactful change was extracting the entire form into a dedicated StatelessWidget called _FormContent, so that toggling _isLoading no longer tears down and recreates the full form subtree Flutter now swaps only the loading indicator node while leaving the form element tree intact. The second optimization removed didChangeDependencies as a fetch trigger, replacing it with a single presenterMenu.darMenu() call inside initState, eliminating the redundant network requests and cascading setState calls that were forcing full list rebuilds on every theme or locale change. The third optimization extracted _MenuItemCard as a dedicated StatelessWidget wrapped in a RepaintBoundary, so that adding a new dish to the list only repaints the new card's layer, rather than invalidating and repainting every existing card in the Column. Finally, the redundant setState wrapping a presenter call in _addDishToMenu was removed, preventing a full widget rebuild from being triggered before any local state had actually changed.

<img width="646" height="280" alt="image" src="https://github.com/user-attachments/assets/ccc689ba-c267-4022-8ceb-e6a2eed13b1d" />
<img width="450" height="144" alt="image" src="https://github.com/user-attachments/assets/cfc992a6-b8e0-43ac-a3e3-a6a657f74165" />
<img width="430" height="124" alt="image" src="https://github.com/user-attachments/assets/26b8f92c-b4c4-421d-8740-a6ef7b5c7e25" />



#### Performance Results

##### GPU Rendering

The frame timeline shows a significant reduction in jank across all three moments of the scenario. The initial load still presents some jank frames as the view is being constructed, averaging 57 FPS. Also, taking the photo and auto-completion of the dish have improved drastically, still averaging 57 FPS and showing only one spike of jank. Ading and showing the menu in the menu view has also improved, before it had several orange spikes representing slow frames, and now it only has three spikes with an average of 57 FPS.

<img width="1857" height="151" alt="image" src="https://github.com/user-attachments/assets/4d7d6204-c817-4515-99b6-443deecb0dbb" />

<img width="1847" height="146" alt="image" src="https://github.com/user-attachments/assets/18b86eda-ec32-4da9-adb1-46a035c405f7" />

<img width="1841" height="152" alt="image" src="https://github.com/user-attachments/assets/3cd0558d-6ec5-4942-a6fc-f956690c51fc" />



##### Overdrawing

The overdraw level remains at level 1 (blue), consistent with the before results. This confirms that overdraw was never the source of the performance issue and that the optimization did not introduce any additional pixel painting cost.
<img width="572" height="1286" alt="Screenshot_20260522-181547 foodgram" src="https://github.com/user-attachments/assets/ab5c9c6a-6aa8-4caf-b36a-837337eb20cf" />
<img width="572" height="1286" alt="Screenshot_20260522-213001 foodgram" src="https://github.com/user-attachments/assets/f42c022c-5ad7-4894-bbb3-21e813830d62" />


##### Mem

Memory Management

The heap profile shows no improvement or degradation. As we talked about before, the pattern visible in the graph is not concerning, showing only minor issues in memory management. The only noticeable events are the garbage collections (GC), but these are not a major problem, as they do not happen frequently, occuring only when switching views.

<img width="1845" height="198" alt="image" src="https://github.com/user-attachments/assets/c20f61a2-d32d-42aa-bd7d-85ebf7aef9d5" />

##### Threading

The original chart was dominated by a large, continuous BuildOwner.buildScope block spanning almost the entire capture, with deep call stacks. This indicates that the entire form subtree and loading indicator were being repeatedly rebuilt on every state change. In the optimized chart, the same pipeline is still present, but the BuildOwner.buildScope block is now confined to a much narrower section on the right side, showing that widget rebuilds are significantly less frequent and more localized to only the parts of the UI that actually changed. The _CircularProgressIndicator rebuild chain still appears, but it is limited to a single bounded execution rather than recurring throughout the entire timeline. The left side of the new chart is now mainly composed of PipelineOwner.flushPaint and compositing operations, which is expected and indicates healthy rendering behavior. This confirms that splitting _FormContent into a stateless widget and removing the redundant setState call successfully reduced unnecessary rebuild propagation across the widget tree.

<img width="1845" height="976" alt="image" src="https://github.com/user-attachments/assets/256fb69b-15c2-452f-9408-b8d32e9fd2df" />

# 3. New features in app

## 3.1 Kotlin

| ID | Feature | Description | Related Functionality | Sprint |
|----|---------|-------------|----------------------|--------|
| F20 | Live Availability Card | Shows available seats by calculating `numberOfSeats - seatsOccupied`, with a progress bar that changes when the restaurant is near full capacity. | Context-Aware Functionality | S4 |
| F21 | Real-Time Menu Availability | Displays dishes with `In Stock` and `Out of Stock` status so users know what is available before going to the restaurant. | Type 2 Business Question | S4 |
| F22 | Restaurant Detail Data Synchronization | Uses Firestore Snapshot Listeners and FCM refresh strategy to keep restaurant information updated while the detail screen is active. | Eventual Connectivity — Multi-threading | S4 |
| F23 | Restaurant Management View | Owner-side screen where restaurant managers can update live restaurant capacity. | Real-Time Information Feature | S4 |
| F24 | Favorites / Saved Restaurants | Lets users save restaurants to a personal list and access them later quickly. | User Experience Support Feature | S4 |
| F25 | Review and Rating System | Enables users to rate restaurants and leave comments after visiting. | Social Feature | S4 |


## 3.2 Flutter

### 3.2 Flutter

| ID | Feature | Description | Related Functionality | Sprint |
|----|---------|-------------|----------------------|--------|
| F24 | Saved Restaurants and Meals | Allows users to save restaurants and dishes directly from the restaurant detail screen. Saved items are stored locally in SQLite and synchronized with Firestore when connectivity is available. The Saved screen displays both tabs in real time, and tapping any saved item navigates to the corresponding restaurant detail. | Local Storage — Caching — Eventual Connectivity | S4 |
| F25 | Posts Feed | Allows users to view posts from other users within the app.The post can include text, images, or other media. | Local Storage — Caching — Eventual Connectivity | S4 |
| F25 | User post| Allows users to create and publish a post within the app. The post can include text, images, or other media, and becomes visible to other users in the feed once published. | multi-threading | S4 |

# 4. New views in app

## 4.1 Kotlin
| ID | View | Description | Implemented By |
|----|------|-------------|----------------|
| V01 | Restaurant Management View | Owner-side view that allows restaurant managers to update occupied seats using the Capacity Management Card. These updates are saved to Firestore and reflected in real time for users. | Frank Garcia |
| V02 | Favorites View | Displays all saved restaurants in one place for fast access. | Angel Restrepo |
| V03 | Reviews View | Shows user ratings, comments, and photo reviews for each restaurant. | Angel Restrepo |

## 4.2 Flutter 

| ID | View | Description | Implemented By | Photo |
|----|------|-------------|----------------|-------|
| V02 | Saved View | Displays the restaurants and meals saved by the user, organized in two tabs. The Restaurants tab shows saved restaurant cards with name, rating, category, and distance. The Meals tab shows saved dish cards with name, restaurant, rating, and price. Tapping any card navigates directly to the corresponding restaurant detail screen. | Sebastian Palma | <img width="500" src="https://github.com/user-attachments/assets/c5935213-468b-4a76-ab8c-53f4e801dde1" /> <img width="500" src="https://github.com/user-attachments/assets/232d3da2-d0df-4d2f-ae17-0994b72eb7ba" /> |
| V03 | Posts feed View | Displays the posts created by users within the app, organized in a scrollable feed. Each post includes content such as text, images, or media, along with basic interaction details like author information and engagement. | Miguel Castillo | <img width="500" alt="Screenshot_20260522-223126 foodgram" src="https://github.com/user-attachments/assets/c5100bff-4254-4acc-847c-d81a24852dcd" />|
| V04 | add post View |Displays a post creation view containing a form where users can compose and publish content. The form includes input fields for text, options to attach images or media, and controls to submit or cancel the post. Once completed and submitted, the post is published and becomes visible in the user feed | Miguel Castillo | <img width="500" alt="Screenshot_20260522-223157 foodgram" src="https://github.com/user-attachments/assets/bb6205b4-f6a6-4820-a0cc-201d36c9fef7" /> |

# 5. List all the functionalities and design details 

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
| F25 | Posts Feed | Allows users to view posts from other users within the app.The post can include text, images, or other media. | Local Storage — Caching — Eventual Connectivity | S4 |
| F25 | User post| Allows users to create and publish a post within the app. The post can include text, images, or other media, and becomes visible to other users in the feed once published. | multi-threading | S4 |

## All Business Questions

| ID | Business Question | Type | Rationale | Implemented By | Sprint |
|----|-------------------|------|-----------|----------------|--------|
| BQ01 | Which food categories have the highest demand from users relative to the number of available restaurants? | Type 3 – Features Analysis | Reveals supply-demand gaps by category, allowing FoodGram to prioritize outreach to restaurants in underserved segments and justify category-based positioning fees. | Sebastian Palma | S2 |
| BQ02 | What patterns of time and day of the week indicate when users are most likely to choose a restaurant? | Type 4 – Benefits from Data | Identifies peak decision-making moments to send targeted recommendations and allows restaurants to pay for premium visibility during high-conversion windows. | Sebastian Palma | S3 |
| BQ03 | What is the average number of AI-powered meal analyses performed per active user per week, and which nutritional categories appear most frequently in the results? | Type 4 – Benefits from Data | Tracks AI meal analysis usage per user to identify premium tier candidates and justify a subscription model. The most frequent nutritional categories in results enable FoodGram to offer targeted visibility packages to aligned restaurants, creating a monetization channel based on real user behavior. | Sebastian Palma | S4 |
| BQ04 | What is the current occupancy level of the restaurant the user is considering before deciding where to eat? | Type 2 – Direct User Experience Improvement | Tracks whether users check live occupancy, available seats, menu stock, reviews, and location before choosing a restaurant. This helps evaluate if real-time restaurant details reduce uncertainty and support more informed decisions. | Frank Garcia | S4 |
| BQ05 | How many photos does the users take to be analised by the AI that tels how many caloris the food have? | Type 3 – Features Analysis | This question let us know if the feature of analysing how many calories the food have is being used or not. | Miguel Castillo | S3 |
| BQ06 |How many times does the user cliks on the first restaurant that appears in the secction of restaurants comper to the rest? | Type 4 – Benefits from Data | This question let us understand if the first restaurant that appears in the section of restaurants is clik and if it is clik alot we could charge diferent restaurantes to appier there | Miguel castillo | S2 |
| BQ07 |What percentage of users who open a restaurant profile click “Save” for at least one restaurant during that session? | Type 3 – Features Analysis| This will allow us to know if users find the offer attractive enough to save some restaurants to view in future sessions. | Miguel castillo | S4 |
| BQ08 |Which restaurants receive the highest average ratings and the most review interactions from users? | Type 4 – Benefits from Data| This identifies the most valued restaurants in the platform and can support premium visibility or ranking strategies.| Angel Restrepo | S4 |

# 6. Ethics video
https://youtu.be/EwKVIpsz5yU
