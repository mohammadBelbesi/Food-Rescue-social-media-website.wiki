Welcome to the waste-food-website wiki!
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
### [waste-food-UML-diagram](https://github.com/mohammadBelbesi/waste-food-website/files/14043627/waste-food-diagram.pdf)
![waste-food-diagram](https://github.com/mohammadBelbesi/waste-food-website/assets/118477016/63bc8ff4-bb47-4522-92d0-fd33255a7217)
### Use Case Templets
 
| Name | Login|
| --- | --- |
| Brief Description | The actor logs in to his account |
| Actors | Admin, Advertiser User|
| Preconditions | The actor already has an account |
| Basic Flow | *1.* The actor chooses to log in to his account <br> *2.* The actor enters his mail and password <br> *3.* The system validates the mail and password<br> *4.* The system enables the user to enter his account <br>*5.* The actor enters his account |
| Exception Flow | *3a.* The actor enters an incorrect username or password <br> -The system informs the actor and doesn’t allow the actor to proceed |
| Postcondition | The actor enters his account | 

| Name | Share a Post|
| --- | --- |
| Brief Description | The  Advertiser User shares a post on the platform. |
| Actors | Advertiser User|
| Preconditions | The Advertiser User already has an account |
| Basic Flow | *1.* The Advertiser User chooses to log in to their account on the platform. <br> *2.* The Advertiser User enters their email and password. <br> *3.* The system validates the entered email and password. <br> *4.* Upon successful validation, the system enables the user to access their account. <br> *5.* The user enters their account on the platform. <br> *6.* The user choose to share a post by clicking on share button. <br> *7.* The user upload a pictures for the food that he want to share. <br> *8.* The user choose from the check boxes the informations he want to share with the other users. <br> *9.* The user click on save and share. |
| Exception Flow | *9a.* The actor didn't upload pictures for the food <br> -The system informs the actor and doesn’t allow the actor to share the post|
| Postcondition | The actor see his post in home page and in his profile page|

| Name | Login|
| --- | --- |
| Brief Description | The actor logs in to his account |
| Actors | Admin, Advertiser User|
| Preconditions | The actor already has an account |
| Basic Flow | *1.* The actor chooses to log in to his account <br> *2.* The actor enters his mail and password <br> *3.* The system validates the mail and password<br> *4.* The system enables the user to enter his account <br>*5.* The actor enters his account |
| Exception Flow | *3a.* The actor enters an incorrect username or password <br> -The system informs the actor and doesn’t allow the actor to proceed |
| Postcondition | The actor enters his account |

| Name | Login|
| --- | --- |
| Brief Description | The actor logs in to his account |
| Actors | Admin, Advertiser User|
| Preconditions | The actor already has an account |
| Basic Flow | *1.* The actor chooses to log in to his account <br> *2.* The actor enters his mail and password <br> *3.* The system validates the mail and password<br> *4.* The system enables the user to enter his account <br>*5.* The actor enters his account |
| Exception Flow | *3a.* The actor enters an incorrect username or password <br> -The system informs the actor and doesn’t allow the actor to proceed |
| Postcondition | The actor enters his account |