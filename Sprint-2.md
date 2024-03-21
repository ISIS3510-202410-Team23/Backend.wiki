# Introduction
<!-- TODO: complete -->

# Table of contents
<!-- TODO: complete -->

# Selected Business Questions
<!-- TODO -->

# Analytics Popeline
<!-- TODO Describe and deliver a diagram -->

# Architectural Design

## System Architecture
The system architecture follows a call-return architectural style, where each application (Swift + Flutter) will invoke functionalities in the two backend services, Firebase and the Foobook API.

![system-archi](https://github.com/ISIS3510-202410-Team23/Backend/assets/61592394/b713d193-801f-416f-878d-675f1df93a25)



## Flutter Architecture

## Swift Architecture

The following components diagram shows an overview of the Swift architecture and its use of the MVVM architectural pattern.

![swift-mvvc](https://github.com/ISIS3510-202410-Team23/Backend/assets/61592394/8c3c1ed3-aa91-4e4d-93a6-05bc8585c644)


The following class diagram illustrates the use of the Singleton, DAO and Repository patterns. 
![swift-class](https://github.com/ISIS3510-202410-Team23/Backend/assets/61592394/546af0c7-80a3-4ee9-88c0-11c25ec6f552)


<!-- TODO Describe better and paste diagrams -->
- Architecture Pattern: MVVM. This is the standard pattern for SwiftUI Applications…
- Design Patterns:
- Singleton: 
- DAO:
- Observer: In the MVVM pattern, View Models and Views communicate via Data Bindings. This communication follows the observer pattern which…
Repository: 

## List of Implemented Features
1. Location between user and spot on the Browse View (GPS Sensor)
2. Notification reminding the user to leave a review if they haven’t done so in a while.
   - Answers the following type 2 business question: How many days have passed since the user last left a review? (e.g. 4 days, then it is suitable to suggest the user to write a new review)
3. Notification when the user is on campus and it is lunchtime suggesting to find a spot for lunch on the app. (Context-aware, GPS usage)
4. For You page of recommended spots (Smart feature)
5. Authentication with Google
6. External Service Connection: Firebase Firestore, Cloud Storage. Backend Endpoints

# Ethics video
You can watch our ethics video [here](https://youtu.be/4AgV3jeDcOo) or by clicking on the image.

<a href="https://youtu.be/4AgV3jeDcOo"> <img width="500" alt="ethics-video" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/1303321c-d1a8-4f14-91c2-f79b5f7d504f"> </a> <br>


# Application Releases & Demos

## Swift
The release for sprint 2 is [here](https://github.com/ISIS3510-202410-Team23/SwiftApp/releases/tag/v1.0.0).

Below you will find the demo: 

https://github.com/ISIS3510-202410-Team23/Backend/assets/61592394/10c30606-d426-4894-be8f-5d0ca8a2d226





## Flutter
