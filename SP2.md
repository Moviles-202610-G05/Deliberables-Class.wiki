## 1) Implemented Business Question
## 2) Implemented Functionalities
## 3) Pipeline

![Pipeline](https://github.com/user-attachments/assets/0f427106-1037-4f7f-8bb2-9ecd44c2064d)

[Pipeline](https://github.com/user-attachments/assets/0f427106-1037-4f7f-8bb2-9ecd44c2064d)

Falta explicacion aqui (Ahorita la pongo)

## 4) Architect and Rationale
### Arcitectural Styel
*  #### Event-Driven
The main architectural style we will use is Event-Driven, as it allows us to achieve smooth interaction since the application depends on gestures, clicks, and sensors. This enables the app to react in real time. In addition, we will have module decoupling, which makes scalability easier and provides a straightforward way to connect with external APIs. Finally, this approach ensures efficient resource management, as the system only reacts when an event occurs rather than running continuously.
* #### Pipes and Filters
For the data, we will use the Pipes and Filters architectural style, as this allows better manipulation of the data by modifying it with different filters. Additionally, since each filter is independent, we will achieve strong modularity and scalability.
### Architectural Pattern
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




