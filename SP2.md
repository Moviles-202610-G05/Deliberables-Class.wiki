## 1) Implemented Business Question
## 2) Implemented Functionalities
## 3) Pipeline
## 4) Architect and Rationale
### Arcitectural Styel
*  #### Event-Driven
The main architectural style we will use is Event-Driven, as it allows us to achieve smooth interaction since the application depends on gestures, clicks, and sensors. This enables the app to react in real time. In addition, we will have module decoupling, which makes scalability easier and provides a straightforward way to connect with external APIs. Finally, this approach ensures efficient resource management, as the system only reacts when an event occurs rather than running continuously.
* #### Pipes and Filters
For the data, we will use the Pipes and Filters architectural style, as this allows better manipulation of the data by modifying it with different filters. Additionally, since each filter is independent, we will achieve strong modularity and scalability.
### Architectural Pattern
* #### MVP
We will use the MVP Pattern because it allows for better organization of the code. Each component will have a specific role to fulfill: the Model will be in charge of the logic and data control, the View will handle the interface and receive user interactions, and the Presenter will communicate between these two parts. This approach enables code reuse, scalability, easy testing and maintainability.
### Design Patterns


