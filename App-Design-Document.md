## Table of Contents
  * [App Design](#app-design)
    * [Objective](#objective)
    * [Audience](#audience)
    * [Experience](#experience)
  * [Technical](#technical)
    * [Screens](#Screens)
    * [External services](#external-services)
    * [Views, View Controllers, and other Classes](#Views-View-Controllers-and-other-Classes)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### App Design

#### Objective
Makestagram is a social photo sharing app based on Instagram. Users can upload photos (new or already taken) and share them with their followers. These follow relationships and the ability to like posts makes a huge part of the experience.

#### Audience
Makestagram is targeted at a younger audience of photo enthusiasts already familiar with social networking, who will use the app to keep their followers up-to-date on what they are doing throughout the day. (possible corporate use)

#### Experience
As the average user, I want to be able to quickly take a photo of me/my current location/activity for my friends to see them, without the clutter of a Facebook or the hassle o sending the pic to every one of my contacts.

[Back to top ^](#)

---

### Technical

#### Screens
* Launch screen
* Login screen
* Timeline
* Friends search and Follower Status
* Camera(-Roll)

#### External services
1. Services
  * Parse Server
2. Frameworks/Pods
  * Parse
  * ParseUI
  * ParseUIFBKit
  * ConvenienceKit
  * Bond

#### Views, View Controllers, and other Classes
* Views
  * Timeline View
  * Photo View
  * FriendsearchView
  * Login View
* View Controllers
  * TabBarViewController
  * TimelineViewController
  * PhotoViewController
  * FriendSearchViewController
* Other Classes
  * PhotoTakingHelper
  * ParseHelper
  * ErrorHandling
  * PostTableViewCell
  * FriendSearchTableViewCell
  * Post

#### Data models
* User
* Follow
* Like
* Post

[Back to top ^](#)