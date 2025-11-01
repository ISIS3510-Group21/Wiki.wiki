# Eventual Connectivity Strategies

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

### Scenario: EV-MAP-002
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

<hr/>

### Scenario: EV-FilterView-007

#### Title: Eventual Connectivity when opening the Filter view

#### Scenario Description

When the user opens the Filter view, the app needs to immediately display available tags and their current selection state. If connectivity is present, it refreshes tags in the background, if not, it restores the last known tag snapshot and selection from local storage. The connectivity banner reflects the current network status.

#### System Response 

**With Connectivity**

* Load tags from the remote repository on a background dispatcher, map to UI chips, and render.
* Persist a fresh snapshot of tags and the current selection to SharedPreferences asynchronously.
* Hide the connectivity banner.

**Without Connectivity**

* Hydrate immediately from SharedPreferences: render cached tag chips and restore the last selection.
* Search UI stays enabled only if the restored selection is non-empty.
* Show the connectivity banner.

#### Possible Antipatterns

* Stale filters if cache isn’t refreshed for long periods.
* Main-thread I/O causing jank when reading/writing preferences.
* Double fetching after configuration changes if load isn’t idempotent.

#### Caching and Retreiving Strategy

* Cache-first: render from SharedPreferences (cached chips + last selection), then opportunistically refresh from network when online.
* Write-behind: after a successful remote refresh, snapshot tags and selection back to preferences.
* Connectivity-aware UI: banner reflects online/offline; cached UI renders regardless.

#### Storage Type

* Local: SharedPreferences (FilterPrefs) for tag snapshots (minimal fields) and last selection (ordered ids).
* Remote: Firestore/REST via HousingTagRepository (read-only for this screen).

<hr/>

### Scenario: EV-Filter Search Results-008

#### Title: Eventual Connectivity when showing Filter search results

#### Scenario Description: When the user taps Search, the app disables the button, shows a spinner, and queries previews that match the selected tags. After rendering results, it computes a token for the combination, persists the token and preview list for offline reuse, and re-enables the button. If the user later returns offline, the screen can rehydrate the last results instantly from local cache.

#### System Response 

**With Connectivity**
* On Search tap, disable the Search button and show a spinner (`isSearching = true`).
* Fetch previews on a background dispatcher; render results on success.
* In parallel, compute a combination token (ordered tag ids + mode), store it in ResultsPrefs, persist the combination → previews in a Hive JSON file (MRU up to 10), and cache it in an in-memory LRU.
* Re-enable the Search button (spinner off).

**Without Connectivity**

* Attempt rehydration via the last results token from ResultsPrefs.
* If the combination exists in Hive/LRU, render those previews.
* If it does not exist and still offline, render a fallback of 5 previews from Hive (using a default drawable image when `photoUrl` is missing).
* Show the connectivity banner.

#### Possible Antipatterns

* Repeated requests due to multiple taps while loading (mitigated by disabling the button).
* Disk I/O on the main thread when saving to Hive (mitigated with Dispatchers.IO).
* Unbounded RAM if combinations accumulate (mitigated with LRU + Hive cap of 10 combinations).

#### Caching and Retreiving Strategy

* In-memory LRU (1/8 process memory): key = token, value = list of previews; fastest when the process is alive.
* Hive (file-backed MRU capped to 10 combos): durable across app restarts for cold-start offline.
* Token pointer: ResultsPrefs stores the last used token for quick rehydration.
* Fallback: if offline and the requested combo is absent, show 5 previews from persisted Hive; use `android.resource://<pkg>/drawable/sample_house` when `photoUrl` is null.

#### Storage Type

**Local**:

  * ResultsPrefs (SharedPreferences) → last results token.
  * Hive JSON file (`results_hive.json`) → { token → [PreviewDto] } MRU-capped to 10.
  * In-memory LRU (`LruCacheProvider<String, List<PreviewCardUi>>`).
* Remote: Firestore/REST search endpoints via repositories.

<hr/>

### Scenario: EV-Housing Detail-009

#### Title: Eventual Connectivity when loading a Housing Post Detail

#### Scenario Description:

When the user opens a listing’s Detail, the app resolves content using a cache-first chain: it first tries recent in-memory entries, then a Room snapshot, and finally the network if available. The view updates as soon as any source returns data, persists a fresh snapshot on success, and shows a generic placeholder if offline with no cached data, while the connectivity banner communicates network status.

#### System Response 

**With Connectivity**

* Show/hide the connectivity banner accordingly.
* Resolve detail via: (1) MRU memory (last 20 visited), (2) Room snapshot, then (3) network fetch on `Dispatchers.IO`.
* On success, update UI, refresh MRU + LRU caches, and upsert a compact snapshot into Room for offline reuse.

**Without Connectivity**

* Render immediately from MRU; if missing, fall back to the Room snapshot.
* If neither is available, render a generic placeholder state (no crashes or blank screens).
* Keep the connectivity banner visible.

#### Possible Antipatterns

* Blank screens offline without cache (mitigated with a generic placeholder).
* Excessive memory usage (mitigated with MRU cap = 20 and LRU sized to 1/8 of memory).
* Stale details shown too long (mitigated by opportunistic refresh and optional `updatedAtMs` staleness checks).

#### Caching and Retreiving Strategy

* Cache-first chain: MRU (screen-scoped) → LRU (VM-scoped) → Room → Network.
* Write-through: after a network hit, refresh MRU + LRU and upsert a minimal UI snapshot to Room (lists serialized to JSON).
* Images rely on the image loader’s memory/disk cache; when absent offline, keep UI placeholders.

#### Storage Type

*Local*:

  * Room (`DetailSnapshotEntity` + DAO + AppDatabase) for the minimal detail snapshot (title, rating, price label, address, owner, lists as JSON, coords, status, `updatedAtMs`).
  * MRU cache (`RecentDetailCache`, non-singleton, max 20 entries).
  * LRU cache (`LruCacheProvider<String, DetailHousingUiState>`, default 1/8 memory).
* Remote: Firestore/REST via HousingPostRepository and related use cases.


### Scenario ID: EV-FORUM-010
#### Title: Eventual Connectivity in ForumListing View

#### Event Description:
When the user opens the ForumListingView, the app displays a list of discussion topics called ThreadForum, each represented as an expandable card. These topics are stored persistently in the local Room database, ensuring that the list of forums remains available even in offline conditions.

Upon tapping a topic, the app dynamically loads the posts associated with that thread. In normal connectivity scenarios, these posts are fetched from the remote Firebase database and temporarily stored in an in-memory LRUCache, allowing fast access to recently viewed posts without overloading local storage.

If the user is offline, the app retrieves and displays only the locally stored ThreadForum topics. Attempts to expand a topic will first query the LRUCache to check if its posts were recently viewed during a previous session. If present, those posts are displayed immediately; if not, the app shows a message indicating that posts cannot be loaded while offline.

System Response:

**With connectivity:**

* Fetch ThreadForum topics from Firebase and update the local Room database.
* Display updated list of topics.
* When a topic is expanded, load associated posts from Firebase.
* Store recently viewed posts in the in-memory LRUCache for quick retrieval.

**Without connectivity:**

* Load ThreadForum topics from the local Room database.
* Disable remote synchronization or post fetching.
* If a topic’s posts exist in the LRUCache (from the current session), display them.
* Otherwise, show an offline notice (“Posts unavailable offline”).
* Display an offline indicator to inform the user of limited functionality.

**Possible Connectivity Antipatterns:**

* Lost Content – Lost Functionality (LF): If the app allows tapping a topic while offline but doesn’t handle missing posts gracefully (e.g., shows an empty space), the user may think the view is broken.
* Lost Content – Blank Data (BD): Failing to load cached topics from Room could result in a blank screen instead of displaying stored data.
* Non-informative Message – Generic Message (GM): Using a vague “Error loading posts” instead of a clear “Offline mode: posts unavailable” reduces usability.

**Caching and Retrieval Strategy:**
The ForumListingView implements a two-layer caching system:
1. Persistent Cache (Room): Stores ThreadForum topics locally for offline access.
2. Volatile Cache (LRUCache): Temporarily stores posts loaded for recently expanded topics during the current session.

**Synchronization Workflow:**
* On startup or when the view is revisited, the app checks for connectivity.
* If online, it refreshes the list of ThreadForums from Firebase and updates the local Room database.
* The LRUCache is repopulated as the user interacts with threads.
* On reconnection, any changes or new posts are synchronized automatically.

**Storage Type:**
* Local Persistent: Room Database (ThreadForum metadata).
* Local Volatile: Kotlin LRUCache (recently viewed posts).
* Remote: Firebase Firestore (ThreadForum and post data).

**Stored Data Type:**
* ThreadForum: ID, title, description, last update timestamp.
* Posts (cached): Post ID, content, author, timestamp, ThreadForum ID (only cached temporarily).

### Scenario ID: EV-VISITS-012
#### Title: Eventual Connectivity in VisitsView

#### Event Description:
When the user navigates to the VisitsView, the app displays the list of scheduled property visits, which can have one of three states: pending, completed, or missed. These records are primarily fetched from the remote Firebase database, but the view implements eventual connectivity support — meaning that while the system relies on an active connection for updates, it temporarily retains recent data to maintain usability if connectivity is lost.

During the session, the app stores the retrieved visits in an in-memory cache implemented using an ArrayMap, indexed by visit ID. If the user loses connection after the data has been loaded, the VisitsView continues to display the cached visits. However, no new synchronization or remote updates occur until connectivity is restored.

#### System Response:

**With connectivity:**

* The app retrieves the user’s visit records (pending, completed, and missed) from Firebase.
* Data is stored temporarily in the ArrayMap cache.
* The UI displays all visit categories and updates them automatically when changes are detected in the backend.

**Without connectivity (eventual mode):**

* The system uses the data stored in the ArrayMap from the last successful fetch.
* No new queries are made to Firebase until reconnection.
* The user can still browse previously loaded visits, but actions requiring synchronization (e.g., cancel, reschedule) are disabled or queued.
* A visual indicator informs the user that the app is in offline or limited connectivity mode.

**Possible Connectivity Antipatterns:**

* Lost Content – Blank Data (BD): If the cache is empty and the app doesn’t show a fallback message, the screen may appear blank.
* Lost Updates – Stale Data (SD): Cached visits may become outdated if the user remains offline for long periods and no refresh occurs upon reconnection.
* Non-informative Message – Generic Message (GM): Displaying a vague “Error loading visits” instead of a clear “Offline: showing cached data” can confuse users.

**Caching and Retrieval Strategy:**
The VisitsView uses an in-memory caching strategy with an ArrayMap structure for fast access and minimal overhead.

* When connected, Firebase data is fetched and the cache is repopulated.
* When offline, the ArrayMap serves as the temporary data source.
* On reconnection, the cache is refreshed from Firebase automatically.

Unlike other views, this caching mechanism does not persist data across app restarts, as the ArrayMap resides in volatile memory. This approach is sufficient for short-term disconnections but not for prolonged offline usage.

**Storage Type:**

* Local Volatile: ArrayMap cache (temporary storage).
* Remote: Firebase Firestore (authoritative data source).

**Stored Data Type:**

* Visit ID, property ID, user ID, scheduled date/time, visit status (pending, completed, missed), and optional property metadata (address, image URL).

# Functionalities

## Kotlin

Consider the following functionalities that were implemented in Sprint 2 and Sprint 3

1. Recommended For You (In the Home View, Students can see posts that the app recommends according to their history)
2. Recently Seen (In the Home View, Students can see their recently seen housing posts)
3. Filter By Tags (Students can filter Housing Posts according to customized tags)
4. Detail of Housing Posts (Students can see the Detail of Housing Posts)
5. Map Search (Students can search for Housings that are near their location, or a custom location they decide)
6. Book Visits (Students may book visits for a certain Housing Post)
7. Filter Recommendation Notification (Students can receive notifications of top trending filters)
8. Forum (Students can access to a forum of common topics regarding their situation)
9. Profile (Students and Owners can see their profile)
10. Saved Posts (Students can see their saved Housing Posts)
11. Authentication (Students and Owners need to login with user and password, and create a new account)
12. Biometric Login (Students and Owners can associate their accounts with their fingerprint so they can access through biometrics)
13. Forget Password (Students and Owners can change their password if they forget)
14. Owners Main Feed (Owners can see their post they have created)
15. Create Post (Owners can create a new Post)
16. Recommendation of Price and Description (Owners can get automatic recommendation of what price and description set for their Housing Post)
17. Recommend Housing Post for Nationality (Students can get Notifications with recommendations of Housing Post depending on their nationality)

## Flutter

1. Recommended For You (In the Home View, Students can see posts that the app recommends according to their history)
2. Recently Seen (In the Home View, Students can see their recently seen housing posts)
3. Filter By Tags (Students can filter Housing Posts according to customized tags)
4. Detail of Housing Posts (Students can see the Detail of Housing Posts)
5. Map Search (Students can search for Housings that are near their location, or a custom location they decide)
6. Profile (Students and Owners can see their profile)
7. Authentication (Students and Owners need to login with user and password)
8. Register (Students and Owners need to register with user and password)
9. Create Post (Owners can create a new Post)

# Business Questions

## BQ type 1
### Is the average loading time of the map section less than 5 seconds for 80% of the devices?
- **Source Layer:**  User opens MapSearch, and the app records a GA4 event `map_search_loading_time` with parameters such as `time_ms` (map load duration in milliseconds), `device_model` (or GA4 device fields as fallback), and optional context like `network_type` and `app_version`.
- **Ingestion and Integration Layer**: The Android app emits the event through the Firebase/GA4 SDK at “map ready” and includes the parameters described above.  Integration is near real-time; the export to BigQuery uses the GA4 daily sharded tables (`events_YYYYMMDD`).
- **Storage Layer:**  GA4 stores events and auto-exports to BigQuery
- **Processing Layer**:  Transform events in BigQuery: extract `time_ms` and `device_model` from `event_params`, coalesce with GA4 device fields, filter to the last 30 days, and group by device model.  Compute per-device averages of `time_ms`, then compute the share of device models with `avg_time_ms < 5000`
- **Presentation Layer:** Connect Looker Studio to the BigQuery table. In Looker Studio there is a personalized dashboard.

## BQ type 2  
### Which are the most common housing tags of a Housing Posts that users of a given nationality save?

- **Source Layer:** App fires GA4 event `post_saved` when a user saves a listing with params: `post_id`, `post_type` (house|room|apartment|cabin), optional `price_tier`, and context (`network_type`, `app_version`). Nationality from GA4 user property `user_nationality`; if missing, joinable user key for later enrichment.
- **Ingestion & Integration Layer:** Android emits `post_saved` via GA4 SDK on state change to “saved.” Events land near-real time in GA4 and auto-export daily to BigQuery `events_YYYYMMDD`. (Optional) nightly export of `profiles.users(user_key, nationality)`.
- **Storage Layer:** GA4 standard export tables in BigQuery; optional `profiles.users` table for nationality backfill; optional `dim.post_types` for taxonomy.
- **Processing Layer:** In BigQuery (last 30 days): extract `post_type` from `event_params`; derive `nationality = COALESCE(user_properties.user_nationality, profiles.users.nationality)` via left join on user key; aggregate `COUNT(*) AS saved_count` by `nationality, post_type`; compute `saved_share = saved_count / SUM(saved_count) OVER (PARTITION BY nationality)`.
- **Presentation Layer:** Looker Studio dashboard over the BQ view/table with filters (date range, nationality, post type) and visuals (stacked bar of shares by nationality, table `nationality | post_type | saved_count | saved_share`, optional trend).

## BQ type 3

### How many clicks does the user make in the forum section of the application?

* **Source Layer:**
  When a user clicks on any thread within the forum section of the app, the application logs a Firebase Analytics event named `forum_thread_click`.
  This event includes the parameter `thread_title`, which identifies the thread that was clicked.

* **Ingestion and Integration Layer:**
  The Android app emits the event through the Firebase/GA4 SDK at the moment the user interacts with a forum thread.
  These events are collected in real time and automatically exported to BigQuery via the native GA4–BigQuery integration.
  Each record in the GA4 sharded tables (`events_YYYYMMDD`) represents one click interaction and includes metadata such as `event_timestamp`, `user_pseudo_id`, and the event parameter `thread_title`.

* **Storage Layer:**
  GA4 stores all raw analytics events and performs daily automatic exports to BigQuery under the Firebase project’s linked dataset.
  The exported tables retain event-level granularity, allowing aggregation by date and thread.

* **Processing Layer:**
  In BigQuery, the events are queried and transformed by extracting the parameter `thread_title` from the `event_params` array.
  Data is grouped by `event_date` and `thread_title` to calculate:

  * Total clicks per thread per day (`COUNT(*)`)
  * Overall clicks across all threads for a given period (`SUM(clicks_per_thread)`)
    This enables both daily and cumulative views of forum engagement.

* **Presentation Layer:**
  Looker Studio connects directly to the processed BigQuery view.
  The dashboard displays:

  * A daily trend chart showing total forum clicks over time.
  * A table or bar chart showing clicks per `thread_title`, highlighting the most popular threads.
    Filters allow selection by date range and thread title for performance evaluation of the forum feature.


### How many users click on the search by map section per day?

* **Source Layer:**  
  When a user taps the *“Search by Map”* section within the app, the application logs a Firebase Analytics event named `search_by_map_click`.  
  This event doesn’t require additional parameters, since each event directly represents a user interaction with the map-based search feature.

* **Ingestion and Integration Layer:**  
  The Flutter app triggers the event through the Firebase/GA4 SDK as soon as the user clicks the *Search by Map* button.  
  These events are sent in real time to Firebase Analytics and automatically exported to BigQuery via the native GA4–BigQuery integration.  
  Each record in the GA4 sharded tables (`events_YYYYMMDD`) represents one interaction and contains metadata such as `event_timestamp`, `user_pseudo_id`, and the event name `search_by_map_click`.

* **Storage Layer:**  
  GA4 stores all raw interaction events and performs daily exports to BigQuery in the linked Firebase project dataset.  
  The exported tables preserve event-level detail, allowing the identification of each unique click and user across days.

* **Processing Layer:**  
  In BigQuery, the `search_by_map_click` events are queried by extracting relevant fields from the `events_*` tables.  
  The data is grouped by `event_date` and `user_pseudo_id` to count **how many unique users** interact with the map search each day:  

  * Daily unique users → `COUNT(DISTINCT user_pseudo_id)` per `event_date`  
  * Optional: Total number of clicks → `COUNT(*)` per `event_date`  

  This produces a clear view of daily engagement with the “Search by Map” functionality.

* **Presentation Layer:**  
  Looker Studio connects directly to the processed BigQuery view.  
  The dashboard displays:

  * A time series chart showing the number of unique users who clicked *Search by Map* per day.  
  * Optionally, a comparison chart between total clicks and unique users to visualize repeated usage patterns.  
  * Date filters to analyze trends over specific periods.


## BQ type *
### Which neighborhood is the best rated?

- **Source Layer:**  
  Each Housing Post in the app has a `rating` field (numeric user rating) and an `address` field that includes the neighborhood name.

- **Ingestion & Integration Layer:**  
  When posts are created or updated, they are stored in Firestore.  
  Firestore is continuously synced into BigQuery using the Firebase → BigQuery automatic export connector (no manual ETL).

- **Storage Layer:**  
  The raw housing posts are stored in a BigQuery table (e.g., `firestore.HousingPost`) with fields such as `rating` and `address`.

- **Processing Layer:**  
  In BigQuery, a simple aggregation groups housing posts by neighborhood and calculates the **average rating** per neighborhood.  
  Records with missing rating or neighborhood values are excluded automatically in the transformation.

- **Presentation Layer:**  
  Looker Studio connects directly to the aggregated BigQuery view.  
  Visualization: **Bar Chart**  
  - *Dimension:* Neighborhood  
  - *Metric:* Average Rating  
  - Optional filters: price range, property type.

# Eventual Connectivity
## Kotlin

1. Filter: Cache-first from SharedPreferences; NetworkMonitor banner; opportunistic online refresh.  
2. Results: Rehydrate via token (ResultsPrefs → Hive/LRU); if offline and combo missing, fallback to 5 previews.  
3. Detail: Chain MRU → LRU → Room → Network; if offline without cache, show generic placeholder.

## Flutter
1. Filter: Cache-first (SharedPreferences) + NetworkMonitor banner + opportunistic refresh
2. Recommended: Cache-first (SharedPreferences) + NetworkMonitor banner + opportunistic refresh
3. Detail: MRU (in-memory) → LRU (Hive) → Local DB (sqflite) → Network ; if offline without cache, show generic placeholder.

# Local Storage
## Kotlin

1. SharedPreferences (FilterPrefs): tag snapshot + last selection.  
2. SharedPreferences (ResultsPrefs): last combo token.  
3. Hive (JSON file): up to 10 combos → list of previews.  
4. Room (DetailSnapshotEntity): minimal Detail snapshot for offline.

## Flutter
1. SharedPreferences (FilterPrefs): stores the tag snapshot + the user's last selected filters.
2. SharedPreferences (UserPrefs): stores the ids of the last recommended posts.
3. Hive (JSON Cache): list of previews for offline mode.
4. sqflite (DetailSnapshot): stores a minimal detail snapshot to display when offline.

# Multithreading / Concurrency
## Kotlin

1. Coroutines with `Dispatchers.IO` for I/O (prefs, Hive, Room, network) and Main for UI.
2. Async write-behind after successful network (save selection, combos, snapshots).
3. Nested coroutines IO↔Main in ResultsFromTagNames (map tags → fetch → persist).

## Flutter
1. Dart async/await + compute/isolates: Use compute or background isolates for I/O (prefs, Hive, sqflite, network) and keep UI work on the main isolate.
2. Async write-behind after network success: After a successful fetch, update SharedPreferences / Hive / sqflite in the background without blocking the UI.

# Caching Strategy
## Kotlin

1. LRU (1/8 memory): Results combos and Detail states in VM.  
2. MRU (last 20): recently viewed Detail screens (screen scope).  
3. ArrayMap (Auto-update): screen of visits historically scheduled by a user.
4. Hive MRU (cap 10): persisted combos for cold-start offline.  
5. Image loader cache (Coil/Glide): memory+disk; offline fallback `android.resource://.../sample_house`.

## Flutter

1. MRU (last 20): recently viewed Detail screens (screen scope).
2. Image loader cache (Coil/Glide): memory+disk; offline fallback `android.resource://.../sample_house`.

# Ethics Video
Due its size it was uploaded outside github:

[Youtube](https://youtu.be/PWzytFnqVgQ)

[Onedrive](https://uniandes-my.sharepoint.com/:v:/g/personal/js_sanchezs12_uniandes_edu_co/ETIF5miBELtEidH16YiDEKgBHuZIggn4_TKbmTjtaZECxg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=QL35KG)