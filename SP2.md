## 1) Implemented Business questions (BQs)

The following business questions were implemented in this sprint:

### BQ1 – How many restaurants are currently available that match the user's preferences?
- **Type:** Direct User Experience Improvement  
- **Rationale:** This helps reduce decision time by showing users only relevant options based on their preferences (e.g., category filters such as burgers, pizza, etc.).  
- **Implementation:** The map view dynamically updates restaurant markers and the bottom carousel based on selected filters, allowing real-time visualization of matching options.

### BQ2 – How many photos does the users take to be analised by the AI that tels how many caloris the food have?

- **Type:** Features Analysis
- **Justification:** This question aims to measure the actual use of the AI-based calorie estimation functionality. Your answer will help determine if this smart feature is being used by users and if it is relevant to the overall application experience.
- **Implementation:** Every time a user takes or uploads a photo to analyze a dish using the AI ​​functionality, the application logs an event in Firebase. These events are then stored in BigQuery and can be queried to count how many photos have been sent to the calorie analysis service during a specific period.

### BQ3 – How much time does the users stay in the home page?

- **Type:** App’s Telemetry
- **Justification:** This question helps evaluate user engagement with the home screen and determine whether its design and content are effective. If users spend very little time, it may indicate poor usability or lack of relevant content; if they spend too much time, it may suggest difficulty in finding options. This insight can guide UI improvements and potential monetization strategies such as ad placement.
- **Implementation:** Two events are recorded in Firebase, one when the user enters the home screen and the other when the user leaves it. Each event includes a timestamp and user identifier. The time spent is calculated as the difference between these two events per session. The results are then aggregated to obtain metrics such as average time per session or per user and visualized in dashboards to analyze engagement patterns.

### BQ4 Where are the user's friends at their typical mealtimes?
- **Type:** Direct User Experience Improvement 
- **Justification:** This question provides social context to the user by informing them of their friends’ dining locations. It enhances engagement by encouraging shared experiences, fostering community interaction, and potentially influencing restaurant choice. From a business perspective, it can also highlight popular venues and support targeted promotions.
- **Implementation:** The system collects location or check-in data from registered friends and triggers a push notification Messaging. Each notification includes the restaurant’s name and relevant details, ensuring real-time delivery. Data is securely managed to respect privacy, while aggregated insights can be used to analyze social dining trends.

### BQ5 How many consecutive days does a user go without opening the app to search for restaurants?
- **Type:** Direct User Experience Improvement 
- **Justification:** This will allow us to identify periods of inactivity and send a notification after a certain number of days with personalized recommendations.
- **Implementation:** The systems collects a log regarding last connection date in a database. A certain periods of time, it is scanned the users database and a notification is sent for those users that haven't connected for a period of time.

## 2) List of implemented features (IF)

The following features were implemented during this sprint:


### 1. Real-Time User Location Tracking (Sensor-Based Functionality)
This feature uses the phone’s GPS sensor to retrieve the user’s current location in real time. It is necessary to calculate distances to restaurants and to support nearby recommendations.

### 2. Category-Based Filtering (Type 2 Business Question)
This feature helps answer the Type 2 business question: **How many restaurants are currently available that match the user's preferences?**  
By selecting categories such as burgers, pizza, or fast food, users immediately see only the restaurants that fit their preferences.

### 3. Proximity-Based Sorting (Context-Aware Functionality)
This feature adapts the restaurant list based on the user’s current context, specifically their physical location. The app automatically sorts restaurants by distance, helping users make faster decisions when they are between classes.

### 4. Dynamic Restaurant Discovery (Smart Feature)
This feature updates restaurant markers and visible options dynamically according to filters and user location. It is considered a smart feature because it reduces user effort by automatically presenting the most relevant restaurants.

### 5. Interactive Map View (External Services)
This feature integrates Google Maps into the application, allowing users to explore restaurants visually on a live map. It depends on an external service for map rendering, geolocation support, and marker display.

### 6. Bottom Carousel with Restaurant Details (User Experience Support Feature)
This feature synchronizes map interaction with restaurant information such as name, distance, and rating. It improves the browsing experience by providing quick access to relevant details without leaving the map view.

### 7. Profile Management (External Services)
A user account feature that allows individuals to view and update their personal information, such as name, contact details, and goals, ensuring their profile remains accurate and up to date.

### 8. AI-Powered Calorie Estimation (Smart feature):
Intelligent functionality that uses AI to estimate food calories from photos taken with the camera or gallery.

### 9. User Authentication (Login Feature):
A complete user authentication system implemented with Firebase Authentication. It allows for secure registration, login, and logout, while saving the user's authentication state.

### 10. Conection with data base (External Services)
Some of the application data is connected to Firebase to ensure persistence and synchronization across platforms. By using a centralized database, both applications share the same information in real time, guaranteeing consistency, reliability, and secure data management.

### 11. Registration restaurants (Sensor-Based Functionality)
The device’s camera is used during restaurant registration to capture authentic photos of the establishment, its interior, and menu items. These images are securely stored and linked to the restaurant’s profile, ensuring credibility and enhancing the user experience with real visual content.

### 12. Notification (Type 2 Business Question)
The system sends notifications to inform users where their friends are having lunch. This feature enhances social interaction by keeping users updated in real time, fostering engagement and encouraging shared dining experiences.

## 3) Analytics pipeline (AP)

![Pipeline](https://github.com/user-attachments/assets/0f427106-1037-4f7f-8bb2-9ecd44c2064d)

### App (FoodGram)

The FoodGram app is the primary data source for the pipeline. It tracks how users explore food options, apply filters, and use features like calorie estimation.

* It records the screens the user visits, such as home, map, restaurant details, menu, and recommendations.
* It captures key actions, like searching for a restaurant, applying filters for time or diet, selecting an option, and using the calorie feature.
* It also collects contextual information, such as the user's location, time of day, and relevant preferences that influence their decision.

### Telemetry (Firebase)

Firebase receives and organizes the information generated by the app so that it can then be stored and analyzed. This layer acts as the central point where telemetry data on actual FoodGram usage is concentrated.

* Firebase Analytics records user interaction events, such as searches, clicks, applied filters, and navigation between screens.
* Firebase Authentication allows you to link activity to authenticated users, which helps analyze behavior by user type.
* Firebase Crashlytics records application errors and crashes, which helps detect technical problems that affect the user experience.
* Firebase Performance Monitoring allows you to observe load times and the performance of important processes, such as opening the map or accessing a feature.

### Data Storage (BigQuery)

BigQuery is the repository where the application's analytical data is stored so that queries can be made and metrics obtained.

* Raw events are saved exactly as they arrive from telemetry, including event name, date, time, and other associated parameters.
* Grouped or structured data is stored to facilitate subsequent queries, for example, activity by user, by restaurant, or by time slot.
* Events associated with the use of the calorie estimation feature are logged, such as how many times it is used and at what times.

### Data Visualization (Looker Studio)

Looker Studio takes the stored data and transforms it into easy-to-interpret visualizations. This layer allows the information collected by the app to be transformed into useful reports for decision-making.

* Dashboards can be built showing the most frequently searched or viewed restaurants.
* Graphs can be displayed showing which filters are used most often, such as time, diet, or preferences.
* It is possible to visualize the user's journey within the app, from the initial search to the final restaurant selection.

## 4) Architectural Design (AD)

### Architecture Styles

*  #### Event-Driven

The main architectural style we will use is Event-Driven, as it allows us to achieve smooth interaction since the application depends on gestures, clicks, and sensors. This enables the app to react in real time. In addition, we will have module decoupling, which makes scalability easier and provides a straightforward way to connect with external APIs. Finally, this approach ensures efficient resource management, as the system only reacts when an event occurs rather than running continuously.

* #### Pipes and Filters

For the data, we will use the Pipes and Filters architectural style, as this allows better manipulation of the data by modifying it with different filters. Additionally, since each filter is independent, we will achieve strong modularity and scalability.

### Architecture Patterns

* #### MVP

We will use the MVP Pattern because it allows for better organization of the code. Each component will have a specific role to fulfill: the Model will be in charge of the logic and data control, the View will handle the interface and receive user interactions, and the Presenter will communicate between these two parts. This approach enables code reuse, scalability, easy testing and maintainability.

* #### Repository

We will use Repositoryto conect the app with the data base. The becuace it centralizes data access logic, decouples business logic from persistence logic and ensures consistency. this will be in the MVP.

### Design Patterns

* #### Singleton

We will use the Singleton pattern for entities and the repositories that connect with the database. This will ensure consistency in all the operations we perform on the database and guarantee that the entities share the same format.

* #### Facade

We will use the Facade pattern to provide an easy way to interact with the GPS and other sensors in the application. This will make the app easier to use, as only the essential parts will be exposed. It ensures consistency because all API calls pass through the same point, and it promotes decoupling since the business logic does not depend directly on the APIs.

* #### Adapter

We will use the Adapter pattern to integrate external libraries and APIs with our application in a consistent way. This will make the app easier to maintain, since the adapter will translate incompatible interfaces into the format our system expects. It ensures consistency because all external calls are standardized through the adapter, and it promotes decoupling by allowing the business logic to remain independent of the specific details of APIs.

* #### Builder

We will use the Builder pattern to construct complex widgets and UI components step by step, ensuring flexibility and clarity in the creation process. This pattern allows us to separate the construction logic from the representation, so the same building process can create different visual or functional variations of a widget. It promotes reusability because the building steps are standardized, and it enhances maintainability by encapsulating the creation details. By using Builder, our application can generate dynamic interfaces efficiently, adapting to different contexts without duplicating code.

![Diagram](https://github.com/user-attachments/assets/08f5ebf8-b951-4735-af0c-1df2f42e4acb)
[Diagram](https://github.com/user-attachments/assets/08f5ebf8-b951-4735-af0c-1df2f42e4acb)

## 5) Ethics Video

https://youtu.be/qBAnIuzB__Y


