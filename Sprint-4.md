# Value Proposition

Our app delivers a personalized, reliable, and student-focused housing platform for Bogota, designed specifically to address the pain points faced by national and international university students seeking accommodation. Students commonly struggle with scattered information, unreliable listings, limited pre-arrival support, and high-risk roommate mismatches. Our solution centralizes verified housing options, provides compatibility tools, and ensures transparent decision-making through reviews, scheduling, and community features.

Unlike broad housing portals or expensive short-term platforms, our app offers:

* Affordable, flexible alternatives to services like Airbnb that require full upfront payment for long-term stays.  
* Student-centric tools such as roommate lifestyle matching, pre-arrival visit scheduling, and tailored recommendations unavailable on competitors like MetroCuadrado.  
* International-student support, enabling planning before arrival through remote booking, detailed previews, and community reviews that reduce uncertainty.  
* Localized expertise, focusing exclusively on Bogota and serving a population not fully covered by global platforms like Amber Student.

This positions our app as the most relevant, affordable, and supportive solution for students relocating to Bogota.

# How Our Features Deliver This Value

Our implemented features directly support the value proposition:

* Detailed listings, reviews, and compatibility attributes reduce the risk of bad housing decisions and prevent roommate conflicts.  
* Map search, filters, and personalized recommendations reduce noise and make the search process efficient and aligned with individual preferences.  
* Visit scheduling and reminder systems streamline the transition for students, especially exchange students preparing logistics before arriving in the country.  
* Forums and community spaces provide localized advice, safety tips, and neighborhood insights from other students.

Together, these features solve the core problem: students can finally find safe, compatible, and realistically priced housing with less uncertainty and less manual searching.

# How Our Data and Business Questions Strengthen the Proposition

The business questions we implemented ensure that the platform remains fast, relevant, and student-driven, reinforcing its value over time:

* Performance analytics for catalog and map loading times ensure smooth experience even for low-end devices, improving accessibility.  
* Filter usage, map interactions, and forum engagement data reveal what students care about most, enabling better recommendations and improved usability.  
* Housing preferences by nationality and tag popularity help personalize the experience for international students and different demographic groups.  
* Rental duration analytics and neighborhood ratings provide transparency and trust, giving students insights about safety, demand, and quality.  
* Visit booking patterns help optimize slot availability and improve convenience for both students and property owners.

This data-driven approach ensures continuous improvement of personalization, reliability, and transparency, which are the core pillars of our value proposition.

# Revenue Model Justification

Our ad-based revenue model aligns well with our audience and mission:

* Students prefer free platforms rather than subscription-based or pay-to-access housing apps.  
* Ads provide sustainable monetization without adding financial burden to users who already face relocation costs.  
* The collected dataset allows for contextual and non-intrusive ads that remain relevant while keeping the experience positive.

This model keeps the app accessible to all students, especially exchange students who usually have limited budgets.

# Final Justification

By combining student-specific features, localized housing insights, data-driven personalization, and a free ad-supported model, our app provides an accessible, supportive, and trustworthy housing discovery experience for students in Bogota. It reduces uncertainty, prevents mismatches, accelerates decision-making, and supports users before, during, and after their move, delivering superior value compared to competing platforms.


#  Micro-optimization

## Kotlin

### Optimization for the owner’s feed

#### General Context

The main screen for the “Owner” user type displays a feed of property listings. Initially, this view had performance issues during fast scrolling, specifically:

- Many large bars in the GPU Profiler (indicating excessive GPU workload)
- Severe overdrawing (pixels drawn multiple times)
- High memory consumption in the Graphics category
- Irregular CPU spikes

The following video demonstrates navigation through this screen, highlighting GPU rendering (bars), overdraw, memory consumption, and CPU utilization. 


https://github.com/user-attachments/assets/fcc81e91-6af5-46e7-abd3-9d9b5bb46f5b

Alternatively, you can also see the video here [Profiling - Owners Feed](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%204/Profiling/Profiling%20-%20Owners%20Feed.mp4)

The optimizations implemented and their impact on performance are documented below.

#### Image Loading and Caching Optimization with Coil

Coil (the image loading library) was configured to limit the size of decoded images and use a multi-level cache system. This can be evidenced in the files `HouseInfoCardOp.kt` (an optimized version of the `HousingInfoCard` component) and `CoilConfiguration.kt`

**Specific code**

```kotlin
AsyncImage(
    model = coil.request.ImageRequest.Builder(context)
        .data(imageUrl)
        .crossfade(150)
        .memoryCacheKey(imageUrl)
        .diskCacheKey(imageUrl)
        .size(800, 600) // Limit the size
        .build()
)
```

**Global cache settings**

```kotlin
.memoryCache {
    MemoryCache.Builder(context)
        .maxSizePercent(0.25) // 25% of RAM
        .build()
}
.diskCache {
    DiskCache.Builder()
        .maxSizeBytes(50 * 1024 * 1024) // 50 MB
        .build()
}
```

When an image is downloaded from Firebase, it can have very large dimensions (for example, 4000×3000 pixels). However, the cards on the screen only need to display it at a much smaller size (approximately 800×600 pixels to look good on HD screens).
By specifying the maximum size, Coil decodes the image directly to that smaller size instead of loading the entire image into memory. This is crucial because:

- A large image takes up a lot of RAM (each pixel uses 4 bytes for ARGB).
- Decoding a large image is a CPU-intensive process.
- The GPU has to process more pixels when rendering the image on screen.

Once Coil decodes an image, it saves it in the device's RAM. This means that when the user scrolls and sees the same card again, the image is already ready in memory and does not need to be:

- Read it from the disc
- Decode it again
- Process the pixels

This is especially important during fast scrolling, where cards can repeatedly enter and exit the screen.

In addition to the RAM cache, Coil saves downloaded images to the device's internal storage. This is beneficial when:

- The user closes and reopens the app.
- The image is removed from the RAM cache due to lack of space

Reading from disk is much faster than downloading from the internet (it does not require a network connection or consume mobile data).

#### Removal of Redundant Layers (Overdrawing Reduction)

Redundant color backgrounds were removed from the component hierarchy:

```kotlin
// HouseInfoCardOp.kt
// Card with transparent background
colors = CardDefaults.cardColors(
    containerColor = androidx.compose.ui.graphics.Color.Transparent
)
```

This was the most that could be done to reduce overdrawing, as the Scaffold that causes all elements of the feed to be drawn one layer later was not removed due to technical issues (it is actually a necessary element in this view, and it would not be appropriate to remove it). 

In addition, the elevation level of the cards was also changed, because the higher they are, the more difficult they are to draw. When there are 4-5 visible cards and the user scrolls quickly, each card needs to re-render its shadow in every frame. Reducing the complexity of the shadow means less load on the GPU per card, multiplied by the number of visible cards. This micro-optimization can be seen in the file `HouseInfoCardOp.kt`

```kotlin
elevation = CardDefaults.cardElevation(2.dp) // Before it was 4.dp
```

#### Optimization of Item Recycling in LazyColumn

In the file `OwnerMainView.kt` the following was done

```kotlin
items(
    items = items,
    key = { it.id },
    contentType = { "housing_card" } //  added
)
```

`LazyColumn` (similar to `RecyclerView`) does not create a view for each item in the list. Instead:

- Create only enough views to fill the visible screen (typically 5-7 cards).
- When the user scrolls and a card leaves the screen, that view is “recycled.”
- The recycled view is reused to display the new card entering from the other side.

With `contentType` Compose knows that all items with `contentType = “housing_card”` have the same structure, so it can keep the existing view, just update the data (text, image, price), and reuse the existing measurements and layouts.

When the user scrolls quickly, many cards enter and exit the screen rapidly. Without efficient recycling, each card that enters requires the entire UI structure to be created, and all this work happens on the main thread (UI thread).

#### Avoiding Unnecessary Recalculations with `derivedStateOf`

In Compose, every time a state changes, all composables that read that state are recomposed (run again). If there are calculations directly within the composable, those calculations are repeated with each recomposition.

On the other hand, `remember` with specific keys (`state.isOnline`, `state.recentlySeen`, `state.defaultTop`) creates a “checkpoint.”. `derivedStateOf` only recalculates when those specific keys change, and if any other part of the `state` changes, the calculation is not executed.

The above was implemented in the file `OwnerMainView.kt`

```kotlin
val listToShow = remember(state.isOnline, state.recentlySeen, state.defaultTop) {
    derivedStateOf {
        if (state.isOnline) {
            state.defaultTop
        } else {
            val recent = state.recentlySeen
            val recentIds = recent.map { it.id }.toSet()
            val filler = state.defaultTop.filter { it.id !in recentIds }
            (recent + filler).take(20)
        }
    }
}.value
```

#### Final result

By implementing the above strategies, the result shown in the following video was achieved.



https://github.com/user-attachments/assets/8ab7bebd-c0b6-4da1-85c2-3d8be057be22


Alternatively, you can also see the video here [Profiling New - Owners Feed](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%204/Profiling/Profiling%20New%20-%20Owners%20Feed.mp4)

GPU rendering improves considerably, as there are no longer so many bars that reach a height above the set threshold. There is also a slightly higher memory consumption, but as this is the first scroll, this makes sense, as the images are being loaded and processed for the first time. In fact, when scrolling up, you can see that the GPU load decreases considerably, as some memory and processing power is sacrificed at the beginning so that the cards can be reused and rendered more efficiently and quickly later on. 

### Optimization for creating a post

#### General Context

The create posts screen (available to owner-type users) allows you to create a property to post on the platform. Initially, this feature had certain performance issues, specifically: 

- The loading time was considerably long
- GPU rendering was not optimal, because when a post was created, the bars showed a large amount of command output
- CPU consumption is considerably high when creating the post.

The following video shows the application's performance before applying micro-optimizations.


https://github.com/user-attachments/assets/f6b62515-3afc-4c52-af9f-62f0b5306714


Alternatively, you can also see the video here [Profiling - Create Post](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%204/Profiling/Profiling%20-%20Create%20Post.mp4)

Optimizations were implemented to improve post loading performance, especially in online flow. The improvements focus on three main areas: efficient image handling, parallel processing, and reduction of redundant calls.

#### Automatic Thumbnail System

A dual imaging system was implemented where each uploaded photo generates two versions:

- **High-resolution version**: For the complete gallery of images in the post
- **Thumbnail version (400x300px)**: For the post `thumbnail` field used in listings and previews.

When an image is uploaded, Cloudinary (the image provider right now) automatically generates a transformed URL that delivers a compressed and resized version. This is achieved by modifying the URL with transformation parameters:

```kotlin
Original: /upload/image.jpg
Thumbnail: /upload/c_thumb,w_400,h_300,q_auto:eco/image.jpg
```

The benefits of this strategy are:

- Faster loading of listings: Thumbnails weigh much less than full images, allowing post listings to load faster.
- Lower data consumption: Users consume less mobile data when browsing post listings.
- Better experience on slow connections: Small images can be downloaded quickly even with slow internet.
- Separation of responsibilities: The thumbnail is for previews, the full images are for detailed viewing.

#### Pre-compression of Images

`ImageCompressor` was created, a utility that processes images before uploading them to the cloud. This compression occurs locally on the user's device.

The compressor performs several steps:

1. Calculate the optimal scale factor: Determine how much to reduce the image without losing visible quality (maximum 1920x1440px).
2. Smart resizing: Reduce resolution only when necessary
3. Compress with JPEG: Applies JPEG compression at 85% quality, balancing size and visual quality.

The benefits of this strategy are:

- Reduced upload time: Smaller files upload much faster, which is especially important on mobile networks.
- Less cloud storage usage: Each image takes up less space in Cloudinary
- Preserves visual quality: 85% JPEG quality is imperceptible to the human eye but significantly reduces file size.

#### Parallel Image Processing

Image uploading was changed from sequential (one after another) to parallel (all simultaneously using coroutines).

Using `async`and `awaitAll()` , all images start uploading at the same time and the system waits for them all to finish.

The benefits of this strategy are:

- Improved user experience: Users wait much less time when creating a post.
- Better use of bandwidth: Use all available upload capacity
- Robust error handling: If one image fails, the others continue and only the failed one is excluded.

#### Tag Name “Cache”

A memory “cache” (`tagNameCache`, which is actually a variable more than a real cache) was implemented to store the names of housing types (House, Apartment, etc.) to avoid repeated queries to Firebase. The first time a tag is selected, its name is queried in Firebase and stored in the cache. The next time that same tag is selected (if the user changes their mind), it is taken directly from the cache without making a new query.

The benefits of this strategy are:

- Fewer calls to Firebase: Reduce the number of billable reads in Firestore
- Better selection experience: Users can switch tags without delays.

#### Dispatcher Optimization

Unnecessary context switches (`withContext(Dispatchers.Main)`) were removed at the end of `createPost` method, as `StateFlow` automatically handles thread switching. `StateFlow` is thread-safe and automatically updates the UI on the main thread when its value is modified, without the need to change it manually.

The benefits of this strategy are:

- Less overhead: Eliminates the cost of switching between threads
- Cleaner code: Less complexity in handling coroutines
- More direct execution: One less operation in the processing chain

#### Final result

By implementing the above elements, the result shown in the following video was achieved.


https://github.com/user-attachments/assets/b466aeb3-6870-4e9f-a916-eba5b817cdbe


Alternatively, you can also see the video here [Profiling New - Create Post](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%204/Profiling/Profiling%20New%20-%20Create%20Post.mp4)

### Optimization for the user’s feed

#### General Context
The MainScreen was exhibiting high levels of overdraw due to several factors: a double Scaffold, the drawing of transparent backgrounds (Color.Transparent), Card elevation shadows, and redundant surrounding padding from Rows and item wrappers. This resulted in the painting of multiple large rectangles (the inner Scaffold background, the outer background, and each Card's background), additional GPU-intensive shadows, and recompositions across a deeper hierarchy. The visible symptoms included the GPU Overdraw indicator showing purple and red areas in the "recently viewed" and "recommended" card sections, and the SearchBar sticking to the status bar after the inner Scaffold was removed.


https://github.com/user-attachments/assets/1f1b7050-379f-4e52-b3fd-d30da7cce860

Alternatively, you can also see the video here [Profiling Before - Home View](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%204/Profiling/Profiling%20-%20HomeView%20-%20Before.mp4)

#### Solution

The following optimizations were implemented to resolve high overdraw levels on the MainScreen.

1. Background Unification
- Action: The nested Scaffold was removed, leaving a single outer Scaffold with its containerColor set to MaterialTheme.colorScheme.background.
- Reason: This eliminates a major source of overdraw where two backgrounds were being painted on top of each other. By establishing a single source for the background, we ensure it's painted only once, reducing redundant rendering operations.
2. Hierarchy Flattening
- Action: The view hierarchy was simplified by removing the inner Scaffold and unnecessary Rows. The layout was refactored to use a direct Column and LazyColumn structure.
- Reason: A deep view hierarchy increases layout complexity and the potential for cascading recompositions. A flatter structure simplifies the layout pass and reduces the work required by the composition engine, leading to better performance.
3. Redundant Background Reduction
- Action: The containerColor for all Card components was changed to Color.Unspecified.
- Reason: By default, Cards draw their own background. Setting the color to Unspecified prevents the GPU from wastefully painting an invisible background layer for each card. This eliminates the overdraw and allows the main Scaffold background to show through.
4. Shadow Removal
- Action: The elevation property on HousingBasicInfoCard and HousingInfoCard was set to 0.dp.
- Reason: Elevation shadows are computationally expensive, as they require a separate drawing pass by the GPU. By setting the elevation to zero, we completely eliminate this shadow-rendering pass, which significantly reduces the GPU workload and improves performance, especially during scrolling.
5. Padding Consolidation
- Action: Padding was removed from individual list items and wrappers. Instead, the contentPadding parameter of the LazyColumn is now used to manage spacing.
- Reason: Applying padding to each item in a list is inefficient. Using LazyColumn's contentPadding defines the overall padding for the scrollable content area once, allowing the layout system to manage this spacing more efficiently for the entire list.
6. Consistent Top Spacing
- Action: The statusBarsPadding() modifier was applied to the root container, and conditional spacing was added after the screen's banner.
- Reason: This ensures that the UI correctly respects the system's status bar insets on all devices. The additional conditional spacing guarantees that content is positioned predictably below the banner, creating a consistent and robust layout.
7. SearchBar Adjustment
- Action: The SearchBar was repositioned to correctly account for the status bar and banner areas.
- Reason: The removal of the inner Scaffold (which previously handled insets) required a manual adjustment of the SearchBar's position. It is now correctly placed below system UI elements, preventing it from being obscured.

#### Results
As a result of these optimizations, the MainScreen experienced a significant improvement in rendering performance. The elimination of overdraw—achieved by unifying backgrounds, flattening the view hierarchy, and removing unnecessary shadows and background colors—drastically reduced the GPU workload. This translates into a smoother, more responsive user experience, especially when scrolling through lists, along with lower battery consumption. Furthermore, consolidating the padding and simplifying the code structure not only fixed visual bugs like the positioning of the SearchBar but also improved the code's maintainability and readability, facilitating future updates.

https://github.com/user-attachments/assets/b8ac88ba-b697-43e8-b67a-a994f48802f9

Alternatively, you can also see the video here [Profiling After - Home View](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%204/Profiling/Profiling%20-%20Home%20View%20-%20After.mp4)


## Flutter

### Optimization for user's interface

### Homepage and detail

Before optimization, the application had significant performance issues affecting user experience. Profiling analysis revealed several critical points:

**Main problems identified:**
- Three red peaks in GPU frames indicating visible jank
- Average of 59 FPS, below the ideal 60 FPS
- Memory peaks reaching 1.1 GB, excessive for a mobile application
- Irregular CPU behavior with sharp fluctuations

Scrolling felt choppy, especially when navigating through property lists, and resource consumption was inefficient.

![GUI bars - Pre](https://github.com/ISIS3510-Group21/Wiki/blob/9426b281fbf7fad54b795ae3cab08c9011e461ba/Sprint%204/Profiling/GUI%20bars%20-%20preoptimizacion%20flutter%20home%20view.png)

![CPU and Memory - Pre](https://github.com/ISIS3510-Group21/Wiki/blob/9426b281fbf7fad54b795ae3cab08c9011e461ba/Sprint%204/Profiling/CPU%20and%20Memory%20-%20preoptimizacion%20flutter%20home%20view.png)

**Inefficient Image Loading**

```dart
// PROBLEM: Images loaded without optimization
Image.network(
  post.pictures.first.photoPath,
  height: 180,
  width: double.infinity,  // No dimension control
  fit: BoxFit.cover,
)
```
This caused 4000x3000 pixel images to be processed for display in 280x180 pixels, a significant waste of memory and processing power.

**Inefficient List Recycling**

Horizontal and vertical lists were not optimized for efficient widget recycling, causing constant rebuilds during scrolling.

```dart
// PROBLEM: Lack of unique keys
ListView.separated(
  itemBuilder: (context, index) {
    return HousingPostCard(
      post: posts[index], 
      // No unique key - inefficient recycling
    );
  },
)
```

### Implemented Solution

**Image Loading Optimization**

The implemented solution was to specify cache dimensions and control exactly how images are loaded and processed.

```dart
// SOLUTION: Optimized images
Image.network(
  post.pictures.first.photoPath,
  height: 180,
  width: 280,  // Specific dimension
  fit: BoxFit.cover,
  cacheWidth: 560,   // 2x for retina displays
  cacheHeight: 360,  // Only what's necessary
)
```
This simple modification reduces memory used by images by approximately 75%, as Flutter now decodes the image directly to the required size instead of loading the full version and then scaling it.

**ListView Recycling Improvement**

Unique keys were added and list configuration was improved for efficient recycling.

```dart
// SOLUTION: Optimized recycling
ListView.separated(
  key: PageStorageKey('recommended_rail'),
  itemBuilder: (context, index) {
    return HousingPostCard(
      key: ValueKey(posts[index].id),  // Unique key
      post: posts[index],
    );
  },
)
```

### Results Obtained

![GUI bars - Post](https://github.com/ISIS3510-Group21/Wiki/blob/9426b281fbf7fad54b795ae3cab08c9011e461ba/Sprint%204/Profiling/GUI%20bars%20-%20postoptimizacion%20flutter%20home%20view.png)

![CPU and Memory - Post](https://github.com/ISIS3510-Group21/Wiki/blob/9426b281fbf7fad54b795ae3cab08c9011e461ba/Sprint%204/Profiling/CPU%20and%20Memory%20-%20postoptimizacion%20flutter%20home%20view.png)

**Graphics Performance Improvement**

- **Stable frames:** Reduction from 3 red peaks to just 1
- **Consistent 60 FPS:** Improved performance average
- **Reduced frame times:** Blue bars are lower and more consistent

**Memory Optimization**

- **42% reduction** in maximum memory usage (from 1.1GB to 640MB)
- **More stable behavior** without extreme peaks
- **Better management** of garbage collection

**CPU Stability**

- **Smooth pattern:** Stable "hills" replace abrupt peaks
- **Consistent utilization:** Better distribution of processing load
- **Less main thread work:** More efficient operations

### Results

The implemented optimizations demonstrate how relatively simple code changes can have a dramatic impact on Flutter application performance. The combination of efficient image loading, proper widget recycling, and proactive memory management resulted in a faster, more stable, and efficient application.

The key to success was identifying specific bottlenecks through profiling and applying targeted solutions rather than generic optimizations. This approach ensured that each change had a measurable impact on the end user experience.


### Target View Profiling — Performance Evaluation

Before optimization, the application required profiling to understand how the target view behaved under real usage. Using Flutter DevTools, a performance session was recorded to capture:

- FPS behavior  
- CPU activity  
- Memory usage  
- UI rendering performance  

**Main findings identified during profiling:**
- Occasional red peaks in the frame rendering timeline, indicating UI jank  
- FPS slightly fluctuating instead of maintaining a stable 60 FPS  
- Memory usage showing visible peaks during navigation and UI rebuilding  
- CPU activity with sharp variations when interacting with the view  

During interaction with the target screen, small stutters were noticeable, especially when triggering widget rebuilds or performing scroll actions within the view.

![Memory - Login](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%204/Profiling/Flutter%20-%20LoginPage%20Memory%20-%20Before.png)
![GUI - Login](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%204/Profiling/Flutter%20-%20LoginPage%20Performance%20-%20Before.png)
### Inefficient UI Rendering During Interaction

The recorded session showed moments where the UI was performing unnecessary rebuilds, causing additional layout and paint operations. This occurred mainly because the view triggered expensive updates when interacting with dynamic components, lists, or animations.

```dart
// PROBLEM: Frequent rebuilds caused by non-optimized widgets
Widget build(BuildContext context) {
  return Column(
    children: [
      Text(_controller.text), // Rebuilds on every change
      Expanded(
        child: ListView.builder(
          itemCount: items.length,
          itemBuilder: (_, index) {
            return SomeCard(item: items[index]);
            // Missing keys and rebuild optimizations
          },
        ),
      ),
    ],
  );
}
```

This caused extra work on the main thread, increasing the rendering time per frame and contributing to frame drops in the profiler.

### Uncontrolled State Updates

State changes in the view triggered full-widget-tree rebuilds, which increased CPU load and contributed to performance spikes.

```dart
// PROBLEM: setState triggers full rebuild of parent widget
onChanged: (value) {
  setState(() {
    _controller.text = value;
  });
}
```

When combined with lists, interactive widgets, or animations, this became a bottleneck during the profiling session.

### Implemented Improvements

### Widget Rebuild Optimization

State updates were isolated so that only the necessary components would rebuild, reducing CPU overhead.

```dart
// SOLUTION: Rebuild only what is necessary
ValueListenableBuilder(
  valueListenable: textNotifier,
  builder: (_, value, __) {
    return Text(value);
  },
);
```

This reduced layout and paint costs and improved frame stability.

### List Optimization and Key Assignment

ListView configuration was updated to support proper recycling and avoid unnecessary rebuilds.

```dart
// SOLUTION: Optimized list recycling
ListView.builder(
  key: const PageStorageKey('optimized_list'),
  itemCount: items.length,
  itemBuilder: (_, index) {
    return SomeCard(
      key: ValueKey(items[index].id),
      item: items[index],
    );
  },
);
```
This made scrolling smoother and more predictable during the profiling session.

### Results Obtained

![Memory - Login](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%204/Profiling/Flutter%20-%20LoginPage%20Performance%20-%20After.png)
![GUI - Login](https://github.com/ISIS3510-Group21/Wiki/blob/main/Sprint%204/Profiling/Flutter%20-%20LoginPage%20Memory%20-%20After.png)

### Graphics Performance Improvement
- Fewer jank peaks and more consistent rendering  
- Frame rate closer to a stable 60 FPS  
- Lower render and layout times on the timeline  

### Memory Behavior
- More stable memory curve  
- Fewer abrupt spikes during navigation  
- Improved GC patterns due to more efficient widget rebuilding  

### CPU Stability
- Smoother CPU usage with fewer sharp spikes  
- Reduced workload on the main thread  
- Better distribution of operations across frames  

### Conclusion

The profiling session revealed specific rendering and rebuild bottlenecks that impacted performance. By addressing state management, widget rebuilding, and list optimization, the application achieved smoother FPS, more stable CPU activity, and better memory behavior.

This demonstrates the importance of targeted optimizations based on profiling rather than guessing, ensuring measurable improvements in user experience.

# Functionalities implemented

## Sprint 2 


| # | Feature | View | Description |
|---|----------|------|--------------|
| 1 | Create Post | Create Post Page | Form to create a new housing post | 
| 2 | Search Filters | Search View | Window that allows searching posts using tag filters |
| 3 | Map Search | Map Search Page | Map that uses your location and marks nearby housing posts | 
| 4 | Detail Post | Detail Post Page | Displays detailed information about the post, such as images, roommates, amenities, neighborhood, etc. |
| 5 | User Authentication (Login & Register) | Login Page / Register Page | Login and registration forms for user authentication within the app | 
| 6 | Recommended For You / Recently Viewed Posts | Home Page | Shows a recommendation section based on user preferences and a section for recently viewed posts | 


## Sprint 3

| # | Feature | View | Description | 
|---|----------|------|--------------|
| 1 | Book Visits | Visits View | Displays schedule were student users can book visits for a particular housing| 
| 2 | Filter Recommendation Notification | Notification | Notification that suggets a filter according to the user preferences|
| 3 | Forum | Forum View | Displays forum threads about topics that are of interest to the student users |
| 4 | View Profile | Profile View |Displays the information of the profile of  a user |
| 5 | Biometric Login | Login Page / Register Page |Biometric login and register with fingerprint |
| 6 | Saved Posts | My Posts View | Allows users to save and see their saved housing posts |
| 7 | Reset Password | Forgot Password View | Through email verification a user can re-establish their password|
| 8 | Owner Main Feed | Home Owner View | Owners can see their post they have created|
| 9 | Recommendation of Price and Description | Create Post View | Owners can get automatic recommendation of what price and description set for their Housing Post|
| 10 | Recommend Housing Post for Nationality | Notification | Students can get Notifications with recommendations of Housing Post depending on their nationality|

## Sprint 4

| # | Feature | View | Description |
|---|----------|------|--------------|
| 1 | See Scheduled Visits | See Visits View | Displays scheduled visits of users|
| 2 | See group visits | See Visits View Owner | Displays scheduled visits of users for a housing a owner has from the owner perspective|
| 3 | Housing Detail Owner | Detail Owner View | Displays the detail of a housing from owner perspective|
| 4 | Visit Detail | Visit Detail View | Displays the detail of a visit with the feedback of users|
| 5 | Comment Section | Comment  View | Displays the comments and ratings of a housing post|
| 6 | Report a user | Report  View | Displays the forms to report a user due to innapropiate behaviour|
| 7 | Chat with owner | Chat View | Chat with the owner and user|
| 8 | Create forum posts | Create Forum Post View | Create new forum posts in an existing thread or a new one |
| 9 | Rate a visit | Rate Visit View | Rate a visit made to a property by the user |
| 10 | Update profile | Update Profile View | Update basic user data |

# Business Questions

## Sprint 2

### Is the average loading time of the main catalog for 80% of devices < 2s? (BQ type 1)

** Implemented by:** Juan Pablo Baldion

### Which filters are used most often by users? (BQ type 2)

** Implemented by:** Eric Alarcon Dolynko

- **Source Layer:**  
  Each Filter in the app has a `label` field indicating the name of the filter associated with it and it is unique.

- **Ingestion & Integration Layer:**  
  When filters are selected or toggled, they are stored in Firestore, through events that are triggered by each one of this interactions.

- **Storage Layer:**  
  The filters id and names are stored in a BigQuery table  with fields such as `id` and `filter name`.

- **Processing Layer:**  
  In BigQuery, a simple count of the events triggered in a period of time of 2 months will get us the information we desire.

- **Presentation Layer:**  
  Looker Studio connects directly to the aggregated BigQuery view.  
  Visualization: **Bar Chart**  
  - *Dimension:* Tag Name  
  - *Metric:* Count of users that searched the Tag


### Which category of housing do users of a specific nationality prefer? (BQ type *)

**Implemented by:** Maria Jose Amorocho

- **Source Layer:**  
  Each Housing Post in the app has a `tag` field which shows the type of housing it is.

- **Ingestion & Integration Layer:**  
  When a user enters to the detail of a post it displays an event that is stored in firestore which registers the tag of the housing post.
  Firestore is continuously synced into BigQuery 

- **Storage Layer:**  
  The raw housing posts are stored in a BigQuery table  with fields such as `tagAssociated`, 'nationality' of the user.

- **Processing Layer:**  
  In BigQuery, a count of the amount of events grouped by tagAssociated is performed, with prior select from nationality.

- **Presentation Layer:**  
  Looker Studio connects directly to the aggregated BigQuery view.  
  Visualization: **Bar Chart**  
  - *Dimension:* Type of Housing with users of the Nationality specified
  - *Metric:* Count Tags Associated.

### How long does it take for the owner to rent out their property after posting it? (BQ type *)

**Implemented by:** Jhoan Sanchez

- **Source Layer:**  
  Each Housing Post in the app has a `creationDate` field (Datetime), a `closureDate` field (DateTime), and `status` (Which is 'rented' when the post is rent out).

- **Ingestion & Integration Layer:**  
  When posts are created or updated, they are stored in Firestore.  
  Firestore is continuously synced into BigQuery using CloudEvents once a day at 1:05 a.m. by Cloud Scheduler.

- **Storage Layer:**  
  The raw housing posts are stored in a BigQuery table (e.g., `firestore_sync.HousingPost`) with fields such as `creationDate`, `closureDate` and `status`.

- **Processing Layer:**  
  In BigQuery, a new table called is `firestore_sync.HousingPost_delta`created which only contains the post that are rented, and calculates `delta_hours`, `delta_days` and `rental_period_category`.

- **Presentation Layer:**  
  Looker Studio connects directly to the aggregated BigQuery view.  
  Visualization: **Bar Chart**  
  - *Dimension:* Rental Period Category 
  - *Metric:* Count Housing Post

## Sprint 3

### Is the average loading time of the map section less than 5 seconds for 80% of the devices? (BQ type 1)

** Implemented by:** Maria Jose Amorocho

- **Source Layer:**  
  User opens MapSearch, and the app records a GA4 event `map_search_loading_time` with parameters such as `time_ms` (map load duration in milliseconds), `device_model` (or GA4 device fields as fallback), and optional context like `network_type` and `app_version`.

- **Ingestion and Integration Layer**: 
The Android app emits the event through the Firebase/GA4 SDK at “map ready” and includes the parameters described above.  Integration is near real-time; the export to BigQuery uses the GA4 daily sharded tables (`events_YYYYMMDD`).

- **Storage Layer:**  
GA4 stores events and auto-exports to BigQuery

- **Processing Layer**:  
Transform events in BigQuery: extract `time_ms` and `device_model` from `event_params`, coalesce with GA4 device fields, filter to the last 30 days, and group by device model.  Compute per-device averages of `time_ms`, then compute the share of device models with `avg_time_ms < 5000`

- **Presentation Layer:** 
Connect Looker Studio to the BigQuery table. In Looker Studio there is a personalized dashboard.

### Which are the most common housing tags of a Housing Posts that users of a given nationality save? (BQ Type 2)

**Implemented by:** Eric Alarcon Dolynko

- **Source Layer:** 
App fires GA4 event `post_saved` when a user saves a listing with params: `post_id`, `post_type` (house|room|apartment|cabin), optional `price_tier`, and context (`network_type`, `app_version`). Nationality from GA4 user property `user_nationality`; if missing, joinable user key for later enrichment.

- **Ingestion & Integration Layer:** 
Android emits `post_saved` via GA4 SDK on state change to “saved.” Events land near-real time in GA4 and auto-export daily to BigQuery `events_YYYYMMDD`. (Optional) nightly export of `profiles.users(user_key, nationality)`.

- **Storage Layer:** 
GA4 standard export tables in BigQuery; optional `profiles.users` table for nationality backfill; optional `dim.post_types` for taxonomy.

- **Processing Layer:** 
In BigQuery (last 30 days): extract `post_type` from `event_params`; derive `nationality = COALESCE(user_properties.user_nationality, profiles.users.nationality)` via left join on user key; aggregate `COUNT(*) AS saved_count` by `nationality, post_type`; compute `saved_share = saved_count / SUM(saved_count) OVER (PARTITION BY nationality)`.

- **Presentation Layer:** 
Looker Studio dashboard over the BQ view/table with filters (date range, nationality, post type) and visuals (stacked bar of shares by nationality, table `nationality | post_type | saved_count | saved_share`, optional trend).

### How many clicks does the user make in the forum section of the application? (BQ type 3)

**Implemented by:** Juan Pablo Baldion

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

### How many users click on the search by map section per day? (BQ type 3)

** Implemented by:** Camilo Inoue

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


### Which neighborhood is the best rated? (BQ type *)

**Implemented by:** Jhoan Sanchez

- **Source Layer:**  
  Each Housing Post in the app has a `rating` field (numeric user rating) and an `address` field that includes the neighborhood name.

- **Ingestion & Integration Layer:**  
  When posts are created or updated, they are stored in Firestore.  
  Firestore is continuously synced into BigQuery using CloudEvents once a day at 1:00 a.m. by Cloud Scheduler.

- **Storage Layer:**  
  The raw housing posts are stored in a BigQuery table (e.g., `firestore_sync.HousingPost`) with fields such as `rating` and `address`.

- **Processing Layer:**  
  In BigQuery, a simple aggregation groups housing posts by neighborhood and calculates the **average rating** per neighborhood.  
  Records with missing rating or neighborhood values are excluded automatically in the transformation.

- **Presentation Layer:**  
  Looker Studio connects directly to the aggregated BigQuery view.  
  Visualization: **Bar Chart**  
  - *Dimension:* Neighborhood  
  - *Metric:* Average Rating

## Sprint 4

### In which time slot do students book visits more often? (BQ Type 2)

**Implemented by:** Maria Jose Amorocho

- **Source Layer:**  
  In the Schedule Visit, each visit has a booking slot associated, with their id and the visit they are associated with.

- **Ingestion & Integration Layer:**  
  When a booking slot is selected an event is triggered with the information of the id and the time of the slot.
  Firestore is continuously synced into BigQuery.

- **Storage Layer:**  
  The raw booking slots are saved in Big Query in a table that stores the id and the time of the slot selected.

- **Processing Layer:**  
  In Big Query a simple count grouped by the diferent time of slot is performed 

- **Presentation Layer:**  
  Looker Studio connects directly to the BigQuery view.  
  Visualization: **Bar Graph**  
  - *Dimension:* Time Slot
  - *Metric:* Count

### Which are the best rated areas of bogotá according to their housing post? (BQ Type 2)

**Implemented by:** Eric Alarcon Dolynko

- **Source Layer:**  
  In the Detail of a Housing Post there are fields of Location and rating associated.

- **Ingestion & Integration Layer:**  
  The information of a Detail of a Housing Post is updated real time according to different ratings that are being associated and it is stored in Firestore.Firestore is continuously synced into BigQuery.

- **Storage Layer:**  
  The raw Housing post relevant informatino such as the location and rating are stored in a table in big query.

- **Processing Layer:**  
  In Big Query a groupby by range of location of the different houses and then an average of the rating of each house that fulfill the criteria of location is performed.

- **Presentation Layer:**  
  Looker Studio connects directly to the BigQuery view.  
  Visualization: **Bar Graph**  
  - *Dimension:* Area
  - *Metric:* Average Rating

### How much rating have the most expensive posts? (BQ Type *)

**Implemented by:** Jhoan Sanchez

- **Source Layer:**  
  Each Housing Post in the app has a `rating` field (numeric user rating) and an `price` field.

- **Ingestion & Integration Layer:**  
  When posts are created or updated, they are stored in Firestore.  
  Firestore is continuously synced into BigQuery using CloudEvents once a day at 1:00 a.m. by Cloud Scheduler.

- **Storage Layer:**  
  The raw housing posts are stored in a BigQuery table (e.g., `firestore_sync.HousingPost`) with fields such as `rating` and `price`.

- **Presentation Layer:**  
  Looker Studio connects directly to the BigQuery view.  
  Visualization: **Scatter Plot**  
  - *Dimension:* Price  
  - *Metric:* Rating

### Which category has the highest number of posts published in the forum? (BQ Type 3)

**Implemented by:** Juan Pablo Baldion

**Justification:** 
This Business Question seeks to identify the forum category in which users post the most, in order to understand which topics generate the most participation and how activity is distributed within the platform. With this information, it is possible to evaluate the relevance of current categories, detect areas that require reorganization or strengthening, orient content strategies toward the real interests of the community, and allocate moderation resources in proportion to demand. In addition, it allows us to monitor the impact of new categories or recent adjustments, providing an objective basis for decisions regarding this feature and optimization of the user experience.

* **Source Layer:**
  When a user publishes a new post in the forum, the application triggers a Firebase Analytics event (e.g., `forum_post_created`) that includes parameters such as `category_name` (indicating the forum category where the post was created) and `thread_title`. Each event represents a single post creation.

* **Ingestion and Integration Layer:**
  The Android app emits the event through the Firebase Events API at the moment the post is successfully created. These events are ingested in near real time into and automatically exported to BigQuery via the native Firebase export pipeline. The exported rows appear in the sharded tables (`events_YYYYMMDD`) with associated metadata such as `event_timestamp`, `event_name`, and event parameters.

* **Storage Layer:**
  Firebase Events stores all event data and performs automatic daily exports to BigQuery. The BigQuery dataset maintains event-level granularity, preserving parameters such as `category_name` for later aggregation and analysis.

* **Processing Layer:**
  In BigQuery, the pipeline extracts the `category_name` parameter from the `event_params` array and groups events by category and date. Aggregations compute the total number of posts created per category (`COUNT(*)`) and identify the category with the highest volume within a selected period. Additional metrics, such as trends over time or relative percentage of contributions per category, can be derived to support insights into user engagement.

* **Presentation Layer:**
  Looker Studio connects to the processed BigQuery view, displaying visualizations such as bar charts showing the number of posts per category and a trend line of post creation over time. Filters like date range and category selection allow stakeholders to analyze category performance and identify which areas of the forum attract the most user participation.


# Eventual Connectivity Strategies

These strategies ensure that the app behaves smoothly under unstable or absent connectivity, prioritizing user experience while keeping data reasonably fresh.

## Core Principles

- **Cache-first for critical interactions**:  
  Local data is used to render screens immediately, avoiding UI blocking when the network is slow or unavailable.

- **Cache, fallback to network**:  
  When full data isn't available, the UI falls back to partial or minimal representations so the app remains functional instead of breaking.

- **Opportunistic reconnection**:  
  When connectivity returns, background refreshes sync the data without requiring user actions.

- **Progressive retrieval chain**:  
  Data is resolved through a fast-to-slow hierarchy (memory → lightweight storage → persistent storage → network).  
  This ensures the fastest possible response while still allowing freshness when the network is present.

## Kotlin Implementation

- **Filter / list views**:  
  Start from local caches to show data instantly. When the network becomes available, refresh silently in the background.

- **Results or stored selections**:  
  Rehydrate lists or selections from small local tokens. If offline and no valid local combination exists, fall back to reduced previews to preserve continuity.

- **Detail views**:  
  Attempt retrieval through a multi-layer cache chain before hitting the network.  
  If the device is offline and no layer contains the required data, use a safe placeholder to maintain context.

## Flutter Implementation

- **Filters / Recommendations**:  
  A consistent cache-first approach with a lightweight connectivity indicator.  
  Background refresh keeps results reasonably up-to-date whenever the network is available.

- **Detail views**:  
  Resolve data through a progressive chain (in-memory → lightweight storage → local DB → network).  
  If all layers miss, use a simplified placeholder instead of showing an empty or error state.

## Why This Strategy Works

- Ensures **responsiveness** regardless of connectivity state.  
- Prevents **broken screens** during sudden network drops.  
- Preserves **perceived consistency**, as data updates smoothly once online.  
- Scales well thanks to the layered retrieval model.  
- Intuitive for both users and teams: start with what’s available locally, enhance when possible.

# Multi-threading Strategies

These strategies ensure smooth user experience by keeping the UI thread light, delegating heavy work to background execution, and maintaining data consistency without blocking interactions.

## Core Principles

- **Keep the UI thread clean**:  
  All expensive operations (disk, database, parsing, network) should be moved off the main thread to avoid jank or frame drops.

- **Background persistence after success**:  
  After fetching fresh data, background "write-behind" ensures the local cache stays updated without interrupting the user.

- **Structured concurrency**:  
  Use predictable execution models (coroutines / isolates) to avoid race conditions, maintain readability, and enforce clear cancellation boundaries.

- **Parallelizable where helpful, sequential where necessary**:  
  Some tasks (mapping, preloading, caching) benefit from parallel execution, while data integrity tasks are kept sequential to avoid inconsistencies.

## Kotlin Implementation

- **Coroutines with clear dispatcher separation**:  
  I/O work runs on `Dispatchers.IO` while UI updates run on `Dispatchers.Main`.  
  This keeps rendering smooth while still allowing concurrent data operations.

- **Write-behind caching**:  
  After a successful network call, updates to local storage (preferences, caches, DB) are performed asynchronously, preventing UI stalls.

- **Chained background tasks**:  
  In flows like resolving tags → fetching results → persisting data, nested coroutines allow each step to run in the right context while remaining structured and cancelable.

## Flutter Implementation

- **Async/await with isolates for heavy work**:  
  Dart’s async model handles lightweight concurrency, while `compute` or custom isolates offload expensive operations (disk I/O, DB queries, parsing) away from the main isolate.

- **Non-blocking write-behind**:  
  After successful network fetches, updates to SharedPreferences, Hive, or sqflite occur in the background to maintain responsiveness.

## Why This Strategy Works

- Ensures **zero jank** by isolating heavy work from the UI thread.  
- Improves **responsiveness** as data operations happen concurrently.  
- Maintains **consistency** without blocking user interactions.  
- Scales cleanly: background layers can grow (caches, DBs, complex parsing) without breaking UI performance.  
- Reduces errors by using structured, predictable concurrency instead of

# Caching Strategies

These strategies ensure fast loading, smooth navigation, and resilience during offline or slow-network conditions by combining multiple cache layers with different scopes and lifecycles.

## Core Principles

- **Use fast, in-memory caches for immediate responsiveness**:  
  Frequently accessed data (recent details, screens, or results) should be stored in memory so screens open instantly without recomputation or re-fetching.

- **Store essential data for cold-starts**:  
  Persist small but meaningful data subsets that allow the app to launch with usable content even when offline.

- **Match cache type to data volatility**:  
  Highly dynamic data uses short-lived caches (MRU), while more stable data benefits from LRU or persistent layers.

- **Layered fallback model**:  
  If high-speed caches miss, fall back through progressively deeper caches (memory → lightweight storage → disk → network).  
  This guarantees both speed and correctness.

- **Graceful behavior during offline states**:  
  When no cache entry exists, the UI provides a safe fallback (e.g., placeholder image or minimal data card) instead of breaking.

## Kotlin Implementation

- **Memory LRU for larger objects**:  
  A capped memory budget stores results and detail states, ensuring fast revisits while preventing uncontrolled memory growth.

- **MRU for recency-based navigation**:  
  The last viewed detail screens (e.g., the most recent 20) are kept for instant back-and-forth navigation.

- **Lightweight maps for auto-updating views**:  
  Fast, mutable in-memory structures store frequently changing view-level data without needing disk reads.

- **Persistent MRU for cold starts**:  
  A small set of frequently used combinations is stored on disk so that offline startup still shows meaningful content.

- **Image caching with automatic offline fallback**:  
  Memory and disk layers speed up rendering, and when offline the app uses a guaranteed local resource placeholder.

## Flutter Implementation

- **MRU for fast screen revisits**:  
  Recently viewed detail screens are kept in memory to avoid reloading or recomputing state.

- **Layered image caching**:  
  Memory+disk caches ensure smooth scrolling and view transitions; local fallback images prevent blank UI when offline.

## Why This Strategy Works

- Keeps the app **fast and responsive**, even on slow networks.  
- Ensures **offline resilience** by having meaningful data ready at startup.  
- Provides **consistent behavior** through predictable fallback layers.  
- Optimizes memory usage through controlled cache sizes and eviction policies.  
- Scales well: new cache layers can be added without breaking the model.

# Ethics Video
Due its size it was uploaded outside github:

[Youtube](https://youtu.be/phU0kZRoAtU)

[Onedrive](https://uniandes-my.sharepoint.com/:v:/g/personal/js_sanchezs12_uniandes_edu_co/IQCKgr-0F3yMQaKcSezyWwUUATIhQf_QSq8aG73PmiAGHLc?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=95hFXD)


