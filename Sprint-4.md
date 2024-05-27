# Introduction
Welcome to our documentation for Sprint 4! In this update, we're showcasing the enhancements and new features that have been integrated into our application. This sprint, we've concentrated on micro-optimizations to boost performance and have introduced new functionalities that enhance user interactions and app usability. Our efforts focus on efficient data handling and innovative user interface improvements. Here you will find the technical advancements and user-centric features we've implemented! As per the previous sprints, all of our repositories were managed using the following [Git Workflow Guidelines](https://github.com/ISIS3510-202410-Team23/Backend/wiki/Git-Workflow). Finally, we underscore the ethical implications guiding our actions in the ethics video.

# Table of contents 
1. [Value Proposition](#value-proposition)
2. [Micro-Optimization Strategies](#micro-optimization-strategies)
   1. [Flutter MOs](#flutter-mos)
   2. [Swift MOs](#swift-mos)
3. [List of Implemented Features](#list-of-implemented-features)
   1. [Eventual Connectivity Strategies](#eventual-connectivity-strategies)
   2. [Caching Strategies](#caching-strategies)
   3. [Multi/Threading/Concurrency-Strategies](#multi-threadingconcurrency-strategies)
   4. [Local Storage Strategies](#local-storeage-strategies)
4. [New Views implemented](#new-views-implemented)
   1. [Settings](#settings)
   2. [Review Reporting](#review-reporting)
   3. [Bug Reporting](#bug-reporting)
   4. [User's Reviews](#users-reviews)
5. [Selected Business Questions](#selected-business-questions) 
   1. [Type 1: App's Telemetry](#type-1-apps-telemetry) 
   2. [Type 2: Direct User Improvement](#type-2-direct-user-improvement)
   3. [Type 3: New or Deprecated/Updated Features](#type-3-new-or-deprecatedupdated-features)
   4. [Type 4: Benefits from Data](#type-4-benefits-from-data)
   5. [Type *: Combination of Types](#type--combination-of-types)
6. [Ethics Video](#ethics-video)
7. [Application Releases & APKs](#application-releases--apks)

# Value Proposition
Our application empowers students to effortlessly share and discover new dining spots around campus through authentic reviews. Browsing allows students to swiftly access details like price, distance, and food categories, tailored to their preferences. We simplify your rating experience by categorizing your meal and providing key insights on waiting time, price, cleanliness, and food quality. We expect to provide a platform that will allow members of the university to share their gastronomical experiences near campus with other members of the community. This community-driven approach will allow users to see others' opinions regarding the options around campus and use this as an input to find a place that suits their preferences.

We are aware that there are several apps such as Apparta and Google Maps that also offer users review functionality. On one hand, Apparta is an application that focuses on allowing its users to reserve a table at restaurants with the added value of a discount. Additionally, Google Maps also offers the option to review restaurants that are registered within the app. This feature allows users to rate and leave a comment about the place they will eat. On the other hand, Foodbook wants to provide a complete catalog of the gastronomical offer near campus and allow members of the university to make reviews. Our main differentiating factor lies in the contents of the catalog. Apparta and Google Maps usually post locations that are formalized restaurants, but the university is full of informal places and options that deliver food near the campus. These informal options tend to be overlooked or are hard to come by, and our app will be a platform to improve the visibility of several “hidden gems”.

Our smart feature, a For You page which recommends users spots based on their reviews and ratings, adds value because it personalizes each user's experience based on their tastes. It's a feature very common in social media apps today like Instagram and TikTok. We hope this feature encourages users to try new restaurants without feeling like they are going way out of their comfort zone. Our context-aware feature, which sends a notification when a user is on-campus during lunch time (12-2pm) as a reminder to use the app and review where they ate, adds value because it incites the user to use the app. Drafting of spot reviews allows users to leave a review unfinished and choose to save it in local storage. This draft can be used to re-fill in data if they choose to make a new review, providing convenience and flexibility. The Bookmarks View + Functionality lets users bookmark their favorite spots and see them in the Bookmarks Tab. The chosen ones are saved in local storage (just the IDs) and the details are saved in cache, enhancing user experience by allowing quick access to preferred dining spots.

A dedicated view for showing profile-related data and a sign-out button improves user navigation and account management, providing a centralized location for personal data and account settings. The settings view lets users determine which notifications they wish to receive, including setting the frequency of review reminder notifications, offering users control over their notification preferences. Review reporting allows users to report reviews they deem unfit for the platform, ensuring community quality and trust by maintaining the integrity and reliability of the reviews. Bug reporting enables users to send the team bug reports when they encounter issues in the application and save these as drafts, facilitating better app maintenance and user support. The hot categories widget on the Browse page shows users the most reviewed categories in the past week, helping users stay informed about trending dining categories. Lastly, users can see the reviews they have left from their profile, providing a personal review history and allowing users to track their dining experiences and reference past reviews. These features collectively enhance the overall user experience by providing more control, convenience, and relevant information, ensuring that Foodbook remains a valuable tool for discovering and sharing dining spots around campus.

[Back to top](#table-of-contents)

# Micro-Optimization Strategies
In this sprint, we focused on implementing micro-optimization strategies to enhance the performance of our mobile applications on both Flutter and Swift platforms. These optimizations are designed to address specific performance bottlenecks identified through user feedback and testing, such as reducing unnecessary UI redraws, streamlining data access, and refining logging practices. By optimizing these key areas, we aim to improve app responsiveness, reduce resource consumption, and ensure smoother user experiences, thereby making our applications faster, more efficient, and easier to maintain.

## Flutter MOs
### Reduced Re-painting within the Restaurant Cards
In our ongoing efforts to enhance app performance and user experience, we identified unnecessary re-paintings within the restaurant card widgets. We observed that various elements, such as image containers and category section backgrounds, were being repainted with the color white multiple times, which was redundant and inefficient. To address this, we removed extraneous repaints and optimized the background colors to reduce memory consumption and improve rendering speeds. 

**Changes made:** <br>

<a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/78000303/72912fd9-8764-4662-879a-ac104941f5ae"> <img alt="changes-mo-1-flutter" width="600" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/78000303/72912fd9-8764-4662-879a-ac104941f5ae"> </a>

Regarding our first microoptimization, we noticed that there were several repaints of the color white in the display of restaurant cards on several widgets within this. The first example is above when the container for images display is set to white (on line 39). Which was removed.

<a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/78000303/f1c3922a-a0b8-4c66-8c43-4cd423f79bca"> <img alt="changes2-mo-1-flutter" width="600" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/78000303/f1c3922a-a0b8-4c66-8c43-4cd423f79bca"> </a>

The second repaint observed in this widget was in the images_display widget and it is in the box decoration, where again, this widget is repainted white (line 82).

<a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/78000303/edb798a3-e66b-4b82-bada-bdcc89906d3c"> <img alt="changes3-mo-1-flutter" width="600" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/78000303/edb798a3-e66b-4b82-bada-bdcc89906d3c"> </a>

The change, after removal of dead code and the MO, is as follows:

<a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/78000303/14bf75cf-5c1a-41e5-b0be-8fbdd95fb6fb"> <img alt="changes4-mo-1-flutter" width="600" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/78000303/14bf75cf-5c1a-41e5-b0be-8fbdd95fb6fb"> </a>

The third repaint is seen in line 24 if the category section widget where the background is a color very similar to the white, which was elected to be changed in order to reduce memory consumption.

<a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/78000303/77a2aead-d6b0-4e1e-ae90-d1a97c971c38"> <img alt="changes5-mo-1-flutter" width="600" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/78000303/77a2aead-d6b0-4e1e-ae90-d1a97c971c38"> </a> <br>
<a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/78000303/20af9977-f71d-4a47-9c92-8514ecb8e9c9"> <img alt="changes6-mo-1-flutter" width="600" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/78000303/20af9977-f71d-4a47-9c92-8514ecb8e9c9"> </a>


**Before MO:** <br>
In order to understand our baseline of resource consumption we ran the app and this is the memory consumption for the app view.

<a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/78000303/e54d2595-fdd3-4440-9e1c-50e09bf03a55"> <img alt="before-mo-1-flutter" width="800" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/78000303/e54d2595-fdd3-4440-9e1c-50e09bf03a55"> </a>

**After MO:** <br>
 

<a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/78000303/dac57b71-414d-459c-bb9a-ff75b9ff9471"> <img alt="before-mo-1-flutter" width="800" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/78000303/dac57b71-414d-459c-bb9a-ff75b9ff9471"> </a>

As we can see in the previous image the memory consumption now dropped 12 MB and while scrolling (gaps betwween events)there are no Garbage Collector Calls, which means our Browse view has good memory management strategies. (every event is a Reload for each change shown previously)
Note: if you click on the images you can view a larger version of them

### Optimizing Access and Logging in Repository Files
By implementing key optimizations in how our Flutter app accesses Firestore and manages debug logs, we aimed to streamline operations and improve overall app performance. These changes not only reduce the overhead associated with data management but also ensure that our logs remain clear and meaningful, facilitating easier debugging and maintenance. This section details the modifications we made to optimize Firestore instance usage and refine our logging strategy.

**Changes made:** <br>

<a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/78111596/357875d1-678e-473e-8163-6c853097eabc"> <img alt="changes1-mo-2-flutter" width="600" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/78111596/357875d1-678e-473e-8163-6c853097eabc"> </a>

<a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/78111596/e01a778d-5229-4854-9698-d38c103b888f"> <img alt="changes2-mo-2-flutter" width="600" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/78111596/e01a778d-5229-4854-9698-d38c103b888f"> </a>

In our Flutter app's Data/Repository, we have implemented optimizations to enhance performance and reduce unnecessary overhead. Originally, each method accessed Firestore by creating a new instance (FirebaseFirestore.instance). We've refactored this by initializing a single Firestore instance at the start of the repository, which is then reused across all methods. This change reduces the creation of redundant objects and minimizes the setup time for database operations, leading to faster execution and less memory usage. This was done for all the repository files (Spots, Reviews, Bugs, etc.)

<a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/78111596/8164694b-6383-4987-be58-f5e34a446585"> <img alt="changes3-mo-2-flutter" width="600" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/78111596/8164694b-6383-4987-be58-f5e34a446585"> </a>

The other change made was made after understading our application originally contained numerous print statements scattered throughout the Repository files, which were intended for debugging purposes. These statements, while useful during development, can lead to performance degradation and cluttered log output in production. To address this, we've made the following adjustments:

- *Removal of unnecessary print statements*: We audited our debug statements and removed those that were redundant or not critical for error tracking or debugging.
- *Conditional logging with kDebugMode*: For the remaining debug statements, we wrapped them in a check for kDebugMode. This ensures that logging only occurs during development sessions and is disabled in production builds, thus preserving performance and cleanliness of the log files.

<a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/78111596/f51fa13c-8432-4a64-a4c6-15951ae22df9"> <img alt="changes4-mo-2-flutter" width="600" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/78111596/f51fa13c-8432-4a64-a4c6-15951ae22df9"> </a>


**Before MO:** <br>

Each repository method created a new FirebaseFirestore instance, leading to redundant instantiation and excessive resource consumption. Simultaneously, the codebase was cluttered with uncontrolled print statements for debugging that were executed in both development and production environments. This resulted in increased latency for database operations and potential I/O bottlenecks from excessive log output, which could degrade app performance.

<a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/78111596/983e2cb7-d676-4611-a3a4-439fd2c0ad67"> <img alt="before-mo-2-flutter" width="800" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/78111596/983e2cb7-d676-4611-a3a4-439fd2c0ad67"> </a>

Initially, the performance timeline showed a recurrent pattern of jank frames (marked in red) during each fetch of restaurant cards or spot details. This was evident from the frequent spikes in frame rendering times, which exceeded the 16ms threshold needed to maintain a smooth 60 FPS, causing noticeable lag in the user interface. The average FPS during these operations was around 45, indicating suboptimal performance.

**After MO:** <br>

We implemented a single FirebaseFirestore instance creation at the beginning of all repository methods, significantly reducing instantiation overhead and improving the efficiency of database operations. In tandem, we refined our debugging approach by removing unnecessary print statements and incorporating conditional logging with kDebugMode. This ensures that debug logs are only active during development, leading to cleaner log management and preventing performance issues in production. These optimizations have streamlined our application's resource management and operational efficiency, enhancing both developer experience and app performance.

<a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/78111596/1137f9e4-7d87-44d9-a835-2ab220752aaf"> <img alt="after-mo-2-flutter" width="800" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/78111596/1137f9e4-7d87-44d9-a835-2ab220752aaf"> </a>

The after scenario shows an initial load time with frame time spikes peaking at 27ms, similar to the before scenario, but crucially, these settle down once the initial setup is complete. The average frame rate after the initial jank phase stabilizes at around 60 FPS, providing a much smoother user experience during interactions such as scrolling through restaurant listings or loading spot details.

This optimization effectively minimizes the workload on the main thread during runtime operations, ensuring that the UI remains responsive and fluid. By reducing the redundancy in Firestore instance creation, we not only enhance performance but also decrease the potential for memory leaks and increase the overall stability of the application.


Note: if you click on the images you can view a larger version of them

### Use of Const on Widgets 
In our continuous efforts to optimize our Flutter app's performance, a significant change was made in the way we define widgets. By making strategic use of Dart's const keyword, we are able to significantly improve our app's rendering process. Here's a breakdown of what changes were made and their impact on the application's performance metrics.

**Changes made:** <br>

We introduced the use of const in defining our stateless widgets, specifically in high-traffic areas of our app such as the login confirmation page. The modification involves changing instances where widgets are re-created on each build to a constant declaration, which ensures that Flutter does not rebuild these widgets if they have not changed. This is highlighted in the login screen's navigation logic, where const was added to the widget's which values are not going to change during the instantiation, preventing unnecessary rebuilds.

<a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/78111596/d7816f8b-7501-4430-9260-5d310d41440d"> <img alt="changes-mo-3-flutter" width="600" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/78111596/d7816f8b-7501-4430-9260-5d310d41440d"> </a>

**Before MO:** <br>

- Frame Rendering Time: Prior to the optimization, frame rendering times during typical user interactions such as navigating through the login confirmation could spike to a maximum of 279 ms per frame, with an average around 8.1 ms/frame. This often led to janky animations and a sluggish user experience, especially evident during the login process.
- Jank Instances: Frequent janking was observed, as the Flutter frames graph indicated high variability and peak frame times that substantially exceeded the ideal 16ms threshold for smooth animations.

<a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/78111596/d1657a4d-f8eb-414f-b587-bd0a45a13004"> <img alt="before-mo-3-flutter" width="800" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/78111596/d1657a4d-f8eb-414f-b587-bd0a45a13004"> </a>

**After MO:** <br>

- Frame Rendering Time: With the introduction of const, the rendering process has become more efficient. The maximum frame rendering time was significantly reduced, only peaking at about 42.3 ms in the worst case, which is a substantial improvement over the pre-optimization figures. The average frame time settled at a much lower rate of about 3 ms/frame.
- Jank Instances: The jank instances were markedly reduced, contributing to a smoother user experience. The overall frame rate stability improved, ensuring smoother transitions and interactions across the app.

<a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/78111596/110e2c8e-e613-42c3-a7e1-ee01ff9a8f8b"> <img alt="after-mo-3-flutter" width="800" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/78111596/110e2c8e-e613-42c3-a7e1-ee01ff9a8f8b"> </a>

These changes are visually represented in the performance overlays, where the reduction in high variability and peak frame times can be clearly observed post-optimization. The application of const effectively reduces the workload on Flutter's rendering engine by avoiding unnecessary rebuilds of widgets that do not change state, thereby optimizing memory usage and improving performance.

Note: if you click on the images you can view a larger version of them

## Swift MOs
### Indexed Loops
This MO aimed to change every use of a ForEach loop to an index loop. In total, 10 out 24 loops where changed to indexed (some where already indexed, some had to remain the same). 

**Changes made:** <br>

One example of the changes made can be found in the [UserReviewsView.swift](https://github.com/ISIS3510-202410-Team23/SwiftApp/blob/main/FoodBookApp/UI/Views/UserReviews/UserReviewsView.swift#L50) file. Even though the reserved word `ForEach` is still being used, the logic behind is changed.

- **Before MO:** 
  ```swift
  ForEach(model.userReviews, id: \.self) { review in
     ReviewCard(review: review, userId: username)
  }
  ```

- **After MO:**
  ```swift
  ForEach(model.userReviews.indices, id: \.self) { index in
     let review = model.userReviews[index]
     ReviewCard(review: review, userId: username)
  }
  ```

To test how this improved performance, the Time Profiling tool was used, and the testing scenario involved launching the app, creating a review and then checking it was uploaded. Note how the time in seconds spent for each thread was slightly decreased.

**Before MO:** <br>

<a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/54dbc77a-4b08-445a-b886-f742a9d652f9"> <img alt="mo-1-swift" width="800" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/54dbc77a-4b08-445a-b886-f742a9d652f9"> </a>

**After MO:** <br>

<a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/22eb6319-e393-4658-b2d9-a6babadff763"> <img alt="after-mo-1-swift" width="800" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/22eb6319-e393-4658-b2d9-a6babadff763"> </a>

Note: if you click on the images you can view a larger version of them

### Optimized fetching with TaskGroups

This MO is aimed at changing the logic of fetching in reviews for a spot. Instead of being serial, this is done using `TaskGroups` where each `Task` has the responsibility of fetching a review given it's snapshot. From a user's perspective this significantly reduced the loading time in Spots with more reviews.

**Changes made**

1. **Refactored Query Execution:**
   
   - **Before MO:**
     
     ```swift
     for reviewRef in spot.reviewData.userReviews {
            let review = try await self.getReview(ref: reviewRef)
            reviews.append(review)
        }
     ```
   
   - **After MO:**
     
     ```swift
     // Use a task group to fetch reviews concurrently
        try await withThrowingTaskGroup(of: Review.self) { group in
            for reviewRef in spot.reviewData.userReviews {
                group.addTask {
                    return try await self.getReview(ref: reviewRef)
                }
            }
     
            // Collect all reviews
            for try await review in group {
                reviews.append(review)
            }
        }
     ```


Take a look at the changes in the stack weight (ms) before and after the optimization, we can see that the time spent on the `getSpotById` function which is the called of `getReview` has reduced.

**BEFORE**

<a href="https://github.com/ISIS3510-202410-Team23/SwiftApp/assets/61592394/aa259dfd-cc42-440f-984b-ee39ec6f5c55">
<img src="https://github.com/ISIS3510-202410-Team23/SwiftApp/assets/61592394/aa259dfd-cc42-440f-984b-ee39ec6f5c55" alt="mo-2-swift" width="800">
</a>

**AFTER**

<a href="https://github.com/ISIS3510-202410-Team23/SwiftApp/assets/61592394/15af41bd-fa2d-4538-a8aa-24cda2361bf6">
<img src="https://github.com/ISIS3510-202410-Team23/SwiftApp/assets/61592394/15af41bd-fa2d-4538-a8aa-24cda2361bf6" alt="mo-2-swift" width="800">
</a>


Note: if you click on the images you can view a larger version of them

### Resolving memory leaks

The logic for some of the fetching functions was separated to address and fix memory leaks. This improvement ensures more efficient memory management and reduces potential performance issues in the application. This is achieved by handling errors, separating chained processes and overall refactoring for improvement.

**Changes made:** 

The following changes can be found inside the Review Service Adapter.

1. **Refactored Query Execution:**
   - **Before MO:** 
     ```swift
     let snapshot = try await collection.whereField("user", isEqualTo: ["id": username, "name": name]).getDocuments()
     ```
     The query was executed and the `snapshot` obtained in a single step, which could lead to leaks.
   - **After MO:** 
     ```swift
     let query = collection.whereField("user", isEqualTo: ["id": username, "name": name])
     let snapshot = try await query.getDocuments()
     ```
     The query is now created and executed in separate steps, ensuring clearer management of the query execution.

2. **Separation of concerns:**
   - **Old Approach:**
     ```swift
     var snapshot = try await query.getDocuments()
     var userReviews: [Review] = []
     ```
     Variables were declared with a broader scope than necessary.
   - **After MO:**
     ```swift
     var userReviews: [Review] = []
     do {
         let snapshot = try await query.getDocuments()
     }
     ```
     Variables are now scoped within the `do` block, ensuring they are released promptly after use.

3. **Error Handling:**
   - **After MO:**
     ```swift
     do {
         let snapshot = try await query.getDocuments()
         // Process documents
     } catch {
         // Handle error
         throw error
     }
     ```
     The method now includes a `try-catch` block, ensuring proper release of resources and handling of potential errors.

<br>

It is important to note that even with these leak reductions, sometimes the app will present a single memory leak, which is outside of our scope because it comes from the `grcp` framework inside firebase. You can look at the issue [here](https://github.com/firebase/firebase-ios-sdk/issues/12098#issuecomment-1992732149).



**Before MO:** <br>

<a href=""> <img alt="before-mo-3-swift" width="800" src="https://github.com/ISIS3510-202410-Team23/SwiftApp/assets/77981728/d255580e-2f28-41bd-904d-43f8dce208d9"> </a>

**After MO:** <br>

<a href=""> <img alt="after-mo-3-swift" width="800" src="https://github.com/ISIS3510-202410-Team23/SwiftApp/assets/77981728/78fc924c-f1b7-497e-bfdd-bf8dec0dc76c"> </a>

Note: if you click on the images you can view a larger version of them

[Back to top](#table-of-contents)

# List of Implemented Features
This section shows a comprehensive list on all of the features implemented in both applications, including the ones developed in the last sprints. All of the features from Sprint 4 are marked with this emoji: 🆕

* Location between user and spot on the Browse View (GPS Sensor)
* Notification reminding the user to leave a review if they haven’t done so in a while.
* Answers the following type 2 business question: How many days have passed since the user last left a review? (e.g. 4 days, then it is suitable to suggest the user to write a new review)
* Notification when the user is on campus and it is lunchtime suggesting to find a spot for lunch on the app. (Context-aware, GPS usage)
* For You page of recommended spots (Smart feature)
* Authentication with Google
* External Service Connection: Firebase Firestore, Cloud Storage. Backend Endpoints
* Drafting of spot reviews: users can leave a review unfinished and choose to save it in local storage. This draft can be used to re-fill in data if they chose to make a new review.
* Bookmarks View + Functionality. Users can now bookmark their favorite spots and see them in the Bookmarks Tab. The chosen ones are saved in local storage (just the IDs). The details are saved in cache.
* Dedicated view for showing profile related data + sign out button
* 🆕 Settings. Users can now determine which notifications they wish to receive. In the case of the review reminder’s notification they can set how often to get it. 
* 🆕 Review reporting. Users can now report reviews they deem unfit for the platform.
* 🆕 Bug reporting: Users can now send the team bug reports when they encounter issues in the application. They can also save these as drafts. 
* 🆕 Hot categories widget. The Browse page now contains a small section telling users what the most reviewed categories are in the past week. 
* 🆕 User’s reviews. Users can now see the review’s they have left from their profile.

## Eventual Connectivity Strategies
In this section we detail eventual connectivity strategies, which are ways of solving the eventual connectivity scenarios detailed [before](https://github.com/ISIS3510-202410-Team23/Backend/wiki/Sprint-3#eventual-connectivity-scenarios).

* At launch time (background fetch): When the application starts, spots for the BrowseView and ForYouView are fetched from the backend to be stored in cache and be shown to the user as soon as they are retrieved.
* Pull (on user demand): the detailed data of spots (including reviews) is fetched once the user navigates to the spot detail view.
* Showing alerts and indicators while the user is in offline mode.
* We use both online-first strategies (in the Browse and ForYou views) and offline-first (in the Bookmarks view).

## Caching Strategies
Caching improves performance, reduces energy use, and lowers backend load by storing frequently accessed data in faster temporary storage. And although caching is a useful strategy, it has limitations. Caching is more expensive than persistent storage, so the cache size is smaller and limited, often stored in RAM. Therefore, we had to carefully decide what data to cache in order to maximize the benefits. In this section, we will explain how we implemented these strategies following the concepts we saw in the lectures.
1. Network falling back to cache when fetching data from the Browse Feed and ForYou. In the first instance, the application will try to get the spots data from the backend service (Firebase), if there is no connection and this data cannot be fetched then the information is retrieved from the cache. This strategy is relevant here because we want to prioritize having up to date information about the spots the user is browsing.
2. Cache falling back to the network when fetching data for the Browse View, the application first checks if data is available in the cache, if so this the data that is fetched to be displayed. If there is no cached data then the information regarding the saved bookmarks is fetched from the backend service (Firebase). Here it is not as important to have the latest data but rather that it is available regardless of connection for the user.
3. 🆕 Network falling back to cache when fetching the Hot Categories. The application will try to fetch this information from the new backend endpoint. If there is not connection or this data cannot be retrieved, it will be fetched from cache. If the network request is successful, cache is updated with the new categories.his strategy is relevant here because we want to prioritize having up to date information about most popular categories at the time. Implemented with new Hot Categories feature.
4. 🆕 Cache falling back to network when fetching the user’s reviews and displaying them in the profile view. The app first checks cache for reviews and displays the information there if available. Otherwise, it will fetch them from the backend service (Firebase) Here it is not as important to have the latest data but rather that it is available regardless of connection for the user since we don’t expect more than 1-2 reviews to be made per day per user. Implemented with new user review’s feature. 

All of these strategies use the following tools:
* Swift: NSCache
* Flutter: SharedPreferences

## Multi-Threading/Concurrency Strategies
Concurrency is important to avoid overloading the main thread of execution. In Flutter, concurrency works only with asynchronous functions and futures, since it is a single threaded language. However, Swift does allow for multi-threading, which allows offloading long-running tasks to background threads, keeping the main thread responsive for a smooth user experience, while either executing in parallel or distributing the tasks. Taking these constraints into account, the following list details the strategies we use on each app for improving performance and user experience.
1. [SWIFT] Delegate fetches (of browse and for you data) to other threads so it is done only once (at launch) not each time the user changes tab. – Implemented on top of the existing Browse and For You features
2. [SWIFT] If more than 45 seconds have passed, dismiss the sign-in dialog that the GoogleSignIn package uses for showing its UI. (Since this component is not native to our application we couldn’t simply set a timeout, so the sign in flow executes on one thread and the timeout on another, if the latter finishes it first it synchronizes the UI to show the alert and dismiss the view, otherwise the flow continues as normal) – Implemented on top of the existing sign-in feature
3. [FLUTTER] Due to Flutter's nature we were unable to develop multithreading strategies. After speaking with our lecturer, we were informed that we could do asynchronous programming instead of multithreading. Most of our tasks utilize this type of programming, for example we fetch the Suggestions list for the search bar with Futures and Awaits.
4. 🆕 [SWIFT] When sending either a bug report or a review report to the backend we use Tasks to send the information asynchronously. By delegating this responsibility to another thread we can use a fire-and-forget strategy. The main thread fires this background thread but is not blocked by its result. Implemented with new Bug Reports and Review Reports Features  
5. 🆕 [FLUTTER] For the implementation of new features, the Flutter monothread limitation remains, nonetheless, we used awaits, Futures, and asyncs in order to develop the new features. These components are key for posting and fetching information from local and external storage

## Local Storage Strategies
Local storage, or installed data, allows mobile apps to have all the necessary data stored locally on the device. This enables the app to function mostly offline, without needing to constantly connect to the internet to retrieve data. The following list details the way we are using local storage in our apps.
1. DB: the application saves drafts of reviews to a local SQLite database and the images within App-Specific files. Implemented with the feature of drafting of spot reviews.
   * Swift: SQLite (Package to access local db) + FileManager (Image File)
   * Flutter: SQLite (Package to access local db)
2. Preferences: the application saves the IDs of the spots that have been bookmarked by the user in the Preferences – Implemented with the Bookmarks feature
   * Swift: UserDefaults.shared
   * Flutter: SharedPreferences
3. File Manager: the application saves the recent searches made by the users to an app-specific file. – Implemented on top of the existing search feature in the Browse View.
   * Swift: FileManager (JSON)
   * Flutter: SharedPreferences
4. 🆕 Preferences: the application saves the user’s set settings in local storage – Implemented with new settings feature
   * Swift: UserDefaults.shared
   * Flutter: SharedPreferences	
5. 🆕 DB: the application saves drafts of Bug Reports to a local SQLite database. Implemented with the bug reports feature.
   * Swift: SQLite (Package to access local db)
   * Flutter: SQLite (Package to access local db)

[Back to top](#table-of-contents)

# New Views Implemented
Within the five new features implemented mentioned in the previous section, four of those include new views. Images of them for each platform are shown below (Flutter and Swfit respectively).

## Settings
<a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/78111596/e5aa142a-f82c-4459-9e7f-0dc81da497cf"> <img height="500" alt="settings-flutter" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/78111596/e5aa142a-f82c-4459-9e7f-0dc81da497cf"> </a>
<a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/77b3e217-abe9-4771-ab97-56a30307e9ac"> <img height="500" alt="settings-swift" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/77b3e217-abe9-4771-ab97-56a30307e9ac"> </a>

Note: if you click on the images you can view a larger version of them

## Review Reporting
<a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/78111596/5d94636b-adb4-4bbe-a6a2-addf4246e553"> <img height="500" alt="review-reporting-flutter" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/78111596/5d94636b-adb4-4bbe-a6a2-addf4246e553"> </a>
<a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/ac98004b-5b10-4b12-901f-d049651fa6b6"> <img height="500" alt="review-reporting-swift" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/ac98004b-5b10-4b12-901f-d049651fa6b6"> </a>

Note: if you click on the images you can view a larger version of them

## Bug Reporting
<a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/78111596/2c5dbff3-0faa-4f46-b1e0-7625704e8f16"> <img height="500" alt="bug-reporting-flutter" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/78111596/2c5dbff3-0faa-4f46-b1e0-7625704e8f16"> </a>
<a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/96eb45bd-a97d-46ab-a674-c58d2d024913"> <img height="500" alt="bug-reporting-swift" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/96eb45bd-a97d-46ab-a674-c58d2d024913"> </a>

Note: if you click on the images you can view a larger version of them

## User's Reviews
<a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/719a6d9f-ad86-4123-ad8d-b7c54ee26301"> <img height="500" alt="users-reviews-flutter" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/719a6d9f-ad86-4123-ad8d-b7c54ee26301"> </a>
<a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/fcc963df-becf-4581-8ab5-42fb40fd44f9"> <img height="500" alt="users-reviews-swift" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/fcc963df-becf-4581-8ab5-42fb40fd44f9"> </a> <

Note: if you click on the images you can view a larger version of them

[Back to top](#back-to-top)

# Selected Business Questions
This sprint expands on the last ones by implementing specific business questions within our analytics system through an interactive Power BI dashboard. You can access the analytics dashboard through the next link:

- [Analytics Dashboard in Power BI](https://github.com/ISIS3510-202410-Team23/Analytics)

Each question is aimed at enhancing our understanding of customer behavior and business operations. New questions will be marked with this emoji: 🆕

Please note that previously implemented BQs have links in them that will redirect you to the subsection of the corresponding sprint's page where they're explained.

## Type 1: App's Telemetry
### 🆕 How long is fetching for a spot's detail taking, on average?
To ensure our app remains efficient, especially as our database grows, we monitor the time taken to fetch details of a spot from the moment a restaurant card is clicked until the information is displayed. This telemetry is crucial as it helps us compare fetch times across different platforms and restaurants, providing insights into any potential delays or inefficiencies. The data gathered is instrumental in evaluating the effectiveness of our recent microoptimizations and will guide future enhancements to maintain quick access times, even as the computational demands increase.
 
<a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/8b651119-ea30-46b9-b7e8-4721ad475775"> <img alt="bq-1-1" height="500" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/8b651119-ea30-46b9-b7e8-4721ad475775"> </a> <br>

Note: if you click on the image you can view a larger version of it.

### 🆕 How many bugs have been reported in the last 30 days?
After implementing our bug report feature, we've integrated it into our analytics pipeline to enhance our monitoring capabilities. This dashboard allows us to effectively track and analyze bugs reported within the last 30 days, categorized by type. It includes a detailed description of each bug, which aids our development team in prioritizing and resolving issues efficiently. This systematic tracking helps in maintaining the robustness of our app and improving user experience by addressing the bugs promptly.
 
<a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/90f45a94-2985-49d3-8eec-17f05acb001f"> <img alt="bq-1-2" height="400" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/90f45a94-2985-49d3-8eec-17f05acb001f"> </a> <br>

Note: if you click on the image you can view a larger version of it.

## Type 2: Direct User Improvement
### How many days have passed since the user last left a review?
[Check sprint 2 wiki page](https://github.com/ISIS3510-202410-Team23/Backend/wiki/Sprint-2/#how-many-days-have-passed-since-the-user-last-left-a-review)

### What are the 5 most recently searched spots by the user?
[Check sprint 3 wiki page](https://github.com/ISIS3510-202410-Team23/Backend/wiki/Sprint-3#-what-are-the-5-most-recently-searched-spots-by-the-user)

## Type 3: New or Deprecated/Updated Features
### What sections of the review are not being filled?
[Check sprint 2 wiki page](https://github.com/ISIS3510-202410-Team23/Backend/wiki/Sprint-2/#what-sections-of-the-review-are-not-being-filled)

### How often (in a monthly period) has the user left a review for a food option?
[Check sprint 2 wiki page](https://github.com/ISIS3510-202410-Team23/Backend/wiki/Sprint-2/#how-often-in-a-monthly-period-has-the-user-left-a-review-for-a-food-option)

### How many people have saved restaurants with the bookmarking feature?
[Check sprint 3 wiki page](https://github.com/ISIS3510-202410-Team23/Backend/wiki/Sprint-3#-how-many-people-have-saved-restaurants-with-the-bookmarking-feature)

## Type 4: Benefits from Data
### What area has the highest concentration of reviewed restaurants?
[Check sprint 2 wiki page](https://github.com/ISIS3510-202410-Team23/Backend/wiki/Sprint-2/#what-area-has-the-highest-concentration-of-reviewed-restaurants)

### What kind of food are the most reviewed restaurants offering?
[Check sprint 2 wiki page](https://github.com/ISIS3510-202410-Team23/Backend/wiki/Sprint-2/#what-kind-of-food-are-the-most-reviewed-restaurants-offering)

### How many unfinished reviews does each spot have?
[Check sprint 3 wiki page](https://github.com/ISIS3510-202410-Team23/Backend/wiki/Sprint-3#-how-many-unfinished-reviews-does-each-spot-have)

### 🆕 What are the most commonly searched spots in the browse view?
The Cloud of Searched Words feature, introduced in our latest sprint, visualizes the most frequently searched terms in our app’s browse view. This innovative approach not only shows what users are actively looking for but also gives us a deeper understanding of user interests and preferences beyond their reviews and restaurant visits. By analyzing these trends, we can tailor our app to better meet user needs and enhance their overall experience by highlighting popular spots or recommending new places they might enjoy.

<a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/46dcc962-e113-4b0a-a675-ccea1090968c"> <img alt="bq-4-4" width="450" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/46dcc962-e113-4b0a-a675-ccea1090968c"> </a> <br>

Note: if you click on the image you can view a larger version of it.

## Type *: Combination of Types
### How many reviews have pictures in them?
[Check sprint 2 wiki page](https://github.com/ISIS3510-202410-Team23/Backend/wiki/Sprint-2/#how-many-reviews-have-pictures-in-them)

### What are the highest reviewed restaurants?
[Check sprint 2 wiki page](https://github.com/ISIS3510-202410-Team23/Backend/wiki/Sprint-2/#what-are-the-highest-reviewed-restaurants)

[Back to top](#table-of-contents)

# Ethics Video

You can watch our ethics video [here](https://youtu.be/Ni6980aH25I)  or by clicking on the image.

<a href="https://youtu.be/Ni6980aH25I"> <img width="500" alt="ethics-video" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/e8ff248e-b4b9-495f-8916-eeefb3aa66df"> </a> 

[Back to top](#table-of-contents)

# Application Releases & APKs
## Flutter
- **Release:** The release for sprint 4 is [here](https://github.com/ISIS3510-202410-Team23/FlutterApp/releases/tag/v3.0.0).
- **APK:** The APK for sprint 4 is [here](https://appdistribution.firebase.google.com/testerapps/1:168193050245:android:b9d373a233116738c98bec/releases/0fhhgqvcu522o?utm_source=firebase-console).

## Swift
- **Release:** The release for sprint 4 is [here](https://github.com/ISIS3510-202410-Team23/SwiftApp/releases/tag/v3.0.0). 
- **APK:** Pending instructions by lecturers or TAs

[Back to top](#table-of-contents)

