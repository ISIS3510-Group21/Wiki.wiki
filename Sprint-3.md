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

#### Possible Antipatterns:

* Lost Content (LC) – Blank Image (BI): If Coil fails to retrieve images from Firebase and no placeholder or cached image is provided, blank areas could appear where post images should be, misleading the user.

* Non-informative Message (NIM – Generic Message): If a generic “Error loading data” message is shown instead of a clear offline indicator, users may not understand that the issue is related to connectivity.

* Stuck Progress Notification (SPN): If the app attempts to synchronize data when offline and the loading spinner is not dismissed, users may think the app is frozen or still loading indefinitely.

#### Caching and Retrieving Strategy:
The caching strategy relies on the Room database as the persistent local cache. Data is always retrieved from Room first, ensuring low-latency display. When connectivity is available, a synchronization process is triggered to fetch new or modified posts from Firebase. Updated records are then stored back in Room for future offline use. Images associated with posts are managed using Coil, which provides automatic caching at the image layer, independent from Room.

* Storage Type:

Local: Room database for structured post data and user history.

Remote: Firebase Firestore for dynamic content retrieval and updates.

* Stored Data Type:

Recommended posts metadata (title, rating, , price, post ID).

Recently visited posts metadata.

Image URLs (with local caching handled by Coil).

<hr/>

#### Scenario: EV-MAP-002
#### Title: Eventual Connectivity in MapSearch View

#### Event Description:
When the user opens the MapSearch view, the system displays a Google Maps interface showing nearby housing options as location markers. Each marker represents a housing listing retrieved from Firebase. Upon accessing this view, the app checks for connectivity. If an Internet connection is available, the system fetches the user’s location, requests housing data from Firebase, and renders the corresponding markers on the map. Simultaneously, the app stores in the local Room database the 10 nearest housing options, so that this minimal dataset is always available for offline usage.

If no Internet connection is detected, the app loads the previously stored housing locations from the local Room database. Instead of the interactive Google Map, a cached static image snapshot (previously saved when online) may be displayed as a visual reference. The app also shows an offline indicator, informing the user that map interactivity and real-time data are temporarily unavailable.

#### System Response:

**With connectivity:**

- Retrieve the current location and fetch nearby housing data from Firebase.
= Store the 10 nearest results in Room.
- Optionally generate a local snapshot of the visible map section for offline reference.

Display interactive Google Maps view with updated markers.

**Without connectivity:**

- Load last known housing locations from Room.
- Display a static cached image of the map if available (e.g., a snapshot of the previous session).
- Show an offline notification banner to inform the user of limited functionality.

#### Possible Connectivity Antipatterns:

* Lost Content – Blank Map (BM): If no fallback image or cached map is available, the map area may appear blank, leaving the user unaware of whether the app is malfunctioning or simply offline.
* Lost Content – Lost Functionality (LF): If the user attempts to interact (e.g., zoom, pan, or tap markers) while offline and the app silently ignores input without feedback, the user may believe the app is broken.
* Non-informative Message – Generic Message (GM): Displaying a vague “Error loading map” message instead of an explicit “Offline mode: showing last known data” reduces clarity.
* Caching and Retrieving Strategy:
The app implements a hybrid caching strategy:
* Structured Data Cache: The 10 nearest housing results are stored locally using Room, including coordinates, titles, and prices.
* Visual Cache (optional): When the user exits the MapSearch view, a snapshot of the visible Google Map can be saved locally (e.g., in app storage as a PNG). This snapshot is not interactive but can be displayed when offline to prevent blank areas.
* Synchronization: Upon reconnecting, the system refreshes the local dataset with updated housing data and, optionally, regenerates the map snapshot.

#### Storage Type:

* Local: Room Database (for housing metadata) and local file storage (for optional map snapshot).
* Remote: Firebase Firestore (for housing data and geolocation metadata).
* Stored Data Type:

Housing information (ID, title, price, latitude, longitude, thumbnail URL).

Cached map snapshot image (optional, static view of the last map section).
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

