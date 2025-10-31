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

<hr/>

### Scenario: EV-Login-003

#### Title: Eventual Connectivity when logging in

#### Event Description
When the user opens the Welcome/Login flow, the app checks connectivity and session state. If online, it authenticates with the backend, establishes a role, and warms the offline local storage (identity verifier and session metadata). If offline, it attempts an offline-first login by verifying the provided credentials against a locally stored verifier; on success, it rebuilds a minimal session (userId/email/role) and continues. On cold app start, if a valid (non-expired) session exists and the device is offline, the app auto-restores the session directly to the main flow.

#### System Response
**With connectivity**

- Authenticate against backend, fetch profile/claims/role.
- Persist secure session locally (ID/role/expiry) and refresh local identity verifier for future offline use.
- Navigate to the appropriate home (owner/user) and show online-only actions (e.g., password reset, signup).

**Without connectivity**

- Attempt offline credential check against the local verifier (hash/token) with throttling.
- If the session is valid and the session window is open, reconstruct the session and proceed to the home page. Otherwise, display an explicit offline message and keep the user on the login page.
- Disable or gray out actions that require a network (reset password, sign up).


#### Possible Connectivity Antipatterns

- **Partially blocked application**: Long Firestore requests or map loads could briefly stall UI if not fully wrapped in coroutines, timeouts, and cancellable progress. We should ensure every async call is cancellable and the  UI always stays responsive

- **Generic Message**: We need to handle adequately the messages we are going to say to the user in all possible cases, so they understand what is happening and what actions they can take.

#### Caching and Retrieving Strategy
- **Offline-first authentication:** there's the use of a locally stored **verifier** (hashed password or short-lived offline token) to validate credentials when offline.
- **UI safeguards:** we show an offline banner; disable network-only flows; provide clear guidance (“Offline mode: sign-in requires a prior online login”).
- **Resync on reconnect:** When connectivity returns, we revalidate the session with the backend and rotate the local verifier

#### Storage Type
- **Local:** Encrypted Shared Preferences / Keystore (session metadata, offline verifier, last-validated timestamp).
- **Remote:** Firebase Auth / Firestore (authoritative identity, claims, password changes, token rotation).

<hr/>

### Scenario: EV-MyPosts-004

#### Title: Eventual Connectivity in the owner’s posts
When the owner opens the My posts tab, the app resolves the current owner id from the online auth session or, if offline, from the locally persisted session. It immediately subscribes to the Room stream of the owner’s posts to render cached content first; if connectivity is available, it refreshes from Firebase and updates Room so the UI stays in sync with the latest data. The tab also reloads on resume to keep the list current.

#### System response
**With connectivity** 
- The ViewModel fetches the owner’s posts from the remote repository on a background dispatcher
- upserts the mapped entities into Room
- stops the loading indicator when the refresh completes

**Without connectivity** 

- The UI renders whatever is in Room for that owner and keeps network-only actions disabled
- The connectivity banner informs the user of limited functionality

#### Possible antipatterns
- **Lost content**: risk is low for text but medium for thumbnails if images are not cached. We should try to keep placeholders for images and maintain local metadata to avoid empty lists.
- **Blocked application:** risk is medium if the remote refresh is not cancellable or lacks timeouts, causing brief UI stalls during long requests.
- **Non-existent result notification:** risk is medium if a remote refresh fails and no message or retry appears

#### Caching and retrieving strategy
- **Offline-first rendering**: observe the owner’s posts from Room and draw immediately, while remote refresh happens opportunistically when online.
- **Structured local cache**: persist each post in the my_posts table with owner id, title, thumbnail url, price, and updatedAt to support last-write-wins.
- **Images are loaded with Coil** (Compose `AsyncImage`), which provides memory and disk caching, placeholders and error fallbacks, offline reuse of cached thumbnails, optional prefetching, and transformations; this prevents blank image states and reduces network usage while keeping the UI responsive even without connectivity.
- **Storage layout:** Room database for posts and metadata, with a DAO that streams by owner and supports batch upsert

#### Storage type

- **Local:** Room database for posts and metadata ( id, title, thumbnail url, price, and updatedAt)
- **Remote:** Firestore (subcollection of owner’s posts)

<hr/>

### Scenario: EV-BookVisit-005

#### Title: Eventual Connectivity in Book a Visit Feature

#### Event Description
When the user opens the Book Visit screen from a property, the app resolves the housing identifier, displays the date picker, and immediately shows any last-known availability for today. If the device is online, the app refreshes availability from Firebase and updates local cache; if offline, it renders the cached schedule and shows an offline banner clarifying that bookings cannot be confirmed without a connection, while the user can still browse the latest stored dates and time slots.

#### System response
**With connectivity**

- ViewModel queries Firebase for the property’s schedule
- ViewModel filters out fully booked slots and groups by day using UTC for date keys and the device time zone for display
- ViewModel refreshes both the in-memory cache and the local persistence layer
- The time-slot grid updates, and the confirm button becomes enabled once a date and slot are selected

**Without connectivity**

- The app loads the last cached schedule
- The app keeps the confirm button disabled
- The screen displays a clear offline notice
- The app still allows the user to navigate days and inspect previously stored time slots

#### Possible antipatterns
- **Non-existent result notification:** if a confirm action is allowed offline and silently fails. We should keep confirming disabled offline and surface a retry path when connectivity returns.
- **Unexpected result from background process**: if multiple confirm taps are queued during intermittent connectivity. We should debounce confirm, enforce idempotency on the backend, and display queued state.
- **Unclear behavior**: risk is medium if background refresh races with user data changes, causing flicker. We should serialize updates and derive the visible slot list from a single source of truth.

#### Caching and retrieving strategy
- **Offline-first read, online-refresh**: render immediately from local cache, then refresh from Firebase when online
- **Storage choice:** Availability per property is tiny (a few dates with a few slots).. Small, read-heavy availability sets benefit from ArrayMap’s low-overhead, array-backed storage, which uses less memory and fewer allocations than HashMap, supports object keys like LocalDate or strings without extra mapping, and provides cache-friendly iteration at a tiny scale
- **Refresh policy**: on screen start and on connectivity regain, we fetch availability, reconcile with cache, and emit a single, ordered map per day. If no data exists locally, we show placeholders and the offline banner.
- **Write policy:** We disallow booking confirmation offline. When the user returns online, we re-validate slot capacity server-side before creating the booking to avoid stale selections, then update the cache and UI

#### Storage type
- **Local:**  ArrayMap memory cache for property’s availability, keyed by houseId for fast UI reads.
- **Remote:** Firestore (collection of BookingSchedule)

<hr/>

### Scenario: EV-CreatePost-006

#### Title: Eventual Connectivity when creating posts

#### Event Description
User creates a housing post from the “Create Post” screen. If the device is offline at submit time, the app saves a draft locally (form and images) and schedules a background upload. While offline, the draft appears in “My Posts” as a non-clickable card with a “Pending upload” badge. When connectivity returns, the upload runs automatically, creates the cloud post and owner preview, updates local caches, removes the draft, and notifies the user.

#### System response

**With connectivity**
- Create flow runs synchronously via repository: Post document, images, amenities, tag, and post preview associated with the owner is created
- UI gets a success snackbar and finishes the screen.
- “My Posts” loads server-backed previews (and still shows any local drafts if they exist).
- Flow is: validate → upload to Firebase → create OwnerUser preview → success snackbar → clear form.

**Without connectivity**
- **Draft flow**:
    - Persist to Room: `draft_posts` + `draft_images`.
    - Copy images to app-internal storage: `/files/drafts/<draftId>/img_*.jpg`.
    - Enqueue unique background job per draftId with `NetworkType.CONNECTED`.
    - Show offline banner + “saved as draft” snackbar.
    - “My Posts” shows a non-clickable card with overlay + “Pending upload”, loading the thumbnail from `file://…`.
- **On connectivity restoration**: The Worker creates the cloud post, then:
    - Writes OwnerUser/<uid>/HousingPost preview.
    - Upserts local cache (`my_posts`) so the preview appears immediately.
    - Deletes `draft_*` rows and draft image files.
    - Fires a system notification “Post uploaded”.

#### Possible antipatterns
- **Blocked Application (CB/PB):** The Create flow could freeze (spinner never ends) when connectivity drops mid-submit; in worst cases, the screen becomes unresponsive and requires an app restart.
- **Stuck Progress Notification:** A foreground “uploading…” notification could remain visible indefinitely if the background job is started offline or crashes and no timeout/cleanup path exists.
- **Lost Content:** Empty amenity lists, blank thumbnails, or hidden “My Posts” entries when offline could make it look like content disappeared, especially if drafts aren’t rendered with a clear state.
- **Non-existent Result Notification:** Users might never learn that their draft was queued (offline) or later uploaded (online). Similarly, failed retries could remain silent, prompting repeated submissions.

#### Caching and retrieving strategy

- **Drafts (form and images):**
    - **Write**: Room tables `draft_posts`, `draft_images`; images copied to `/files/drafts/<draftId>/…`.
    - **Read**: “My Posts” ViewModel combines Room streams of published posts (`my_posts`) and drafts (`draft_posts`), rendering draft cards with `file://` thumbnails.
    - **Eviction**: Worker deletes Room rows and local files after successful upload.
- **Amenities (reference data):**
    - **Online**: fetch from Firestore, then `REPLACE` into Room (`amenities`).
    - **Offline**: read from Room; if cache empty, show a clear offline message.
    - **Refresh**: `LaunchedEffect(isOnline)` in the amenities screen re-fetches and caches when network returns.
- **My Posts (previews):**
    - **Online path**: repository creates OwnerUser preview; UI refresh will pick it up.
    - **Offline path**: Worker, after upload, adds ****OwnerUser preview and `upsert`s local `my_posts` so the item appears instantly without waiting for a pull.
- **Jobs**:
    - Enqueued with `enqueueUniqueWork("uploadDraft:<id>", KEEP, …)` to guarantee idempotency across app restarts and repeated enqueues.

#### Storage type
- **Local**
    - **Local persistent DB (Room)**
        - Tables:
            - `draft_posts`, `draft_images` → drafts & image paths.
            - `amenities` → offline amenity catalog.
            - `my_posts` → cached previews for **My Posts**.
    - **Local files (internal app storage)**
        - `/files/drafts/<draftId>/img_*.jpg` (no external permission needed; removed after upload).
- **Remote**
    - **Firestore**: HousingPost document, subcollections (amenities, pictures, tag), and HousingPost preview.
    - **Cloud Storage (Cloudinary)**: images uploaded from local file URIs.

# Business Questions

## BQ type 1
### Is the average loading time of the map section less than 5 seconds for 80% of the devices?
- **Source Layer:**  User opens MapSearch, and the app records a GA4 event `map_search_loading_time` with parameters such as `time_ms` (map load duration in milliseconds), `device_model` (or GA4 device fields as fallback), and optional context like `network_type` and `app_version`.
- **Ingestion and Integration Layer**: The Android app emits the event through the Firebase/GA4 SDK at “map ready” and includes the parameters described above.  Integration is near real-time; the export to BigQuery uses the GA4 daily sharded tables (`events_YYYYMMDD`).
- **Storage Layer:**  GA4 stores events and auto-exports to BigQuery
- **Processing Layer**:  Transform events in BigQuery: extract `time_ms` and `device_model` from `event_params`, coalesce with GA4 device fields, filter to the last 30 days, and group by device model.  Compute per-device averages of `time_ms`, then compute the share of device models with `avg_time_ms < 5000`
- **Presentation Layer:** Connect Looker Studio to the BigQuery table. In Looker Studio there is a personalized dashboard.


# Multithreading/Concurrency 

# Local Storage

# Caching Strategy

# Functionalities

# ONE-TO-ONE SESSION

ERIC:

# Filters Activity

1. Title

Scenario: User opens the Filters screen to explore available housing tags and perform a filtered search.

2. Event Description

The user launches the Filters screen. The app needs to display the available HousingTags (e.g., house, pet-friendly, vape-free) and allow the user to select filters and trigger a search.

3. System Response With Connectivity

The app fetches all available tags from Firebase.

Tags are displayed in the UI with updated names and icons.

User selection is stored in SharedPreferences.

The app saves the latest search (tags and mode) and tokenizes the result set.

4. System Response Without Connectivity

The app loads the last known tags from the local Room database (persisted from previous sessions).

It restores the user’s last filter selection (tags and mode) from SharedPreferences.

The user can still view and select existing filters even without network access.

5. Local Storage Strategy (with justification)

Mechanism: Room + SharedPreferences
Justification:

Tags are stored in Room because they are structured data (id, name, icon) and rarely change.

The user’s last selection (key–value pairs) is lightweight and fits best in SharedPreferences.

Together, this provides offline-first access and persistent user context between sessions.

6. Caching Strategy (with justification)

Mechanism: FilterResultsCache (in-memory) and Room (persistent cache).
Justification:

The in-memory cache speeds up intra-process navigation between Filters and Results.

Room acts as a long-term cache for offline scenarios (cache-first strategy).

7. Eventual Connectivity Strategy (with justification)

Strategy: Cache-first, fallback to network.
Justification:

Tags don’t change frequently, so serving them from cache improves UX and reduces load times.

When connectivity is restored, the system refreshes tags in the background (non-blocking).

Avoids anti-patterns such as blank views or stuck loaders when offline.

8. MultiThreading Strategy

Implementation: Coroutines (viewModelScope.launch + Dispatchers.IO)
Justification:

Database and network I/O operations are executed on background threads (IO dispatcher).

The main thread only updates the UI, ensuring smooth scrolling and no ANRs.


# Detail Activity

1. Title

Scenario: User opens a Housing Detail page to view full property information.

2. Event Description

The user selects a housing post from Results or Favorites, and the app loads its details (price, amenities, owner info, images).

3. System Response With Connectivity

The detail data is fetched from Firebase.

The UI updates with the retrieved information.

The snapshot (without placeholders) is saved to Room.

The housing ID is marked as recently visited in the local DB.

4. System Response Without Connectivity

The system loads the last saved snapshot of the housing detail from Room.

The user sees the full last-known state of the listing (offline view).

If images were cached, they are also retrieved from the image cache (Glide memory/disk LRU).

5. Local Storage Strategy (with justification)

Mechanism: Room (for detail snapshots) + SharedPreferences (for “last viewed” pointer).
Justification:

Room provides persistent structured data for offline rehydration.

Preferences keep a lightweight reference to the most recently visited item.

This enables an “Offline Detail Viewer” mode.

6. Caching Strategy (with justification)

Mechanism: LruDataCache (in-memory for HousingPosts).
Justification:

Frequently visited listings are cached in memory for instant access.

The LRU eviction policy ensures memory efficiency.

Integrates with Glide’s image cache to avoid redundant network downloads.

7. Eventual Connectivity Strategy (with justification)

Strategy: Cache-first, then network update.
Justification:

The user always sees something immediately (snapshot).

When network returns, the cache and DB are updated silently.

Prevents anti-patterns like empty placeholders or unresponsive UI.

8. MultiThreading Strategy

Implementation: Coroutines in ViewModelScope using Dispatchers.IO for Firebase and Room operations.
Justification:

Fetch and persist asynchronously; UI updates on main thread.

Prevents frame drops and ensures reactive updates via flows or LiveData.


# Report Owner Activity

1. Title

Scenario: User reports a housing owner for inappropriate behavior or content.

2. Event Description

The user opens a form, fills in details (text fields, reasons, attachments), and presses “Submit.” Connectivity may vary during the process.

3. System Response With Connectivity

The form data is validated and uploaded to Firebase.

On success, the local draft file (if it exists) is deleted.

The user receives a confirmation message.

4. System Response Without Connectivity

The form is auto-saved as a JSON draft in internal app storage.

The draft ID and timestamp are saved in SharedPreferences.

When connectivity is restored, the system automatically sends queued reports.

Drafts expire after a defined TTL (time-to-live).

5. Local Storage Strategy (with justification)

Mechanism: Files (JSON drafts) + SharedPreferences + Room queue (optional).
Justification:

Files are ideal for semi-structured user-generated data.

Preferences store the active draft metadata and expiration policy.

An optional Room queue provides reliable retry and delivery tracking.

6. Caching Strategy (with justification)

Mechanism: None for report content (data is transient).
Justification:

Reports are one-time payloads; caching does not improve UX or performance.

Instead, auto-save to file acts as a “local buffer.”

7. Eventual Connectivity Strategy (with justification)

Strategy: Cached-on-network-response + queued retries.
Justification:

Reports are stored locally if offline and sent automatically when connectivity returns.

Avoids data loss and manual re-entry by the user.

Aligns with the “send later” pattern used in email clients and messengers.

8. MultiThreading Strategy

Implementation:

File I/O and Firebase upload run on background coroutines (Dispatchers.IO).

A WorkManager or background service monitors connectivity and retries submissions.
Justification:

Keeps UI responsive while ensuring reliable background delivery of user reports.


# Results Activity

1. Title

Scenario: User views the list of housing previews after applying filters.

2. Event Description

After selecting tags in the Filters Activity, the user navigates to Results. The system displays housing previews (title, rating, price, photo, etc.) matching the selected filters.

3. System Response With Connectivity

Results are fetched from Firebase using the selected tags.

Previews are displayed immediately after retrieval.

The result list is stored locally in Room (HousingPreviewEntity) and tagged with a unique token.

The token is stored in SharedPreferences for future offline rehydration.

4. System Response Without Connectivity

If the app process is still alive: the Results screen uses the in-memory FilterResultsCache.

If relaunched offline: the app retrieves the last token from SharedPreferences and loads the corresponding preview set from Room.

The user can still view the last successful search results.

5. Local Storage Strategy (with justification)

Mechanism: Room + SharedPreferences
Justification:

Room persists structured preview data for offline rehydration.

SharedPreferences holds the token linking the query and stored result set.

This hybrid approach balances data reliability (DB) and lightweight metadata (Prefs).

6. Caching Strategy (with justification)

Mechanism: In-memory FilterResultsCache + persistent Room cache.
Justification:

The in-memory cache is the fastest path when navigating between Activities.

The persistent Room cache enables cold-start recovery offline, improving resilience.

7. Eventual Connectivity Strategy (with justification)

Strategy: Cache-first, fallback to network.
Justification:

When offline, the Results page shows the last saved preview set.

Once connectivity is back, Firebase updates the cache and the UI is refreshed seamlessly.

Prevents user frustration due to empty or stuck result screens.

8. MultiThreading Strategy

Implementation: Coroutines with Dispatchers.IO for database writes/reads and network calls.
Justification:

Reading/writing Room and Firebase I/O run in background threads.

The main thread remains responsive, only receiving updates via LiveData or StateFlow.




### Local Storage Strategies
* Base de datos local
* Archivos locales (para imagenes)
* Preferences (Login, Biometric Login)

### Eventual Conectivity Strategies
* Home (Caching - LRU and Coil), MapSearch(Local Files), Forum(DB) and Saved Visits (DB)
* Filters, Detail|Saved Post, Reviews, owner report
* Owner home, Login, Create Post and Schedule visits  

