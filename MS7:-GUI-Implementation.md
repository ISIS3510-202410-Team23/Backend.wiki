# Introduction
In this MicroSprint we complemented our previous Value Proposition and completed the implementation of the GUI for both applications. 

# Table of Contents
1. [Value Proposition](#value-proposition)
2. [UI/UX](#uiux)
   1. [Design](#design)
   2. [Video demos](#video-demos)
   3. [Implementation](#implementation)

# Value Proposition
Our application empowers students to effortlessly share and discover new dining spots around campus through authentic reviews. Browsing allows students to swiftly access details like price, distance, and food categories, tailored to their preferences. We simplify your rating experience by categorizing your meal and providing key insights on waiting time, price, cleanliness, and food quality. We expect to provide a platform that will allow members of the university to share their gastronomical experiences near campus with other members of the community. This community-driven approach will allow users to see others' opinions regarding the options around campus and use this as an input to find a place that suits their preferences.

We are aware that there are several apps such as Apparta and Google Maps that also offer users review functionality. On one hand, Apparta is an application that focuses on allowing its users to reserve a table at restaurants with the added value of a discount. Additionally, Google Maps also offers the option to review restaurants that are registered within the app. This feature allows users to rate and leave a comment about the place they will eat. On the other hand, Foodbook wants to provide a complete catalog of the gastronomical offer near campus and allow members of the university to make reviews. The main differentiating factor lies in the contents of the catalog. Apparta and Google Maps usually post locations that are formalized restaurants, but the university is full of informal places and options that deliver food near the campus. These informal options tend to be overlooked or are hard to come by, and our app will be a platform to improve the visibility of several “hidden gems”.

🆕 Our smart feature, a For You page which recommends users spots based on their reviews and ratings, adds value because it personalizes each users experience based on their tastes. It's a feature very common in social media apps today like Instagram and TikTok. We hope this feature encourages users to try new restaurants without feeling like they are going way out of their comfort zone.

🆕 Our context aware feature, which sends a notification when a user is on-campus during lunch time (12-2pm) as a reminder to use the app and review where they ate, adds value because it incites the user to use the app. This feature will keep the app in the mind of users during peak hours of use. 

# UI/UX

## Design


### Color Palette

![Group 43colors](https://github.com/ISIS3510-202410-Team23/Backend/assets/61592394/32806aa4-0c16-4eae-b54e-3ecb2a8c1595)

We chose this color palette because of its similarity to the base palette of both design systems. This invokes a sense of calm and familiarly in the user that invites them to use the app.

### Fonts

We use [Archivo Black](https://fonts.google.com/specimen/Archivo+Black) as the font for the app name. 

All other fonts are the default of the design systems for iOS and Android (SF Pro, Roboto).


### Icons & Images

The icon used are the default provided by the respective design systems for iOS and Android.

The image used in our login page is the following: 

<img height="400" alt="amanda-empathy-map" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/61592394/e62b0ea5-81ca-422c-bbb3-a150a893a98b"> <br>

Below you find the application icon for each of the platforms: <br>

| Android | iOS |
|--|--|
|<img height="300" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/61592394/cb5d47ab-e7ba-441a-a5ac-08e62746e2f0">| <img height="300" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/61592394/0718bf18-f952-450d-81d4-11059114cabc">

ℹ️ We chose to use the default fonts and icons to make the application evoke familiarity and ease of use. 

### UI Prototype

The complete prototype can be found [here](https://www.figma.com/file/iDL2L3f5ZJNcNygtHanP5y/Prototype-FoodBook?type=design&node-id=1%3A5&mode=design&t=Uqzi5vLIwR3w9Eay-1).

Note: the prototype was made using native iOS components but it was discussed internally that each subgroup will use the corresponding native components.

### Navigational Patterns

We use the pattern Bottom Navigation Bar pattern to navigate between main views. <br>

<img width="971" alt="Screenshot 2024-03-01 at 9 10 29 AM" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/61592394/3cec98db-1b70-4a3f-bebe-688446a61e80"> <br>

Furthermore, we use Route details to navigate between our Browse and the actual details.

## Video Demos

* [Swift | iOS](https://www.youtube.com/shorts/6ssRUSKuAwA)
* [Flutter | Android](https://youtu.be/84HvU53DPlc)

## Implementation

Below you will find the links to the releases of each respective application: 

* [Swift | iOS](https://github.com/ISIS3510-202410-Team23/SwiftApp/releases/tag/v0.0.1)
* [Flutter | Android](https://github.com/ISIS3510-202410-Team23/FlutterApp/releases/tag/v0.0.1)

This is a diagram of the navigation implemented.
<br>

<a href="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/1472e55b-b41c-449b-9d32-04103ed8baa7"> <img alt="navigation-diagram" width="1000" src="https://github.com/ISIS3510-202410-Team23/Backend/assets/69609680/1472e55b-b41c-449b-9d32-04103ed8baa7"> </a>
<br>

Note: if you click on the image you can view a larger version of it.
