# Introduction
The objective of this second sprint was to start our mobile applications development, given that these are the final outcome of the prototype phase of the design thinking methodology. Our primary focus lies on the practical realization of our app, while justifying architectural decisions. With this in mind, we worked on multiple features, like context-aware features, intelligent functionalities, using device sensors and connecting with backend technologies. Through a systematic approach, we aim to address selected business questions, integrate an analytics pipeline, and meticulously design an architecture that not only meets current requirements but also lays a robust foundation for future scalability and adaptability of both applications. Additionally, all of our repositories were managed using the following [Git Workflow Guidelines](https://github.com/ISIS3510-202410-Team23/Backend/wiki/Git-Workflow). Finally, we underscore the ethical implications guiding our actions in the ethics video. 

# Table of contents

1. [Selected Business Questions](#selected-business-questions)
    1. [Type 2: Direct User Improvement](#type-2-direct-user-improvement)
    2. [Type 3: New or Deprecated/Updated Features](#type-3-new-or-deprecatedupdated-features)
    3. [Type 4: Benefits from Data](#type-4-benefits-from-data)
    4. [Type *: Combination of Types](#type--combination-of-types)
2. [Analytics Pipeline](#analytics-pipeline)
    1. [Overview](#overview)
    2. [Pipeline Design and Process](#pipeline-design-and-process)
3. [Architectural Design](#architectural-design)
    1. [System Architecture](#system-architecture)
    2. [Flutter Architecture](#flutter-architecture)
    3. [Swift Architecture](#swift-architecture)
4. [List of Implemented Features](#list-of-implemented-features)
5. [Ethics Video](#ethics-video)
6. [Application Releases & Demos](#application-releases--demos)
    1. [Flutter](#flutter)
    2. [Swift](#swift)


# Selected Business Questions
This sprint focuses on implementing specific business questions within our analytics system through an interactive Power BI dashboard. Each question is aimed at enhancing our understanding of customer behavior and business operations.

## Type 2: Direct User Improvement

### How many days have passed since the user last left a review?
This question is answered directly in the app. What happens is the following: a user will leave a review and trigger a notification to be sent in exactly 4 days telling them that they haven't a review in a while. Every time they make a new review, the previous notification is cancelled and a new one is triggered. Keep in mind that notifications have to be allowed! In order to do this, you have to sign in if it's your first time using the app, and sign out and back in if it's not.

This is what the notification looks like:

<a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/e41929e7-462f-4c5e-a1ca-7fe11ac9c1be"> <img alt="days-since-last-review-notification" width="600" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/e41929e7-462f-4c5e-a1ca-7fe11ac9c1be"> </a>

## Type 3: New or Deprecated/Updated Features

### What sections of the review are not being filled?
- Visualization: Dashboard Cards
- Description: The first image with cards shows the percentage and count of titles, content, and images that are not being filled in the reviews.
- Utility: Helps identify areas where the review process might be streamlined to encourage complete data entry.

![imagen](https://github.com/ISIS3510-202410-Team23/Backend/assets/78111596/f76e861e-579c-4b0d-a12d-91df7470eaa8)

### How often (in a monthly period) has the user left a review for a food option?
- Visualization: Line Graph of Reviews Over Time
- Description: The line graph displays the number of reviews created over time with the ability to filter by year, month, day, user, and food type.
- Utility: Provides a time-based analysis of user activity and review frequency for different food options.

![imagen](https://github.com/ISIS3510-202410-Team23/Backend/assets/78111596/86be4ebe-8ce6-4a95-b8df-7e8ed573e61a)


## Type 4: Benefits from Data

### What area has the highest concentration of reviewed restaurants?
- Visualization: Geolocation Map
- Description: The map visualization with bubble sizes represents the number of reviews per restaurant location.
- Utility: Assists in understanding geographical trends and where customers are more engaged in reviewing.

![imagen](https://github.com/ISIS3510-202410-Team23/Backend/assets/78111596/d47ed92f-ef10-429a-a408-3136c9e8f541)


### What kind of food are the most reviewed restaurants offering?
- Visualization: Ratings Table and Food Type Bar Chart
- Description: The table provides stats ratings for restaurants along with a bar chart below that details the types of foods offered.
- Utility: Enables the identification of popular food trends and successful restaurant offerings.

![imagen](https://github.com/ISIS3510-202410-Team23/Backend/assets/78111596/9e83d2f9-6aa6-4e96-acf8-2b97ad793735)


## Type *: Combination of Types

### How many reviews have pictures in them?
- Visualization: User Review Table
- Description: A table details the amount of reviews and the percentage that includes images.
- Utility: Highlights the engagement level of users with visual content in their reviews.

![imagen](https://github.com/ISIS3510-202410-Team23/Backend/assets/78111596/2d6a3a2c-6a3a-41d9-a3c7-732d00b4dce5)


### What are the highest reviewed restaurants?
- Visualization: Restaurant Review Ratings Table
- Description: A table shows ratings and averages for each restaurant, offering insights into top-performing establishments.
- Utility: Helps recognize leading restaurants that excel in customer satisfaction.

![imagen](https://github.com/ISIS3510-202410-Team23/Backend/assets/78111596/6f17f460-0458-43e5-aa27-fe1a5842eba4)

[Back to top](#table-of-contents)

# Analytics Pipeline
You can access the analytics dashboard through the next link:
- [Analytics Dashboard in Power BI](https://github.com/ISIS3510-202410-Team23/Analytics)
## Overview
Our analytics pipeline is designed to extract data from a Firestore database, which is inherently non-relational (NoSQL), and transform it into a structured format suitable for analysis with Power BI, a tool that operates more efficiently with relational data.
![image](https://github.com/ISIS3510-202410-Team23/Backend/assets/61592394/37e2c19b-8f58-4df4-902e-b592d36ae070)


## Pipeline Design and Process
The process begins with the use of Python scripts to query Firestore collections. Firestore's document-model database presents a challenge when interfacing with Power BI's preference for relational data. To overcome this, we developed a pipeline that transforms collections into a relational format by creating tables and defining relationships between them.

### Data Collections and Transformation
Three primary Firestore collections are used:

- categories
- reviews
- spots
These collections contain various fields relevant to the reviews and categorization of restaurants and their offerings.

For fields that reference another collection (e.g., categories referenced in reviews and spots), we establish relational tables, ensuring that the relationships between these entities are preserved. The tables are interconnected through unique identifiers (IDs).

### Modelling Diagram
Once the tables are structured and the relationships defined, the data is exported into CSV files. These CSV files are then ingested by Power BI for dashboard visualization and interaction. The modelling diagram that resulted in Power BI details the tables and their relationships obtained from the analytics pipeline:

![imagen](https://github.com/ISIS3510-202410-Team23/Backend/assets/78111596/1b9d9ae0-eed5-4fa6-ab71-22c791322a61)

reviews:
- Contains fields such as cleanliness, content, date, foodQuality, imageUrl, review_id, service, title, and user_id.
- Links to spots_reviews through review_id.

spots_reviews:
- A junction table that relates spots to reviews, establishing a many-to-many relationship.
- Contains restaurant_id and review_id.

spots:
- Contains latitude, longitude, name, price, and restaurant_id.
- Links to spots_categories through restaurant_id.

reviews_categories:
- A junction table that connects reviews to their respective categories.
- Contains category_id and review_id.

categories:
- Contains category_id and category_name.
- Linked to reviews and spots through reviews_categories and spots_categories tables, respectively.

spots_categories:
- A table that associates restaurants (spots) with various food categories.
- Contains category_id.

[Back to top](#table-of-contents)

# Architectural Design

## System Architecture
The system architecture follows a call-return architectural style, where each application (Swift + Flutter) will invoke functionalities in the two backend services, Firebase and the Foobook API.

![system-archi](https://github.com/ISIS3510-202410-Team23/Backend/assets/61592394/b713d193-801f-416f-878d-675f1df93a25)


In the following diagram we have two backend services:

- A SaaS service, Firebase. This server is managed by Google Cloud and is in charge of storing all the data of the application. Both the applications and the analytics pipeline will need to communicate with firebase to perform operations on said data. We chose a SaaS service for our database since it handled all the database management and allowed us to focus on developing the application and connecting to the database with the already developed SDK provided by Google.
- A proprietary API which we developed using FastAPI. This server is managed with FL0, a free web-based management service that allows for fast deployment. We created a docker image that was then built and deployed on an endpoint. In this case, we decided to develop this API in python with FastAPI because it was not required to have multiple CRUD operations and complex calculations. The endpoint developed is also very straightforward, and does not reveal any sensitive data of the user or the application itself.

Additionally we have our frontend components. First, we have an analytics dashboard which will be accessed by our analytics persona through a computer and a web browser. As explained earlier, the dashboard is constructed with data from Firebase which is first processed and then ingested into PowerBI. To the right we find our two applications, the iOS oriented app, developed with Swift, and the Android app, developed with Flutter. 


## Flutter Architecture
![Flutter Architecture Diagram](https://github.com/ISIS3510-202410-Team23/Backend/assets/77993013/41d68a83-e7eb-4ce1-9c5d-27238a6bb2a6)

### Architecture Pattern: 

For our Flutter application we decided to use BLoC architecture, one of the most used for development of apps in this language. This pattern could be broken down into: UI widgets, BLoC, Domain, and data.

1. **UI Widgets**: The UI layer remains responsible for rendering the user interface and capturing user interactions. Once the user interacts with it, this layer triggers events and communicates them to the BLoC components. Additionally it updates the UI based on changes in the application state.

2. **BLoC**: The Business Logic Component (BLoC) layer acts as an intermediary between the UI and Domain layers. It is primarily responsible for managing the application's state and implementing business logic. The Bloc receives events from the UI layer, processes them, and updates the application state accordingly. It may also interact with repositories to fetch or update data as needed.

3. **Domain**: This layer contains repositories responsible for handling data access and storage operations. Each repository abstracts the data it interacts within the data layer. Repositories provide methods for querying, fetching, and updating data. The Bloc interacts with repositories to perform data operations required by the application.

4. **Data**: The data layer handles interactions with external data sources such as databases, APIs, or repositories. It is responsible for fetching, storing, and managing data used by the application.


### Design Patterns: 
The following diagram illustrates the use of the service adapter and repository patterns:

![image](https://github.com/ISIS3510-202410-Team23/Backend/assets/78000303/f73916ef-8de3-4c6b-b3b2-bdc3e7d64576)


* **Service Adapter**: We decided to use a service adapter pattern for our login implementation. This allows objects with incompatible interfaces to work together by providing a bridge between them. It promotes code reusability, modularity, and maintainability by allowing new functionality to be integrated with existing code without requiring extensive changes. In our case it allows us to use the authentication services provided by google and firebase as part in our application while not being affected by changes made in our provider's services.

* **Repository**: We implemented the Repository pattern in our Flutter application to encapsulate the logic of data access from Firebase Firestore. This decision was driven by our need to keep the application's business logic separate from the data layer. By doing so, we've created a more modular and maintainable codebase. The Repository pattern allowed us to abstract the specifics of Firebase Firestore, making our application more flexible and easier to adapt to changes. This layer acts as a bridge that communicates with the Firestore database, ensuring that data flows smoothly into our app and that our UI components remain agnostic of the data source.

* **Data Transfer Objects (DTO)**: We utilized Data Transfer Objects (DTOs) to efficiently transfer data between our application and Firebase Firestore. DTOs helped us streamline the process of fetching data from Firestore and presenting it within our application. By mapping the Firestore documents into our own DTOs, we've gained better control over the data structure and types, making our data handling more type-safe and predictable.

## Swift Architecture

The following components diagram shows an overview of the Swift architecture and its use of the MVVM architectural pattern.

![swift-mvvc](https://github.com/ISIS3510-202410-Team23/Backend/assets/61592394/8c3c1ed3-aa91-4e4d-93a6-05bc8585c644)
### Architecture Pattern: 

We follow the **MVVM** pattern. This is the standard pattern for SwiftUI Applications, and is widely used in software development, particularly for building user interfaces. The following passage will describe how we are using each layer:

1. **Model**: Our model layer is composed of structs that define the structure and behavior of your application's data entities. This is important for keeping the data representation coherent since our database is not applying any rules to our data. Here we are encapsulating the business logic therefore maintaining data integrity and consistency across our application.

2. **ViewModel**: Our ViewModel layer contain the presentation logic, formatting data for display, handling user interactions, and coordinating with the Model layer. They also expose properties and methods that Views can bind to, allowing for seamless updates of the UI when data changes.

3. **View**: For our views, we are using SwiftUI components to create the user interface elements like buttons, text fields, lists, etc. It _observes_ (using the observer pattern) changes in the ViewModel and updates itself accordingly.

The following class diagram illustrates the use of the Singleton, DAO and Repository patterns. This same implementation is followed for the other domain entities, Reviews and Categories, with their respective methods. 

![swift-class](https://github.com/ISIS3510-202410-Team23/Backend/assets/61592394/546af0c7-80a3-4ee9-88c0-11c25ec6f552)

### Design Patterns:
   - **Singleton**: used to create a single instance of a class and to make sure no other instances are created. This is a common pattern to use throughout Swift to access services such as Background Task schedulers and the Google Sign In SDK. We also implemented this pattern within the implementation of the DAO pattern, where there is a single instance of each concrete DAO object. This is useful because it guarantees we only manage one connection to the database. 
   - **Data Access Object (DAO)**: used by the repository to access the database information without knowledge of the vendor. As shown in the class diagram above, there is a protocol DAO that defines the methods it exposes to the repository and that any concrete DAO must implement. In this case we have a Firebase implementation to connect with our database. This pattern is useful because it decouples the data logic from the business and visualization logic. This means that if we decide to move to a different database further down the line, the changes will be concentrated on a small portion of the code and will be easy to implement. 
   - **Repository**: this pattern is further used to abstract the querying of database information, creating a facade for the ViewModels which use the corresponding repositories. This pattern serves as a mediator between the domain and the data mapping layers (in our case the DAO) and further aids in decoupling the business logic from the views.
   - **Observer**: this pattern is a key part of the MVVM pattern, since it allows for communication between the Views and ViewModels, but it is also has other interesting applications inside our code, like the `LocationService.swift`. The pattern is used for declaring the user location as an observed variable, that other parts of the code can use for getting this location. It needs to be an observable since this sensor is constantly updating, therefore our application components also need to know when the location was updated. This is using the `CoreLocation` framework present in the Core Services layer in the iOS stack.

[Back to top](#table-of-contents)

# List of Implemented Features
1. Location between user and spot on the Browse View (GPS Sensor)
2. Notification reminding the user to leave a review if they haven’t done so in a while.
   - Answers the following type 2 business question: How many days have passed since the user last left a review? (e.g. 4 days, then it is suitable to suggest the user to write a new review)
3. Notification when the user is on campus and it is lunchtime suggesting to find a spot for lunch on the app. (Context-aware, GPS usage)
4. For You page of recommended spots (Smart feature)
5. Authentication with Google
6. External Service Connection: Firebase Firestore, Cloud Storage. Backend Endpoints

[Back to top](#table-of-contents)

# Ethics video
You can watch our ethics video [here](https://youtu.be/4AgV3jeDcOo) or by clicking on the image.

<a href="https://youtu.be/4AgV3jeDcOo"> <img width="500" alt="ethics-video" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/1303321c-d1a8-4f14-91c2-f79b5f7d504f"> </a> <br>

[Back to top](#table-of-contents)

# Application Releases & Demos

## Flutter
The release for sprint 2 is [here](https://github.com/ISIS3510-202410-Team23/FlutterApp/releases/tag/v1.0.0)

Below you can find the video link to the Demo: 
https://youtu.be/wSXedHg5oeQ

## Swift
The release for sprint 2 is [here](https://github.com/ISIS3510-202410-Team23/SwiftApp/releases/tag/v1.0.0).

You can find our demo here: 

https://github.com/ISIS3510-202410-Team23/Backend/assets/61592394/10c30606-d426-4894-be8f-5d0ca8a2d226

And a screenshot of the context-aware notification:

![WhatsApp Image 2024-03-21 at 2 26 41 PM](https://github.com/ISIS3510-202410-Team23/Backend/assets/77981728/4e5bb513-8e46-4271-a4d9-995d47813d2a)

[Back to top](#table-of-contents)

