Welcome to the Food Rescue social media website wiki!
# introduction to our project
## A brief description of the problem
In 2021, about 37% of the food in Israel worth NIS 21.3 billion was thrown into the trash, about half of which is edible.
(Calcalist 14.11.22) This also harms land, water and greenhouse gas emissions,
as well as in the various religions it is explained that it is forbidden to throw food that is fit for consumption into the trash.
## The purpose of the project
Our project deals with saving food in Israel and is intended to reduce as much as possible the throwing of edible food into the trash, we would like to build a website and an application that will serve as a platform for saving wasted food.
The platform that will be built will be a social network dedicated only to saving food, it will be possible to publish posts 
with a picture and description of food and the possibility to share location and contact information, and those who want to take the food can contact the publisher of the post or go to the location that was published in it. The system will 
encourage the people who deliver food in the form of tags or in the form of a rating and month/year excellence.
The platform will be adapted to the target audience (18-60 years old), and will be designed and characterized for them.
## Requirements 

### Functional requirements
1. The user will be able to create an account.
1. The user will be able to log into the account.
1. The user can publish a post.
1. The user can see his posts.
1. The user can edit his post.
1. The user can see posts of other users.
1. The user can see the profiles of other users.
1. The user can see the map of the people who advertise.
1. The user can send a message to the advertiser.
1. The user can Rate the advertiser.
1. The user can Rate the food.
1. The user can earn points on food advertising Posts.

### Non functional requirements
1. The website is available 24/7.
1. The site supports three languages which are Arabic/Hebrew/English.
1. The site supports dark mode.
1. The site is intended for ages 18 to 65.

## System Design Specifications (SDS)
### [Food-Rescue-social-platform-Project-UML.pdf](https://github.com/mohammadBelbesi/Food-Rescue-social-media-website/files/14394597/Food-Rescue-social-platform-Project-UML.pdf)
![Food-Rescue-social-platform-Project-UML](https://github.com/mohammadBelbesi/Food-Rescue-social-media-website/assets/118477016/25d75bdd-0daf-4dd8-96db-ad398129e8be)


## Use Case Templets

| Name | Login|
| --- | --- |
| Brief Description | The actor logs in to his account |
| Actors | Admin, User |
| Preconditions | The actor already has an account |
| Basic Flow | *1.* The actor chooses to log in to his account <br> *2.* The actor enters his mail and password <br> *3.* The system validates the mail and password<br> *4.* The system enables the user to enter his account <br>*5.* The actor enters his account |
| Exception Flow | *3a.* The actor enters an incorrect username or password <br> -The system informs the actor and doesn’t allow the actor to proceed |
| Postcondition | The actor enters his account | 

| Name | Share a Post|
| --- | --- |
| Brief Description | The  Advertiser User shares a post in the platform. |
| Actors | Advertiser User |
| Preconditions | The Advertiser User already has an account |
| Basic Flow | *1.* The Advertiser User chooses to log in to their account on the platform. <br> *2.* The Advertiser User enters their email and password. <br> *3.* The system validates the entered email and password. <br> *4.* Upon successful validation, the system enables the user to access their account. <br> *5.* The Advertiser User enters their account on the platform. <br> *6.* The Advertiser User choose to share a post by clicking on share button. <br> *7.* The Advertiser User upload a pictures for the food that he want to share. <br> *8.* The Advertiser User choose from the check boxes the information's he want to share in his post. <br> *9.* The Advertiser User click on save and share. |
| Exception Flow | *9a.* The Advertiser User didn't upload pictures for the food <br> -The system informs the Advertiser User and doesn’t allow him to share the post|
| Postcondition | The Advertiser User can see his post in home page and in his profile page|

| Name | View Posts|
| --- | --- |
| Brief Description | The actor views posts on the platform to discover available sharing food. |
| Actors | User |
| Preconditions | The User already logged into his account |
| Basic Flow | *1.* The user navigates to the "View Posts" section in the platform. <br> *2.* The system retrieves and displays a feed of posts containing information about available surplus food. <br> *3.* The user scrolls through the posts to browse available food options. <br> *4.* The user clicks on a specific post to view detailed information about the surplus food. <br> *5.* The system displays detailed information about the selected surplus food item. |
| Exception Flow | *2a.* If the user is not logged in, prompt them to log in before allowing access to the "View Posts" section. <br> *4a.* If there are technical issues (e.g., server error), notify the user and provide guidance. |
| Postcondition | The user successfully views a feed of posts containing information about surplus food items in the platform. The user can also access detailed information about specific surplus food items.|


| Name | View Profiles|
| --- | --- |
| Brief Description | The actor views profiles of other users in the platform to know more about them. |
| Actors | User |
| Preconditions | The user is registered and logged into the food-sharing platform. |
| Basic Flow | *1.* The user view posts by navigates and scrolling down. <br> *2.* The user choose to view the user profile of a specific post owner. <br> *3.* The user click on the profile picture of the post owner. <br> *4.* The system displays information about the selected user, such as their bio, posts, and sharing history. |
| Exception Flow | *3a.* If the user is not logged in, prompt them to log in before allowing access to the "View Profiles" section. <br> |
| Postcondition | The user successfully views profiles of other users in the platform, gaining insights into their activities, posts, and sharing history. |

| Name | View Food Points Map |
| --- | --- |
| Brief Description | The user can open the map and see all the locations of the posts food that is near to him. |
| Actors | User |
| Preconditions | The user is registered and logged into the food-sharing platform, and open the map |
| Basic Flow | *1.* The user clicks the map button.<br> *2.* the map will open and the user will be able to see all the locations.<br> *3.* The user can click at a location point on the map and can go to the post of the food.<br>|
| Exception Flow | If the user is not logged in, prompt them to log in before allowing access to the "View Food Points Map" section. <br> |
| Postcondition | The user can successfully view the food points on the map and go contact the publishers of the post in his area.|


| Name | Messaging advertisers |
| --- | --- |
| Brief Description | The user can send a message to advertiser to get more info about his post |
| Actors | User |
| Preconditions | The user is registered and logged into the food-sharing platform. |
| Basic Flow | *1.* The user sees a post. <br> *2.* The user clicks the advertiser and it will open new chat.<br> *3.* The user will write a message and click "send".<br>|
| Alternative Flows |*1.* The user click the map button.<br> *2.* the map will open and the user can see all locations.<br> *3.* The user can click on a location point on the map and can go to the post of the food.<br> *4.* The user clicks the advertiser and it will open a new chat.<br> *3.* The user will write a message and click "send".<br>|
| Exception Flow | If the user is not logged in, prompt them to log in before allowing access to the "Messaging advertisers" section. <br> |
| Postcondition | The user will be able to have a converstaion. and get more info about the post.|


| name | Rating advertisers |
| --- | --- |
| Brief Description | The user can rate other users from 1 to 5 stars |
| Actors | User |
| Preconditions | The user is registered and logged into the food-sharing platform. |
| Basic Flow | *1.* The user sees a post. <br> *2.* The user clicks the advertiser.<br> *3.* The user can rate advertisers 1-5 stars.<br>|
| Alternative Flows |*1.* The user can search another user with a username and rate 1-5 stars. <br>|
| Exception Flow | If the user is not logged in, prompt them to log in before allowing access to the "Rating advertisers" section. <br> |
| Postcondition | The rating of users rise/fail.|


| name | Earn points |
| --- | --- |
| Brief Description | The platform encourages to share food posts by users and therefore, the users receive points for publishing posts|
| Actors | User |
| Preconditions | The user is registered and logged into the food-sharing platform |
| Basic Flow | *1.* The user shares food in a post. <br>|
| Exception Flow | If the user is not logged in, prompt them to log in before allowing access to the "Earn points" section. <br> |
| Postcondition | The user recives 3 points and it apears in the profie|

