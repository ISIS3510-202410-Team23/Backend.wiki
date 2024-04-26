# Introduction
In this sprint we focused on making our app performance aware and making all of our features aware of eventual connectivity issues. The goal in this sprint was to make sure all our features included functionality for supporting eventual connectivity and avoiding anti-patterns. Additionally we implemented caching, local storage and multi-threading / concurrency strategies. As per the last sprint, all of our repositories were managed using the following [Git Workflow Guidelines](https://github.com/ISIS3510-202410-Team23/Backend/wiki/Git-Workflow). Finally, we underscore the ethical implications guiding our actions in the ethics video.

# Table of contents

1. [Selected Business Questions](#selected-business-questions)
    1. [Type 2: Direct User Improvement](#type-2-direct-user-improvement)
    2. [Type 3: New or Deprecated/Updated Features](#type-3-new-or-deprecatedupdated-features)
    3. [Type 4: Benefits from Data](#type-4-benefits-from-data)
2. [List of Implemented Features](#list-of-implemented-features)
    1. [Eventual Connectivity Strategies](#eventual-connectivity-strategies)
    2. [Multi-Threading/Concurrency Strategy](#multi-threadingconcurrency-strategy)
    3. [Local Storage Strategy](#local-storage-strategy)
    4. [Caching Strategy](#caching-strategy)
3. [Ethics Video](#ethics-video)
4. [Application Releases & APKs](#application-releases-&-apks)
    1. [Flutter](#flutter)
    2. [Swift](#swift)


# Selected Business Questions
`❗️TODO: intro`

## Type 2: Direct User Improvement
### How many days have passed since the user last left a review?
[Check sprint 2 wiki page](https://github.com/ISIS3510-202410-Team23/Backend/wiki/Sprint-2/#how-many-days-have-passed-since-the-user-last-left-a-review)

### 🆕 What are the 5 most recently searched spots by the user?

## Type 3: New or Deprecated/Updated Features
### What sections of the review are not being filled?
[Check sprint 2 wiki page](https://github.com/ISIS3510-202410-Team23/Backend/wiki/Sprint-2/#what-sections-of-the-review-are-not-being-filled)

### How often (in a monthly period) has the user left a review for a food option?
[Check sprint 2 wiki page](https://github.com/ISIS3510-202410-Team23/Backend/wiki/Sprint-2/#how-often-in-a-monthly-period-has-the-user-left-a-review-for-a-food-option)

### 🆕 How many people have saved restaurants with the bookmarking feature?

## Type 4: Benefits from Data
### What area has the highest concentration of reviewed restaurants? 
[Check sprint 2 wiki page](https://github.com/ISIS3510-202410-Team23/Backend/wiki/Sprint-2/#what-area-has-the-highest-concentration-of-reviewed-restaurants)

### What kind of food are the most reviewed restaurants offering? 
[Check sprint 2 wiki page](https://github.com/ISIS3510-202410-Team23/Backend/wiki/Sprint-2/#what-kind-of-food-are-the-most-reviewed-restaurants-offering)

### 🆕 How many unfinished reviews does each spot have?

(This question was originally _How often does a user begin a review and leave it unfinished, i.e they close the app or return to home before submitting?_)

[Back to top](#table-of-contents)

# List of Implemented Features
`❗️TODO: intro`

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
`❗️TODO: intro`

## Multi-Threading/Concurrency Strategy
`❗️TODO: intro`


## Local Storage Strategy
`❗️TODO: intro`

## Caching Strategy
`❗️TODO: intro`

[Back to top](#table-of-contents)

# Ethics Video
You can watch our ethics video [here](https://www.youtube.com/watch?v=1CRdcgHZUfM) or by clicking on the image.

<a href="https://www.youtube.com/watch?v=1CRdcgHZUfM"> <img width="500" alt="ethics-video" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/87e968e9-2fe3-444c-81f1-5870d8c0d8e4"> </a> <br>

[Back to top](#table-of-contents)

# Application Releases & APKs
## Flutter
- **Release:** The release for sprint 3 is [here](). `❗️TODO`
- **APK:** The APK for sprirnt 3 is [here](). `❗️TODO`

## Swift
- **Release:** The release for sprint 3 is [here](https://github.com/ISIS3510-202410-Team23/SwiftApp/releases/tag/v2.0.0).
- **APK:** Pending instructions by lecturers or TAs.

[Back to top](#table-of-contents)



