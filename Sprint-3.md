# Introduction
In this sprint we focused on making our app performance aware and making all of our features aware of eventual connectivity issues. The goal in this sprint was to make sure all our features included functionality for supporting eventual connectivity and avoiding anti-patterns. Additionally we implemented caching, local storage and multi-threading / concurrency strategies. As per the last sprint, all of our repositories were managed using the following [Git Workflow Guidelines](https://github.com/ISIS3510-202410-Team23/Backend/wiki/Git-Workflow). Finally, we underscore the ethical implications guiding our actions in the ethics video.

# Table of contents

1. [Eventual Connectivity Scenarios](#eventual-connectivity-scenarios)
2. [Selected Business Questions](#selected-business-questions)
    1. [Type 2: Direct User Improvement](#type-2-direct-user-improvement)
    2. [Type 3: New or Deprecated/Updated Features](#type-3-new-or-deprecatedupdated-features)
    3. [Type 4: Benefits from Data](#type-4-benefits-from-data)
    4. [Type *: Combination of Types](#type--combination-of-types)
3. [List of Implemented Features](#list-of-implemented-features)
    1. [Eventual Connectivity Strategies](#eventual-connectivity-strategies)
    2. [Caching Strategy](#caching-strategy)
    3. [Multi-Threading/Concurrency Strategy](#multi-threadingconcurrency-strategy)
    4. [Local Storage Strategy](#local-storage-strategy)
4. [Ethics Video](#ethics-video)
5. [Application Releases & APKs](#application-releases--apks)
    1. [Flutter](#flutter)
    2. [Swift](#swift)

# Eventual Connectivity Scenarios

Eventual connectivity refers to handling connectivity issues in mobile apps, where users may experience intermittent or lost connections. This is an important topic because it is crucial to prevent users from abandoning our mobile apps due to poor performance or functionality when the connection is lost.

In this section we detail eventual connectivity scenarios, which are possible situations a user can experiment in which the connection is lost. Following the guidelines on how to present eventual connectivity scenarios given in MS10, the following section details every scenario that we implemented on our apps, with screenshots on both Swift and Flutter applications. 


Title/ID | Trying to login with google without connection
-- | --
Event Description | User must login (with Google) but has no connection.
System Response | System should verify device connection before redirecting the user to the google login, block the sign in button and show a message.
Possible Antipatterns | Redirecting without connectivity check (RWPC)
Caching and retrieving strategy | N/A
Storage type | N/A
Stored data type | N/A
Screenshots | <a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/f59e77f0-6b22-43dc-aa1a-307e94f19bfa"> <img height="400" alt="ec-1-swift" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/f59e77f0-6b22-43dc-aa1a-307e94f19bfa"> </a> <a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/c3e63c53-a04c-4c8d-b68c-f88b2e079f59"> <img height="400" alt="ec-1-flutter" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/c3e63c53-a04c-4c8d-b68c-f88b2e079f59"> </a> <br> Note: if you click on the images you can view a larger version of them.

Title/ID | Alert when app loses connection
-- | --
Event Description | User is using the app and connection is lost
System Response | System sends an alert to the user and continuously displays an offline indicator.
Possible Antipatterns | Lost content (Lost text), stuck progress notification, Blocked Application
Caching and retrieving strategy | N/A
Storage type | N/A
Stored data type | N/A
Screenshots | <a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/e49a7e49-bbf3-4135-9560-c21c9f7e96f6"> <img height="400" alt="ec-2-swift" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/e49a7e49-bbf3-4135-9560-c21c9f7e96f6"> </a> <a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/0eafe9e9-7e22-4a8d-bc6e-ddb37e05c73d"> <img height="400" alt="ec-2-flutter" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/0eafe9e9-7e22-4a8d-bc6e-ddb37e05c73d"> </a> <br> Note: if you click on the images you can view a larger version of them.

Title/ID | Timeout while completing sign in
-- | --
Event Description | While the user is completing the sign in flow in the in-app modal connection is lost. The Google UI is left loading without any progress or shows an empty screen
System Response | The system should detect when users are taking too long to sign and signal if too much time has passed.
Possible Antipatterns | Stuck progress notification
Caching and retrieving strategy | N/A
Storage type | N/A
Stored data type | N/A
Screenshots | <a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/3a637e94-ff0f-4324-be52-608d6c97ec69"> <img height="400" alt="ec-3-swift" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/3a637e94-ff0f-4324-be52-608d6c97ec69"> </a> <br> Note: if you click on the images you can view a larger version of it.
Notes | This scenario was implemented as part of a multi-threading strategy **only** in Swift

Title/ID | Losing connection when trying to post a review
-- | --
Event Description | The user is creating a review and loses connection when attempting to post it.
System Response | System should verify device connection before attempting to post a review. When there isn’t the review is saved locally and the user is notified that it will be uploaded later.
Possible Antipatterns | Stuck progress notification (NNPPA), Blocked Application
Caching and retrieving strategy | N/A
Storage type | Local > Private > DB
Stored data type | <li> SQLite row in table <br> <li> [Swift] Image file 
Screenshots | <a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/f0a376ee-ac09-4e33-8d21-0b71d4a3e343"> <img height="400" alt="ec-4-1-swift" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/f0a376ee-ac09-4e33-8d21-0b71d4a3e343"> </a> <a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/2ef5febb-65ff-45b3-b5bf-72d91f04e077"> <img height="400" alt="ec-4-2-swift" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/2ef5febb-65ff-45b3-b5bf-72d91f04e077"> </a> <a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/77993013/80e6435f-e6a3-483d-8a0a-7407386456a0"> <img height="400" alt="ec-drafts-flutter" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/77993013/80e6435f-e6a3-483d-8a0a-7407386456a0"> </a> <a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/77993013/5022c877-8b59-4af3-9041-921ed4a026fd"> <img height="400" alt="Captura de pantalla 2024-04-27 002835" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/77993013/5022c877-8b59-4af3-9041-921ed4a026fd"> </a> <br> Note: if you click on the images you can view a larger version of them.

Title/ID | Losing connection when navigating from browse to detail
-- | --
Event Description | Before or while the user is navigating from the list view of spots (ie. Browse, ForYou or Bookmarks) they lose connection and the data from spots detail (reviews, stats, etc.) cannot be fetched
System Response | The system continues to show the offline indicator at the top of the spot detail and hides the blank information. Instead of the information a message is shown regarding the fact that spot details cannot be fetched.
Possible Antipatterns | Lost content (blank map, lost text), Blocked Application
Caching and retrieving strategy | N/A
Storage type | N/A
Stored data type | N/A
Screenshots | <a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/f0a376ee-ac09-4e33-8d21-0b71d4a3e343"> <img height="400" alt="ec-4-1-swift" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/f0a376ee-ac09-4e33-8d21-0b71d4a3e343"> </a> <a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/2ef5febb-65ff-45b3-b5bf-72d91f04e077"> <img height="400" alt="ec-4-2-swift" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/2ef5febb-65ff-45b3-b5bf-72d91f04e077"> </a> <a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/77993013/80e6435f-e6a3-483d-8a0a-7407386456a0"> <img height="400" alt="ec-drafts-flutter" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/77993013/80e6435f-e6a3-483d-8a0a-7407386456a0"> </a> <br> Note: if you click on the images you can view a larger version of them.

Title/ID | User loses connection at any point in the app and sees indicator
-- | --
Event Description | When using the app and after getting an alert that the application is offline, the user should be reminded at all times.
System Response | System is notified, by a network manager, that the connection is not available and displays an icon that indicates it
Possible Antipatterns | Blocked Application
Caching and retrieving strategy | N/A
Storage type | N/A
Stored data type | N/A
Screenshots | <a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/fb3cfe15-77a0-49b0-849d-a6c807aa180c"> <img height="400" alt="ec-6-1-swift" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/fb3cfe15-77a0-49b0-849d-a6c807aa180c"> </a> <a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/6d00ca64-af91-49a1-a1a7-9f3d01722d32"> <img height="400" alt="ec-6-2-swift" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/6d00ca64-af91-49a1-a1a7-9f3d01722d32"> </a> <br> <a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/51ea8745-25b9-4194-9fa7-84f38c3b137d"> <img height="400" alt="ec-6-1-flutter" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/51ea8745-25b9-4194-9fa7-84f38c3b137d"> </a> <a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/78111596/4052e9bb-863b-4e7f-bf1c-0542ebc8942c"> <img height="400" alt="ec-7-2-flutter" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/78111596/4052e9bb-863b-4e7f-bf1c-0542ebc8942c"> </a> <br> Note: if you click on the images you can view a larger version of them.

Title/ID | User loses connection at any point in the app, but won’t lose content
-- | --
Event Description | When using the app and after getting an alert that the application is offline, the information displayed should not get lost
System Response | System will cache all of the spots on a network response, so when it is offline the app can easily fallback to cache when needed.
Possible Antipatterns | Lost content (lost text), Blocked Application
Caching and retrieving strategy | Cached on a network response
Storage type | Local > Private > Storage > Cache
Stored data type | Array of Spots
Screenshots | <a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/3c8b2290-e42a-45a2-b895-fc133a085341"> <img height="400" alt="ec-7-1-swift" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/3c8b2290-e42a-45a2-b895-fc133a085341"> </a> <a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/f94a2590-5917-4b14-95ed-961ca531386f"> <img height="400" alt="ec-7-2-swift" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/f94a2590-5917-4b14-95ed-961ca531386f"> </a> <br> <a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/d5d0ade5-6a0e-43fa-a264-7d57b824131c"> <img height="400" alt="ec-7-1-flutter" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/d5d0ade5-6a0e-43fa-a264-7d57b824131c"> </a> <a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/51ea8745-25b9-4194-9fa7-84f38c3b137d"> <img height="400" alt="ec-7-2-flutter" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/51ea8745-25b9-4194-9fa7-84f38c3b137d"> </a> <br> Note: if you click on the images you can view a larger version of them.

Title/ID | Losing connection when using the Bookmarks View
-- | --
Event Description | The user navigates to the Bookmarks View or is using it when they lose connection.
System Response | The system continues showing the information which is already in cache.
Possible Antipatterns | Lost content (lost text), Blocked Application
Caching and retrieving strategy | Cache falling back to network
Storage type | Local > Private > Storage > Cache & Preferences
Stored data type | Array of Spots
Screenshots | <a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/5bffab1c-7f13-4ff0-b581-fd6610414f4c"> <img height="400" alt="ec-8-swift" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/5bffab1c-7f13-4ff0-b581-fd6610414f4c"> </a> <a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/3403ebe0-9c55-404d-8d92-431d90400097"> <img height="400" alt="ec-8-flutter" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/3403ebe0-9c55-404d-8d92-431d90400097"> </a> <br> Note: if you click on the images you can view a larger version of them.

Title/ID | Losing connection when using the Spot Detail View
-- | --
Event Description | The user navigates to the Spot Detail View or is using it when they lose connection.
System Response | The system displays a text informing the user that they are offline. If the spot detail information hasn’t been loaded then it encourages them get back online, and if it has
Possible Antipatterns | Lost content (Lost text), stuck progress notification, Blocked Application
Caching and retrieving strategy | N/A
Storage type | N/A
Stored data type | N/A
Screenshots | <a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/dd5581f5-6e9e-45b9-bc3f-eeb0fc26d4af"> <img height="400" alt="ec-9-1-swift" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/dd5581f5-6e9e-45b9-bc3f-eeb0fc26d4af"> </a> <a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/4361b0fa-e093-4497-9b03-fa29b9261b23"> <img height="400" alt="ec-9-2-swift" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/4361b0fa-e093-4497-9b03-fa29b9261b23"> </a> <br> <a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/214d78ab-0887-493f-ba3e-87068f1f42f7"> <img height="400" alt="ec-9-1-flutter" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/214d78ab-0887-493f-ba3e-87068f1f42f7"> </a> <a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/78111596/b905c6cc-7ca2-406c-b480-e2623890be7d"> <img height="400" alt="ec-9-2-swift" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/78111596/b905c6cc-7ca2-406c-b480-e2623890be7d"> </a> <br> Note: if you click on the images you can view a larger version of them.

Title/ID | Opening the for you page without connection
-- | --
Event Description | The user opens the for you tab for the first time while having no connection.
System Response | The system displays a text informing the user that they are offline and a message that requires them to connect again if possible.
Possible Antipatterns | Lost content (Lost text), stuck progress notification, Blocked Application
Caching and retrieving strategy | N/A
Storage type | N/A
Stored data type | N/A
Screenshots | <a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/06848140-159a-47a5-a245-33406092a393"> <img height="400" alt="ec-10-swift" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/06848140-159a-47a5-a245-33406092a393"> </a> <a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/78000303/28103342-a8d5-4005-a46a-148786a53343"> <img height="400" alt="ec-10-Flutter" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/78000303/28103342-a8d5-4005-a46a-148786a53343"> </a> <br> Note: if you click on the images you can view a larger version of them.

Title/ID | Losing connection when using the Reviews View
-- | --
Event Description | The user opens the Reviews View when the reviews have been loaded but there is no connection.
System Response | The system displays a text informing the user that they are offline and the images have a placeholder. When connection is recovered, the image loads once again.
Possible Antipatterns | Lost content (Lost text), stuck progress notification, Blocked Application
Caching and retrieving strategy | N/A
Storage type | N/A
Stored data type | N/A
Screenshots | <a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/0560b42e-ec0d-4dbb-bc86-e96a7ffa4205"> <img height="400" alt="ec-11-swift" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/0560b42e-ec0d-4dbb-bc86-e96a7ffa4205"> </a> <a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/77993013/85cf19d8-842d-47b7-a6bf-8e27acb7c2ee"> <img height="400" alt="Captura de pantalla 2024-04-26 222409" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/77993013/85cf19d8-842d-47b7-a6bf-8e27acb7c2ee"> </a> <br> Note: if you click on the images you can view a larger version of them.



The storage type is defined from this diagram, presented on the lectures:

<a href="https://file.notion.so/f/f/0dbfc1f2-a2ae-453e-b8c6-9821cb3711ea/fb776edc-fbd9-40ca-af59-4763964cb506/Untitled.png?id=7d92111d-d86c-4f31-80b6-a112fa98a64e&table=block&spaceId=0dbfc1f2-a2ae-453e-b8c6-9821cb3711ea&expirationTimestamp=1714255200000&signature=SvEjHsA2Z4pnMIJTIDQ7jWhsmP9NEWGzpZ4LwPkcgsg&downloadName=Untitled.png"><img src = "https://file.notion.so/f/f/0dbfc1f2-a2ae-453e-b8c6-9821cb3711ea/fb776edc-fbd9-40ca-af59-4763964cb506/Untitled.png?id=7d92111d-d86c-4f31-80b6-a112fa98a64e&table=block&spaceId=0dbfc1f2-a2ae-453e-b8c6-9821cb3711ea&expirationTimestamp=1714255200000&signature=SvEjHsA2Z4pnMIJTIDQ7jWhsmP9NEWGzpZ4LwPkcgsg&downloadName=Untitled.png" width= "600"></a>

[Back to top](#table-of-contents)

# Selected Business Questions

This sprint expands on the last one for implementing specific business questions within our analytics system through an interactive Power BI dashboard. You can access the analytics dashboard through the next link:
- [Analytics Dashboard in Power BI](https://github.com/ISIS3510-202410-Team23/Analytics)

Each question is aimed at enhancing our understanding of customer behavior and business operations. New questions will be marked with this emoji: 🆕

## Type 2: Direct User Improvement
### How many days have passed since the user last left a review?
[Check sprint 2 wiki page](https://github.com/ISIS3510-202410-Team23/Backend/wiki/Sprint-2/#how-many-days-have-passed-since-the-user-last-left-a-review)

### 🆕 What are the 5 most recently searched spots by the user?
To enhance the search bar functionality and simplify the process of users finding places they have previously visited, we have decided to incorporate the five most recent searches conducted by the user. Whenever the user searches for a specific restaurant by name, the application will automatically save the search to a list of spots that the user has previously searched for.

Moreover, if the user has conducted prior searches, the search history will be displayed, as illustrated in the following images:

<a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/5913c6a6-9f42-4817-91e7-c76d90a77250"> <img height="400" alt="recent-searches-swift" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/5913c6a6-9f42-4817-91e7-c76d90a77250"> </a>
<a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/78000303/f6082e06-6a1e-4444-93fc-01b9902175a7"> <img height="400"  src="https://github.com/ISIS3510-202410-Team23/Backend/assets/78000303/f6082e06-6a1e-4444-93fc-01b9902175a7"> </a>

Note: if you click on the images you can view a larger version of them.

This feature aims to streamline the search experience, allowing users to conveniently access places they have recently looked up.

## Type 3: New or Deprecated/Updated Features
### What sections of the review are not being filled?
[Check sprint 2 wiki page](https://github.com/ISIS3510-202410-Team23/Backend/wiki/Sprint-2/#what-sections-of-the-review-are-not-being-filled)

### How often (in a monthly period) has the user left a review for a food option?
[Check sprint 2 wiki page](https://github.com/ISIS3510-202410-Team23/Backend/wiki/Sprint-2/#how-often-in-a-monthly-period-has-the-user-left-a-review-for-a-food-option)

### 🆕 How many people have saved restaurants with the bookmarking feature?
* Visualization: Dashboard Card
* Description: Shows the percentage of users that have saved restaurants in bookmarks.
* Utility: This visualization is incredibly helpful for the team in order to analyze the way our app is being used. Understanding the proportion of users interacting with a feature, allows us to focus the development direction we want to give to our app. For example, on one hand, if there is a small amount of the user base using a certain feature, we may reduce development efforts on said feature. On the other hand, if a large part of our user base is using a feature, we could focus on improving it and the user's experience.

<img width="300" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/78000303/45016eca-8b94-42c5-b704-48ee58d34afa">

## Type 4: Benefits from Data
### What area has the highest concentration of reviewed restaurants? 
[Check sprint 2 wiki page](https://github.com/ISIS3510-202410-Team23/Backend/wiki/Sprint-2/#what-area-has-the-highest-concentration-of-reviewed-restaurants)

### What kind of food are the most reviewed restaurants offering? 
[Check sprint 2 wiki page](https://github.com/ISIS3510-202410-Team23/Backend/wiki/Sprint-2/#what-kind-of-food-are-the-most-reviewed-restaurants-offering)

### 🆕 How many unfinished reviews does each spot have?
* Visualization: Bar graph (restaurant vs. Amount of unfinished reviews)
* Description: On the x-axis we are able to see the restaurants available in our app, while the y-axis shows the amount of unfinished reviews per restaurant.
* Utility: being able to see how many unfinished reviews each restaurant can also help us provide our analytics persona (a business person that wants to open a restaurant) a more complete insight on which are the most popular restaurants of our community. Having unfinished reviews is a metric that can be combined with the ratings of each restaurant and the amount of finished reviews in order to have different metrics to understand which spots are more popular. 

<img width="500" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/78000303/0e015d17-d212-4db7-ada9-86b74189ed28">

(This question was originally _How often does a user begin a review and leave it unfinished, i.e they close the app or return to home before submitting?_)

## Type *: Combination of Types
### How many reviews have pictures in them?
[Check sprint 2 wiki page](https://github.com/ISIS3510-202410-Team23/Backend/wiki/Sprint-2/#how-many-reviews-have-pictures-in-them)

### What are the highest reviewed restaurants?
[Check sprint 2 wiki page](https://github.com/ISIS3510-202410-Team23/Backend/wiki/Sprint-2/#what-are-the-highest-reviewed-restaurants)

[Back to top](#table-of-contents)

# List of Implemented Features
This section shows a comprehensive list on all of the features implemented in both applications, including the ones developed in the last sprint. All of the new features are marked with this emoji: 🆕

* Location between user and spot on the Browse View (GPS Sensor)
* Notification reminding the user to leave a review if they haven’t done so in a while.
* Answers the following type 2 business question: How many days have passed since the user last left a review? (e.g. 4 days, then it is suitable to suggest the user to write a new review)
* Notification when the user is on campus and it is lunchtime suggesting to find a spot for lunch on the app. (Context-aware, GPS usage)
* For You page of recommended spots (Smart feature)
* Authentication with Google
* External Service Connection: Firebase Firestore, Cloud Storage. Backend Endpoints
* 🆕 Drafting of spot reviews: users can leave a review unfinished and choose to save it in local storage. This draft can be used to re-fill in data if they chose to make a new review.
* 🆕 Bookmarks View + Functionality. Users can now bookmark their favorite spots and see them in the Bookmarks Tab. The chosen ones are saved in local storage (just the IDs). The details are saved in cache.
* 🆕 Dedicated view for showing profile related data + sign out button

## Eventual Connectivity Strategies

In this section we detail eventual connectivity strategies, which are ways of solving the eventual connectivity scenarios detailed [before](#eventual-connectivity-scenarios). 

* At launch time (background fetch): When the application starts, spots for the BrowseView and ForYouView  are fetched from the backend to be stored in cache and be shown to the user as soon as they are retrieved.
* Pull (on user demand): the detailed data of spots (including reviews) is fetched once the user navigates to the spot detail view.
* Showing alerts and indicators while the user is in offline mode.
* We use both online-first strategies (in the Browse and ForYou views) and offline-first (in the Bookmarks view).

## Caching Strategy

Caching improves performance, reduces energy use, and lowers backend load by storing frequently accessed data in faster temporary storage. And although caching is a useful strategy, it has limitations. Caching is more expensive than persistent storage, so the cache size is smaller and limited, often stored in RAM. Therefore, we had to carefully decide what data to cache in order to maximize the benefits. In this section, we will explain how we implemented these strategies following the concepts we saw in the lectures.

1. **Network falling back to cache** when fetching data from the Browse Feed and ForYou. In the first instance, the application will try to get the spots data from the backend service (Firebase), if there is no connection and this data cannot be fetched then the information is retrieved from the cache.  This strategy is relevant here because we want to prioritize having up to date information about the spots the user is browsing.
2. **Cache falling back to the network** when fetching data for the Browse View, the application first checks if data is available in the cache, if so this the data that is fetched to be displayed. If there is no cached data then the information regarding the saved bookmarks is fetched from the backend service (Firebase). Here it is not as important to have the latest data but rather that it is available regardless of connection for the user.
  * Swift: NSCache
  * Flutter: SharedPreferences

## Multi-Threading/Concurrency Strategy

Concurrency is important to avoid overloading the main thread of execution. In Flutter, concurrency works only with asynchronous functions and futures, since it is a single threaded language. However, Swift does allow for multi-threading, which allows offloading long-running tasks to background threads, keeping the main thread responsive for a smooth user experience, while either executing in parallel or distributing the tasks. Taking these constraints into account, the following list details the strategies we use on each app for improving performance and user experience. 


1. [SWIFT] Delegate fetches (of browse and for you data) to other threads so it is done only once (at launch) not each time the user changes tab. – Implemented on top of the existing Browse and For You features  
2. [SWIFT] If more than 45 seconds have passed, dismiss the sign-in dialog that the GoogleSignIn package uses for showing its UI. (Since this component is not native to our application we couldn’t simply set a timeout, so the sign in flow executes on one thread and the timeout on another, if the latter finishes it first it synchronizes the UI to show the alert and dismiss the view, otherwise the flow continues as normal) – Implemented on top of the existing sign-in feature
3. [FLUTTER] Due to Flutter's nature we were unable to develop multithreading strategies. After speaking with our lecturer, we were informed that we could do asynchronous programming instead of multithreading. 
Most of our tasks utilize this type of programming, for example we fetch the Suggestions list for the search bar with Futures and Awaits. 

Futures and async/await work together to handle asynchronous operations without blocking your program. Futures represent the eventual result of an asynchronous task, while async/await functions allow your code to continue running other tasks while waiting for the future to complete, making asynchronous programming more readable and efficient. Flutter uses asynchronous programming (Futures, async/await) to keep your app responsive during potentially slow tasks (network, files). This avoids blocking the UI thread, which would cause lag and a bad user experience. By using Asynchronous programming we allow these tasks to run in the background while the UI stays smooth and interactive.

## Local Storage Strategy

Local storage, or installed data, allows mobile apps to have all the necessary data stored locally on the device. This enables the app to function mostly offline, without needing to constantly connect to the internet to retrieve data. The following list details the way we are using local storage in our apps.

1. **DB:** the application saves drafts of reviews to a local SQLite database and the images within App-Specific files. Implemented with the feature of drafting of spot reviews:
   * Swift: SQLite (Package to access local db) + FileManager (Image File) 
   * Flutter: SQLite (Package to access local db)
2. **Preference:** the application saves the IDs of the spots that have been bookmarked by the user in the Preferences – Implemented with the Bookmarks feature
   * Swift: UserDefaults.shared
   * Flutter: SharedPreferences
3. **File Manager:** the application saves the recent searches made by the users to an app-specific file. – Implemented on top of the existing search feature in the Browse View.
   * Swift: FileManager (JSON)
   * Flutter: SharedPreferences

[Back to top](#table-of-contents)

# Ethics Video
You can watch our ethics video [here](https://www.youtube.com/watch?v=1CRdcgHZUfM) or by clicking on the image.

<a href="https://www.youtube.com/watch?v=1CRdcgHZUfM"> <img width="500" alt="ethics-video" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/87e968e9-2fe3-444c-81f1-5870d8c0d8e4"> </a> <br>

[Back to top](#table-of-contents)

# Application Releases & APKs
## Flutter
- **Release:** The release for sprint 3 is [here](https://github.com/ISIS3510-202410-Team23/FlutterApp/releases/tag/v2.0.0).
- **APK:** The APK for sprint 3 is [here](https://appdistribution.firebase.google.com/testerapps/1:168193050245:android:b9d373a233116738c98bec/releases/5k5g3go7omd0g?utm_source=firebase-console).

## Swift
- **Release:** The release for sprint 3 is [here](https://github.com/ISIS3510-202410-Team23/SwiftApp/releases/tag/v2.0.0).
- **APK:** Pending instructions by lecturers or TAs.

[Back to top](#table-of-contents)
