# Improvements From Sprint 2

# Eventual Connectivity

## Managed Scenarios

### Scenario EV-HOME-001

#### Title: Eventual Connectivity in HomeView

#### Event Description:
When the user accesses the HomeView, the system retrieves and displays a list of recommended posts along with the user’s recently visited posts. This data is always first queried from the local Room database to ensure immediate availability, regardless of network status. Once the initial data is displayed, the system attempts to connect to the remote Firebase database to verify if newer or updated posts are available. If an internet connection exists, the remote data is fetched and the local database is updated accordingly. If no connection is detected, the user remains with the locally stored information and is shown an indication that the app is operating in offline mode.

#### System Response:

* If connected: The app synchronizes local and remote data, updating the Room database and refreshing the HomeView with the most recent posts from Firebase.

* If offline: The app loads the locally stored posts, maintains usability, and notifies the user of limited connectivity through a visual indicator (e.g., a snackbar or banner message).

### Possible Antipatterns:

* Stale Cache: Displaying outdated information if synchronization fails repeatedly and the user is not informed.

* Excessive Remote Fetching: Querying Firebase on every small interaction instead of optimizing with a proper caching policy.

* UI Freeze: Fetching from the network or Room on the main thread, causing slow UI rendering.

#### Caching and Retrieving Strategy:
The caching strategy relies on the Room database as the persistent local cache. Data is always retrieved from Room first, ensuring low-latency display. When connectivity is available, a synchronization process is triggered to fetch new or modified posts from Firebase. Updated records are then stored back in Room for future offline use. Images associated with posts are managed using Coil, which provides automatic caching at the image layer, independent from Room.

* Storage Type:

Local: Room database for structured post data and user history.

Remote: Firebase Firestore for dynamic content retrieval and updates.

* Stored Data Type:

Recommended posts metadata (title, description, timestamp, author, post ID).

Recently visited posts metadata.

Image URLs (with local caching handled by Coil).

Description
App Behaviour
Strategy implementation

# Business Questions

# Multithreading/Concurrency 

# Local Storage

# Caching Strategy

# Functionalities










### Local Storage Strategies
* Base de datos local
* Archivos locales (para imagenes)
* Preferences (Login, Biometric Login)

### Eventual Conectivity Strategies
* Home (Caching - LRU and Coil), MapSearch(Local Files), Forum(DB) and Saved Visits (DB)
* Filters, Detail|Saved Post, Reviews, owner report
* Owner home, Login, Create Post and Schedule visits  

