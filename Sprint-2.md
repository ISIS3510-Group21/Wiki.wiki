# Business Question

### BQ1: Is the average loading time of the main catalog for 80% of devices < 2s?

**Type 1 question**

**Rationale**: Catalog load time is the first impression. Keeping the average loading time of the main catalog under some time (2 seconds in this case) ensures the majority of users (including mid-range phones on 4G) get a snappy experience, which directly impacts bounce and conversion to detail views. If most devices can load the catalog quickly, the platform will build trust, keep students engaged, and directly reduce the frustration of an already overwhelming process.

**Implemented by Juan Pablo Baldion**

**Dashboard**

![DashBoard-BQ1](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%202/DashBoardAnalytics/BQ1%20-%20JuanPabloBaldion.png?raw=true)

### BQ2: Which filters are used most often by users?

**Type 2 question**

**Rationale**: Students differ widely in their needs: some care most about budget, others about proximity to universities, and international students often prioritize roommate lifestyle compatibility or neighborhood safety. Knowing which filters are used most helps align the app’s design with real decision-making criteria. This ensures that the search process feels personalized and relevant, reducing time wasted scrolling and minimizing the risk of poor housing matches. This personalization can be shown to users in the form of notifications or content suggestions. 

**Implemented by Eric Alarcon Dolynko**

As we answer Type 2 BQs with notifications or recommendations, here is a mock of the notification made for filters.

**Notification**


<img src="https://github.com/ISIS3510-Group21/Wiki/raw/main/Sprint%202/DashBoardAnalytics/BQ2%20-%20EricAlarconDolynko.jpeg" width="350" />


### BQ3: Which feature do users interact with the least?

**Type 3 question**

**Rationale**: If certain features are consistently ignored, this may mean they are not aligned with students’ actual needs, are hard to find, or are not clearly understood. Identifying the least-used features allows the team to refine the app, removing distractions and focusing resources on what truly supports students in finding housing faster and with more confidence.


### BQ4: How many users click on the search-by-map section per day?

**Type 3 question**

**Rationale**: Students may want to live near their university, a bus station, or in safer, well-connected neighborhoods. For exchange students unfamiliar with the city, a map-based search can be the most intuitive entry point. Tracking daily engagement with this feature reveals how important spatial discovery is to users.


### BQ5: How long does it take for the owner to rent out their property after posting it?

**Type * question**

**Rationale**: For the app to succeed as a marketplace, it must provide value not only to students but also to property owners. If the platform helps them rent faster than informal methods, they will continue posting and expand the supply of available housing. Measuring the average time-to-rent shows how efficient and reliable the platform is, ensuring that it grows into the trusted hub for student housing in Bogotá.

**Implemented by Jhoan Sanchez**

**Dashboard**

![DashBoard-BQ5](https://github.com/ISIS3510-Group21/Wiki/blob/42f21e59e2dea96ad72770abc1cbcda8a3575bc5/Sprint2/DashBoardAnalytics/BQ5%20-%20Jhoan%20Sanchez.png)


### BQ6: Which category of housing do users of a specific nationality prefer?

**Type * question**

**Rationale**: Different nationalities often come with different expectations and cultural norms. Understanding these patterns enables the app to guide new users more effectively during onboarding, recommend the most suitable options, and ensure that the supply meets the diverse demand. As well, this information can be interesting for third parties. 

Implemented by María José Amorocho

![BQ6](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%202/DashBoardAnalytics/BQ6%20-%20Maria%20Jose%20Amorocho.png)

Each event records a user's click on a post. This event is saved by recording the user's nationality and the tags associated with the property listing they clicked on. This way, by filtering by nationality and tag, you can obtain a report from Firebase Analytics on the tags preferred by users of different nationalities. For example, in this case, you can see that users from South Korea prefer properties with the tags: apartments, private backyard, and room. Likewise, users from Brazil prefer properties with the tag private backyard.

# Analytics Pipeline
Below is a diagram showing the main steps in our analytics pipeline

```mermaid
---
config:
  layout: dagre
  look: neo
---
flowchart LR
    DS["Device sensors"] --> APP["Mobile App"]
    UI["User interactions"] --> APP
    DL["Device logs"] --> APP
    OA["Other apps"] --> APP
    UD["User data"] --> APP
    APP --> CE["Firebase API"]
    CE --> FA["Firebase Analytics"] & FS["Firebase Storage"] & FDB["Firestore Database"]
    FA --> FAD["GA4 (Google Analytics 4)"]
    FS --> BQ["Google BigQuery"]
    FDB --> BQ
    BQ --> DP["Processing Platform"]
    DP --> CD2["Custom Dashboard"]
    DP --> CD3["Looker Studio Dashboard"]
    FAD --> CD1["Google Analytics Dahsboards"]
    FAD@{ shape: rect}
     DS:::c1
     APP:::c2
     UI:::c1
     DL:::c1
     OA:::c1
     UD:::c1
     CE:::c2
     FA:::c3
     FS:::c3
     FDB:::c3
     FAD:::c4
     BQ:::c3
     DP:::c4
     CD3:::c5
     CD2:::c5
     CD1:::c5
    classDef c1 fill:#F78FB3,stroke:#F78FB3,color:#ffffff   %% pink
    classDef c2 fill:#E76EC5,stroke:#E76EC5,color:#ffffff   %% magenta
    classDef c3 fill:#9B6DFF,stroke:#9B6DFF,color:#ffffff   %% purple
    classDef c4 fill:#5B78FF,stroke:#5B78FF,color:#ffffff   %% indigo
    classDef c5 fill:#37A1FF,stroke:#37A1FF,color:#ffffff   %% blue
```
## Justification

### Source Layer
The Source Layer is where all the first-hand information needed for analytics is obtained. It comes primarily from user interactions and their data, but also from things like device logs, device sensors, other apps installed on the user’s phone, and, in general, contextual information. In this scenario there is unstructured data, such as images from housing listings or user comments, but there is also information that is later given a structure, such as user data (which consists of a name, a role, an email, and other attributes).

### Ingestion & Integration Layer
In the Ingestion & Integration Layer, we could say that the resource responsible for the initial data ingestion is the application itself, since it acts as the bridge between user interactions and the Firebase API (in our case, the technology we use to store data). This is also where events and clicks are tracked for subsequent storage and processing. These events are sent to the Firebase API (client with SDK), which gathers all the data mentioned above, so it can be considered an integration agent.

### Storage Layer
In the Storage Layer, we have platforms such as Firestore Database, where most data is stored—owner data, student data, housing information, and more—in documents; and Firebase Storage, which serves as an auxiliary store for images. These two can be considered more operational databases, although many analyses can still be performed on them. On the other hand, events are stored in Firebase Analytics, a database used for measurement and analysis. Additionally, there is Google BigQuery (for upcoming sprints), a cloud data warehouse. It stores columnar tables and lets you query them with SQL at scale.

### Processing Layer
In the Processing Layer, there is GA4 (Google Analytics 4). GA4 processes the logged events, such as clicks or other custom actions. GA4 applies rules for names, types, and limits; adds device, campaign, and region information; assembles sessions; and calculates metrics (users, events, funnels, audiences). On the other hand, we can also consider other processing platforms to build more customizable dashboards. 

### Presentation Layer
Finally, in the Presentation Layer, there are the Google Analytics dashboards, which are visible in the Firebase console, and custom dashboards built from other processing platforms. These are where data on crashes, bugs, click events, time on screen, device types, and more will be presented visually to answer the business questions.

# Architectural Design

## Technology Overview

![Technology Overview](https://github.com/ISIS3510-Group21/Wiki/blob/cd47bb2b041957e1166246c2ed2ae374d25016a4/Sprint%202/TechnologyStackOverview.png)

The mobile application leverages a combination of modern technologies to deliver a high-performance, scalable, and cross-platform experience.  
Its architecture integrates robust backend services, real-time data synchronization, and third-party tools to ensure reliability and efficiency.


### Frontend

#### **Flutter (Cross-Platform)**
Flutter is used to develop the Android version of the app using its widget-based reactive framework.  
Built with **Dart**, it enables efficient UI rendering, smooth animations, and the flexibility to expand into multi-platform development in the future.

#### **Kotlin (Native Android)**
Kotlin powers the native Android version, providing direct access to platform-specific APIs and optimized performance.  
As a concise and type-safe language officially supported by Google, Kotlin ensures robust and maintainable code while maintaining full interoperability with Java.

### Backend Services

#### **Firebase Platform**
Firebase serves as the core backend infrastructure, providing key services that support real-time operations and scalability:

- **Firebase Authentication:**  
  Handles secure user sign-in and registration with email and password support.

- **Firebase Storage:**  
  Manages user-uploaded images and other media resources, ensuring reliable cloud storage and access control.

- **Firebase Firestore:**  
  Implements a NoSQL cloud database for managing user data, housing listings, and app interactions.  
  It supports real-time synchronization, offline persistence, and efficient data organization through collections and documents, enabling fast and consistent updates across devices.

### Analytics & Data Insights

#### **Custom Analytics Pipeline**
A dedicated analytics pipeline captures key performance indicators such as user engagement, session activity, and crash reports.  
This system provides data-driven insights that inform product improvements, optimize user experience, and support future design and business decisions.

## Component Diagram
![UML Components Diagram](https://github.com/ISIS3510-Group21/Wiki/blob/cd47bb2b041957e1166246c2ed2ae374d25016a4/Sprint%202/UMLComponentsDiagram.svg)

The following UML component structure represents both mobile implementations:

- **Client Components:**  
  - **Flutter Mobile Application**  
  - **Kotlin Mobile Application**  
  Each serves as a client interacting directly with backend services.

- **Backend Components (Firebase):**  
  - **Firestore Database:** Stores structured application data.  
  - **Firebase Storage:** Handles image and media assets.  
  - **Firebase Authentication:** Manages secure user access and identity.

Each component functions as an independent, self-contained module that performs a specific role within the system, ensuring modularity, scalability, and ease of maintenance.

## Database 
The following is the schema we designed in order to structure the information of the app. 
![DB collections diagram](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%202/Welhome%20DB.svg)

The diagram shows a core HousingPost collection (title, price, address, hostId), which stores photo URLs and embeds the user-selected Amenities; each post also references a HousingTag to indicate the type of housing. Separate catalog collections -Amenities and HousingTag- provide the selectable options used when creating a post. User entities (e.g., Owner/StudentUser) are referenced by their IDs via the post’s host ID, maintaining mostly ID-based and denormalized relations, with images stored as URLs from Firebase Storage.


## Architectural Style
### Description
The project follows a **Client–Server (Host–Client) architectural style**, where the system is divided into two main roles:  
- **Client:** Responsible for presentation, interaction, and local logic.  
- **Server (Host):** Provides services and data, handling storage, synchronization, and authentication.  

This separation allows clients to request and consume services from a centralized backend, ensuring modularity and scalability.

### Application in the Project

![Client-Server](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%202/Welhome%20Client-Server%20Architecture.svg)

In this project, the **client** corresponds to the mobile applications developed in **Flutter** and **Kotlin**, which handle user interaction, UI rendering, and state management.  
The **server** is implemented through **Firebase Firestore**, **Firebase Authentication**, and other managed services, acting as the backend that stores and synchronizes data in real time across all clients.

Additionally, the internal structure of the client app adopts a **Layered Architecture** (UI → ViewModel → Repository → Data) and applies **Reactive/Event-Driven** patterns through state management tools like Cubit or BLoC.

### Rationale
The **Client–Server architecture** was chosen because it:
- Promotes a **clear separation of responsibilities** between the user interface and data management.  
- Enables **real-time synchronization** of data through Firestore’s reactive listeners.  
- Supports **scalability** by allowing multiple clients to access the same backend.  
- Simplifies **cross-platform development**, as both Flutter and Kotlin clients can share the same backend.  
- Enhances **maintainability and flexibility**, allowing updates on either side without breaking the system.  

## Architectural Pattern

### MVVM - Kotlin and Flutter
Our project follows an MVVM architectural pattern, where the model represents the data and business logic of the
application, the view represents the user interface (UI) and is responsible for displaying the data and finally, the viewModel Acts as an intermediary between the Model and the View. It handles the presentation logic and state of the View, and exposes the Model data in a way that the View can easily consume.

MVVM offers clear separation of responsibilities, allowing your UI to be declarative and reactive without business logic, while ViewModels manage state and survive configuration changes.

In Flutter, MVVM was implemented through the Flutter Bloc package. The Bloc/Cubit classes serve as the ViewModels, managing state and business logic, while the Flutter widgets act as the Views that rebuild reactively in response to state changes.
```mermaid
---
config:
  look: classic
---
flowchart LR
    A["UI (View)<br>HousingDetailPage, RecommendedRailHorizontal, HousingPostCard"] 
      -- Observes (BlocBuilder/Listener) --> 
      B["ViewModel (Cubit)<br>HousingDetailCubit, HousingListCubit<br>- emits HousingDetailState<br>- manages UI state & logic"]

    B -- Uses (fetch, update) --> 
      C["Repository Layer<br>HousingRepository<br>- fetchHousingPost()<br>- getRecommendedPosts()"]

    C -- Interacts with --> 
      D["Data Source<br>Firebase Firestore<br>- housing_posts collection<br>- real-time updates"]

    C -- Uses --> 
      E["Model Layer<br>HousingPost, User, Amenity"]

    %% Bidirectional data flow
    D -- Returns Stream (Snapshots) --> C
    C -- Provides Model Data --> B
    B -- Emits Updated State --> A

    %% Style definitions
    A@{ shape: rect}
    B@{ shape: rect}
    C@{ shape: rect}
    D@{ shape: rect}
    E@{ shape: rect}

    %% Color scheme
    classDef View stroke-width:1px, stroke:#FF5978, fill:#FFE0E6, color:#8E2236;
    classDef ViewModel stroke-width:1px, stroke:#AA00FF, fill:#E1BEE7, color:#3E0C4A;
    classDef Repository stroke-width:1px, stroke:#2962FF, fill:#C5D8FF, color:#000000;
    classDef Data stroke-width:1px, stroke:#43A047, fill:#C8E6C9, color:#1B5E20;

    %% Apply styles
    class A View;
    class B ViewModel;
    class C Repository;
    class D Data;
    class E Data;
```

In Kotlin, the MVVM structure follows a layered and reactive approach, ensuring a clear separation between the **UI**, **presentation logic**, and **data sources**.  
```mermaid
---
config:
  look: classic
---
flowchart LR
    A["UI (View) <br>FilterView, DetailView..."] -- Observes --> B["ViewModel<br>FilterViewModel<br>- StateFlow&lt;UiState&gt;<br>- MutableSharedFlow<br>- Analytics logEvent"]
    B -- Uses (send data) --> D["Use Cases<br>GetAllTags"]
    D -- Calls --> n1["HousingTag Repository<br>- Firestore<br>- Type coercion"] & n2@{ label: "HousingPost Repository<br>- Firestore<br style=\"--tw-scale-x:\">- Type coercion" }
    n1 -- Uses --> n3["HousingTag (Model)"]
    n2 -- Uses --> n4["HousingPost (Model)"]
    B -- Data Stream --> A
    D -- Receive Data --> B
    n1 -- Receive Data --> D
    n2 -- Receive Data --> D
    A@{ shape: rect}
    B@{ shape: rect}
    n2@{ shape: rect}
     A:::Rose
     B:::Sky
     B:::Class_02
     D:::Class_02
     n1:::Class_03
     n2:::Class_03
     n3:::Class_03
     n4:::Class_03
    classDef Rose stroke-width:1px, stroke-dasharray:none, stroke:#FF5978, fill:#FFDFE5, color:#8E2236
    classDef Sky stroke-width:1px, stroke-dasharray:none, stroke:#374D7C, fill:#E2EBFF, color:#374D7C
    classDef Class_02 stroke:#AA00FF, fill:#E1BEE7, color:#000000
    classDef Class_03 stroke:#2962FF, fill:#BBDEFB, color:#000000

```
(In the previous diagram, pink is "View", purple is "ViewModel", and blue is "Model") 

The communication between these layers is achieved through **StateFlow**, **SharedFlow**, and **suspend functions**, enabling reactive, asynchronous, and lifecycle-aware data handling.

- **UI (View):** Composables such as `FilterView` and `DetailView` observe the state exposed by the ViewModel and render updates reactively.  
- **ViewModel:** Classes like `FilterViewModel` manage UI state and events, exposing immutable `StateFlow<UiState>` and `SharedFlow` for one-time effects such as navigation or analytics events.  
- **Use Cases:** Encapsulate specific business operations (e.g., `GetAllTags`, `Search`), providing a clear boundary between domain logic and the ViewModel.  
- **Repositories:** Handle data retrieval and persistence, communicating with **Firebase Firestore** and performing type coercion to domain models.  
- **Data Source (Firestore):** Acts as the remote backend, synchronizing and persisting data in real time.

### **Rationale**
The **MVVM architectural pattern** was chosen for Kotlin because it:

- **Decouples** the **View** from the **business logic**, ensuring a clean separation of concerns.  
- **Simplifies testing**, as ViewModels can be tested independently of the UI layer.  
- **Improves maintainability**, allowing independent evolution of UI and core logic.  
- **Embraces reactivity**, using `StateFlow` and `SharedFlow` to automatically propagate UI state updates.  
- **Enhances lifecycle management**, preserving state across configuration changes.  
- **Promotes scalability and modularity**, enabling reuse of components and easier feature expansion.  

## Design Pattern

### Repository Pattern
The Repository pattern acts as a mediator between the data sources and the business logic of the application. It abstracts the details of data access, providing a clean API for the rest of the app to interact with.
This pattern promotes loose coupling by hiding whether the data comes from a database, a web service, or a cache. It also makes testing easier, as repositories can be mocked or replaced without affecting higher layers.

In our flutter app, repositories such as HousingRepository encapsulate all data operations from Firestore, making it simple for other layers (like Cubits) to request information without worrying about where or how the data is stored.

In our Kotlin implementation, the **Repository pattern** acts as a single entry point for all data operations.  
UI and domain layers never communicate directly with Firestore or any external service—instead, they go through **repositories** such as `HousingTagRepository` and `HousingPostRepository`.

Each repository abstracts the underlying data source (Firestore, Storage, or network) and ensures **schema tolerance** by normalizing data before returning it.  
For example, fields like `location` may come as either a `GeoPoint` or a `{lat, lng}` map; repositories handle these conversions transparently.

Use cases (e.g., `GetAllTagsUseCase`, `SearchPreviewsByTagsUseCase`) depend on repositories to execute domain-specific logic, keeping ViewModels focused solely on state and event handling. This design promotes **clean separation**, **testability**, and **resilience to backend changes**.


### State Pattern
The State pattern allows an object to change its behavior when its internal state changes.
In UI development, this means representing different phases of an operation (ex. Loading, success, or error) through separate classes that define specific behaviors for each state.

In our flutter app, classes like MapSearchLoadingPosts, MapSearchLoaded, and MapSearchError represent distinct states of the search feature. Each state determines what the user sees on screen, ensuring a clear and maintainable flow of logic and UI updates.

In Kotlin, each screen maintains a single source of truth for its UI through an immutable `UiState` object  
(e.g., `FilterUiState`, `DetailHousingUiState`).  

- The **View** itself is stateless—it simply renders whatever the current `UiState` represents.  
- The **ViewModel** owns and updates this state via a `StateFlow`, emitting new instances whenever data or user actions change.  
- Temporary one-off events such as navigation or toasts are handled through a `SharedFlow` to avoid replay during recomposition.

This pattern ensures that the UI is always a **pure reflection of state**, keeping rendering **predictable**, **reactive**, and **testable**.


### Observer Pattern
The Observer pattern defines a one-to-many dependency between objects, so when one object changes its state, all its dependents are automatically notified.
This is especially useful in reactive frameworks, where the UI must update automatically whenever the underlying data changes.

In our flutter app, this is implemented through BlocBuilder and BlocConsumer. The UI “listens” to state changes from the Cubit or Bloc and rebuilds accordingly—making the app dynamic and responsive without manual refresh logic.

In our kotlin app, the Observer pattern is central to our reactive UI approach. Each composable observes the `StateFlow` and `SharedFlow` exposed by its ViewModel, automatically updating when new states or effects are emitted.

- **StateFlow** → triggers recomposition of the UI whenever the state changes.  
- **SharedFlow** → emits one-shot effects such as navigation or messages.  

Routes (e.g., `FilterRoute`) act as bridges between the ViewModel and the navigation system:  
they **observe effects** and **trigger navigation** when required, while the ViewModel itself remains UI-agnostic. This guarantees a **responsive**, **declarative**, and **decoupled** UI architecture consistent with modern Android best practices.

## Architectural Tactic
### Real-Time Synchronization
One of the core tactics of the system is real-time synchronization, which allows data in the client application to stay automatically updated whenever changes occur in the database. This is achieved through data streams or listeners that react instantly to updates, eliminating the need for manual refresh or periodic polling.

This tactic was essential to ensure that users always see the most recent housing listings, ratings, and availability. The system continuously listens to updates and reflects them immediately in the interface.

From a design standpoint, this approach improves data consistency and enhances user experience, as information remains accurate and up to date across all devices. The trade-off is that it requires stable connectivity and can slightly increase backend load due to persistent data connections.

### Structured Data Models
The application relies on structured data models to maintain consistency and clarity in how information is represented. Each entity — such as housing posts, users, or analytics events — follows a well-defined schema that includes both data fields and transformation logic between database objects and internal representations.

This tactic ensures that the data remains strongly typed and predictable, reducing errors caused by mismatched fields or inconsistent structures. It also allows the data model to evolve independently of the presentation or logic layers.

The main benefit is modifiability: changes in the database structure can be handled in one place without affecting other components. Additionally, it enhances reusability and testability, since models provide a standard interface for working with information throughout the system.

### Asynchronous Data Fetching
Another important design tactic is asynchronous data fetching, which ensures that data operations do not block the main execution flow or the user interface. This allows users to interact with the system while data is being retrieved or updated in the background.

This tactic improves performance and scalability, as multiple data requests can be handled concurrently. It also enhances responsiveness, since feedback can be provided to the user through loading indicators or partial updates.

From an architectural perspective, asynchronous design aligns with the system’s goal of providing a smooth experience even under variable network conditions. The main challenge lies in handling concurrency and error management, but the benefits in performance outweigh the added complexity.

### Repository Abstraction
The repository abstraction tactic encapsulates all access to the data layer, providing a clean and unified interface for the rest of the system. Instead of allowing direct communication between the logic and the database, repositories manage all data retrieval, caching, and persistence operations.

This separation promotes modularity and maintainability, as changes to the data source (for example, migrating from Firestore to a REST API) can be made without altering the business logic or presentation layers. It also facilitates testing, since repositories can be mocked to simulate different data scenarios.

By isolating data access, this tactic supports separation of concerns, ensuring that the business logic remains focused on the application’s rules and not on the details of data retrieval or synchronization.

# List of Implemented Features

| # | Feature | View | Description | Characteristics |
|---|----------|------|--------------|-----------------|
| 1 | Create Post | Create Post Page | Form to create a new housing post | Uses the camera sensor |
| 2 | Search Filters | Search View | Window that allows searching posts using tag filters | Solves type-2 questions through notifications of the most used filters |
| 3 | Map Search | Map Search Page | Map that uses your location and marks nearby housing posts | Context-aware feature that uses user location and available offers, showing only those that are active |
| 4 | Detail Post | Detail Post Page | Displays detailed information about the post, such as images, roommates, amenities, neighborhood, etc. | Uses an external service since it retrieves data from Firestore |
| 5 | User Authentication (Login & Register) | Login Page / Register Page | Login and registration forms for user authentication within the app | Enables authentication inside the app |
| 6 | Recommended For You / Recently Viewed Posts | Home Page | Shows a recommendation section based on user preferences and a section for recently viewed posts | Smart feature that uses tags for recommendations and user requests to track viewed posts |

# Ethics Video
It's uploaded in [Onedrive](https://uniandes-my.sharepoint.com/:v:/g/personal/js_sanchezs12_uniandes_edu_co/EV0x8mjy7ZxAkHwkwRwWsGcBbjfse1jUmezYMZc5XNBR-A?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=gF6gaB), due its size it can't be uploaded to github.
