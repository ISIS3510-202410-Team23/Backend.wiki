# Introduction
`❗️TODO`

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
7. [Application Releases](#application-releases)

# Value Proposition
`❗️TODO` 

[Back to top](#table-of-contents)

# Micro-Optimization Strategies
`❗️TODO: intro?` 
## Flutter MOs
### [MO 1]
`❗️TODO` 

**Before MO:** <br>

**After MO:** <br>

### [MO 2]
`❗️TODO` 

**Before MO:** <br>

**After MO:** <br>

### [MO 3]
`❗️TODO` 

**Before MO:** <br>

**After MO:** <br>

## Swift MOs
### Indexed Loops

**Before MO:** <br>

**After MO:** <br>

### [M.O. 2]
`❗️TODO` 

**Before MO:** <br>

**After MO:** <br>

### [M.O. 3]
`❗️TODO` 

**Before MO:** <br>

**After MO:** <br>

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
`❗️TODO` 

## Caching Strategies
`❗️TODO` 

## Multi-Threading/Concurrency Strategies
`❗️TODO` 

## Local Storage Strategies
`❗️TODO` 

[Back to top](#table-of-contents)

# New Views Implemented
As the prevous subsection memtioned, fore new views where implemented. Screenshots of each one for both platforms are shown below:

## Settings
<img height="500" alt="settings-flutter" src="">
<a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/77b3e217-abe9-4771-ab97-56a30307e9ac"> <img height="500" alt="settings-swift" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/77b3e217-abe9-4771-ab97-56a30307e9ac"> </a>

## Review Reporting
<img height="500" alt="review-reporting-flutter" src="">
<a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/ac98004b-5b10-4b12-901f-d049651fa6b6"> <img height="500" alt="review-reporting-swift" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/ac98004b-5b10-4b12-901f-d049651fa6b6"> </a>

## Bug Reporting
<img height="500" alt="bug-reporting-flutter" src="">
<a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/96eb45bd-a97d-46ab-a674-c58d2d024913"> <img height="500" alt="bug-reporting-swift" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/96eb45bd-a97d-46ab-a674-c58d2d024913"> </a>

## User's Reviews
<a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/719a6d9f-ad86-4123-ad8d-b7c54ee26301"> <img height="500" alt="users-reviews-flutter" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/719a6d9f-ad86-4123-ad8d-b7c54ee26301"> </a>
<img height="500" alt="users-reviews-swift" src=""> <br>

Note: if you click on the images you can view a larger version of them

[Back to top](#back-to-top)

# Selected Business Questions
This sprint expands on the last ones by implementing specific business questions within our analytics system through an interactive Power BI dashboard. You can access the analytics dashboard through the next link:

- [Analytics Dashboard in Power BI](https://github.com/ISIS3510-202410-Team23/Analytics)

Each question is aimed at enhancing our understanding of customer behavior and business operations. New questions will be marked with this emoji: 🆕

Please note that previously implemented BQs have links in them that will redirect you to the subsection of the corresponding sprint's page where they're explained.

## Type 1: App's Telemetry
### 🆕 How long is fetching for a spot's detail taking, on average?
`❗️TODO` 

### 🆕 How many bugs have been reported in the last 30 days?
`❗️TODO` 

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
`❗️TODO` 

## Type *: Combination of Types
### How many reviews have pictures in them?
[Check sprint 2 wiki page](https://github.com/ISIS3510-202410-Team23/Backend/wiki/Sprint-2/#how-many-reviews-have-pictures-in-them)

### What are the highest reviewed restaurants?
[Check sprint 2 wiki page](https://github.com/ISIS3510-202410-Team23/Backend/wiki/Sprint-2/#what-are-the-highest-reviewed-restaurants)

[Back to top](#table-of-contents)

# Ethics Video
`❗️TODO`
You can watch our ethics video [here]()  or by clicking on the image.

<a href=""> <img width="500" alt="ethics-video" src=""> </a> <br>

[Back to top](#table-of-contents)

# Application Releases
`❗️TODO`
## Flutter

## Swift

[Back to top](#table-of-contents)

