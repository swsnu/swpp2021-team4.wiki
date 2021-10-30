### Revised Version
Rev. 1.0&nbsp;&nbsp;&nbsp;2021-10-30&nbsp;&nbsp;&nbsp;Initial Version  

# System Architecture

# Design Details 
### Model
![model](https://user-images.githubusercontent.com/68706684/139522358-49c135e2-a55f-461d-93cf-2e775c597550.png)

### Views
![image](https://user-images.githubusercontent.com/68706684/139522390-52e80796-8b39-48c5-a1ce-b7c7e83fb09b.png)

1. `Sign Up Page` (/sign_up)
-	Signing up a new user
-	Duplicate check for ‘email’ and 'username'
-	If a user clicks ‘Sign up’ button -> moves to `Main Page`

2. `Sign In Page` (/sign_in)
-	Logging in with existing user account
-	If a user clicks ‘Sign up’ button -> moves to `Sign up page`
-	If a user clicks ‘Sign in’ button -> moves to `Main Page`

3. `NavBar`
-	Header block will always be on the top of the page
-	If a user is logged in, three buttons (“Create Route”, “My Page”, “Sign out”) will show up 
	- If a user clicks “Create Route” button -> moves to `My route create page`
- If a user clicks “My Page” button -> moves to `UserInfo Page`
- If a user clicks “Sign out” button -> user is logged out.
-  If a user is not logged in, two buttons (“Sign Up”, “Sign in”) will show up
- If a user clicks “Sign Up” button -> moves to `Sign Up` page
- If a user clicks “Sign in” button -> moves to `Login` page

4. `Main Page` (/main)
*  If a user enters location, duration, season, travel theme and transportation and clicks ‘Search’ button, routes that match search input are shown. 
* * If a user clicks one of those routes -> moves to `Other’s Detail Page`
* Contains information about Tripick: how users can utilize service

5. `Other's Detail Page` (/post/:id)
* Contains basic information about the route (author, location, days, season recommendation, theme) 
* If a user clicks ‘author’ tab -> moves to `User Info` Page
* Contains number of likes and comments regarding the route
* Contains daily routes, specific places that consist of each route, transportation information between each place on the left section of the page.
* Contains a map that marks route information
* If a user clicks ‘Add this route to cart’ button, 	
  1) If a user clicks “I’ll remember the folder on this page”, next time the user clicks another button, the route will be directly added to the same folder.
  2) If a user does not click “I’ll remember the folder on this page” button, same popup will appear each time the user clicks a button.

* If a user clicks ‘Add this to cart’ or ‘cart’ icon besides each place, the user can choose among several folders he or she created or can make a new folder to save the place or route. 
* If user clicks one of the folders I created, and press “select” -> another popup appears and says “Successfully added to cart! Do you want to go to Create page?”
  1) When the user clicks “Yes, I want to move!” -> moves to `My Route Create Page`
  2) When the user clicks “No, I want to stay!” -> stay
     Also, “Add this route to cart” button changes into “Delete this route to cart”
     If the user clicks “Delete this route to cart” -> popup appears that says “Are you sure?”
     1) When the user clicks “yes” -> the route is deleted from the cart 
     2) When the user clicks “no” -> no changes 

6. `My Route Create Page` (/post/create)
* If a user clicks ‘search’ button -> a list of tourist attractions within the specific region pops up. 
  1) if a user clicks one of the places among the list -> it should be added directly to the list of “Places” section
  2) if a user clicks ‘cancel button’ -> no changes made
* If a user clicks ‘search’ button and search specific place -> places that matches search input appear
* If user clicks toggle button besides each place-> information about the place such as category, address, contact info, and homepage link appears
* If a user clicks ‘delete’ button besides each place -> pop-up asking, “are you sure?” appears
  1) If the user clicks “yes” -> corresponding place is deleted from the “Places” section
  2) If the user clicks “no” -> no changes made
* When a user clicks one of the places in the “Places” section and drag and drop to the “My Routes” section-> the place the user selected should be added to My Routes.
* If a user clicks one the of the places in the “My Routes” section and drag and drop to the “Places” section-> the place the user selected is removed from “My Routes” and added to the “Places” section. 
* User can also write down additional information about the route such as location, days, and season recommendation
* If a user clicks “create” button-> moves to `My Route Page`

6. `My Route Edit Page` (post/:id/edit)
* If a user clicks ‘search’ button -> a list of tourist attractions within the specific region pops up. 
  1) if a user clicks one of the places among the list -> it should be added directly to the list of “Places” section
  2) if a user clicks ‘cancel button’ -> no changes made
* If a user clicks ‘search’ button and search specific place -> places that matches search input appear
* If a user clicks ‘delete’ button besides each place -> pop-up asking, “are you sure?” appears
  1) If the user clicks “yes” -> corresponding place is deleted from the “Places” section
  2) If the user clicks “no” -> no changes made
* If a user clicks one of the places in the “Places” section and drag and drop to the “My Routes” section-> the place the user selected should be added to My Routes.
* If a user clicks one the of the places in the “My Routes” section and drag and drop to the “Places” section-> the place the user selected is removed from “My Routes” and added to the “Places” section. 
* If a user clicks toggle button besides each place-> information about the place such as category, address, contact info, and homepage link appears
* User can also edit route information such as location, days, and season recommendation
* If a user clicks “update” button-> moves to `My Route Page`

7. `My Route Page` (/post/:id)
* If a user clicks “share” button -> moves to `Post Detail page`
* If a user clicks “Edit” button -> moves to `My Route Edit page`
* If a user clicks “Delete” button -> a pop-up asking, “Are you sure?” appears
  1) If the user clicks “yes” -> moves to previous page
  2) When the user clicks “no” -> stay at the same page with no changes made

8. `Post Detail Page` (/post/:id)
* Contains number of likes and comments regarding the route
* If a user clicks “Edit” button -> moves to `My Route Edit page`
* If a user clicks “Delete” button -> a pop-up asking, “Are you sure?” appears
  1) If the user clicks “yes” -> moves to previous page
  2) If the user clicks “no” -> stay at the same page with no changes made

9. `User Info Page` (/user_info/:id)
* Contains profile information about the user
* If the logged in user is same as the user in user page: 
    * If a user clicks “Edit My Profile” button -> moves to `Edit Profile page`
    * In the sidebar, user can either select the ‘folders’ toggle, ‘shared routes’ button, or ‘like routes’ button   
	*  If a user clicks ‘folders’ toggle -> folders the user created appear.   
           If a user clicks one of those folders -> three tabs (Saved Routes, Place in cart, Route in cart) appear.   
              i) If a user clicks ‘Saved Routes’ tab-> routes the user saved inside the folder appear.   
              ii) If a user clicks ‘Place in cart’ tab -> places the user added to the cart appear.   
              iii) If a user clicks ‘Route in cart’ -> routes the user added to the cart appear.   
    * If a user clicks ‘shared routes’ button -> routes the user shared appear
    * If a user clicks ‘like routes’ button -> routes the user pressed ‘like’ button should appear
* If the logged in user is different from the user in user page:    
    The route list the user shared with others should appear along with profile information. 

9. `Edit Profile Page` (/edit_profile)
-	A user can change ID/nickname/password
-	If a user clicks ‘Confirm Change’ button -> moves to `UserInfo Page` with changes saved

### Frontend Design
### Backend Design
The frontend and the backend exchange parsed json data using Restful API described below.
### **User**
| API                   | GET              | POST            | PUT              | DELETE                            |
| --------------------- | ---------------- | --------------- | ---------------- | --------------------------------- |
| user/signup/          | X                | Create new user | X                | X                                 |
| user/signin/          | X                | Sign in         | X                | X                                 |
| user/signout/         | X                | Sign out        | X                | X                                 |
| user/:id/             | Get user info    | X               | Edit user info   | X                                 |
| user/:id/folder/      | Get all folders  | Create folder   | X                | X                                 |
| user/:id/folder/:fid/ | Get a folder     | X               | Edit folder name | Delete folder </br>and components |
| user/:id/like/        | Get liked posts  | X               | X                | X                                 |
| user/:id/share/       | Get shared posts | X               | X                | X                                 |

- POST user/signup/
```
request : { email, password, username }
response : { }
```
- POST user/signin/
```
request : { email, password }
response : { }
```
- POST user/signout/
```
request : { authorization }
response : { }
```
- GET user/:id/
```
request : { }
response : { username, email, password }
```
- EDIT user/:id/
```
request : { username, email, password }
response : { }
```
- GET user/:id/folder/
```
request : { }
response : { folders }
```
Folders only include *id, name,* and *posts* fields. Each post only includes *id, thumbnail, title, author, like_count, comment_count,* and *is_shared* fields.
- POST user/:id/folder/
```
request : { folder_name }
response : {  }
```
- GET user/:id/folder/:fid/
```
request : { folder_name, posts }
response : {  }
```
Each post in posts only includes *id, thumbnail, title, author, like_count, comment_count,* and *is_shared* fields.
- PUT user/:id/folder/:fid/
```
request : { folder_name }
response : {  }
```
- DELETE user/:id/folder/:fid/
```
request : {  }
response : {  }
```
- GET user/:id/like/
```
request : { liked_posts }
response : {  }
```
Each post in liked_posts only includes *id, thumbnail, title, author, like_count, comment_count,* and *is_shared* fields.
- GET user/:id/share/ 
```
request : { shared_posts }
response : {  }
```
Each post in shared_posts only includes *id, thumbnail, title, author, like_count, comment_count,* and *is_shared* fields.
### **Post**
| API                    | GET                    | POST                   | PUT            | DELETE              |
| ---------------------- | ---------------------- | ---------------------- | -------------- | ------------------- |
| post/                  | Get posts              | Create post            | X              | X                   |
| post/search/           | Get post search result | X                      | X              | X                   |
| post/:id/              | Get post information   | X                      | Edit post info | Delete post         |
| post/:id/cart/         | X                      | Add post in cart       | X              | Remove post in Cart |
| post/:id/like/         | X                      | Like post              | X              | Unlike post         |
| post/:id/comment/      | Get comments on post   | Create comment on post | X              | X                   |
| post/:id/comment/:cid/ | X                      | X                      | Edit comment   | Delete comment      |

### **Place**
| API             | GET            | POST              | PUT             | DELETE               |
| --------------- | -------------- | ----------------- | --------------- | -------------------- |
| place/          | X              | Create place      | X               | X                    |
| place/:id/      | Get place info | X                 | Edit place info | Delete place         |
| place/:id/cart/ | X              | Add place in cart | X               | Remove place in Cart |

# Implementation Plan  

# Testing Plan   
### Unit Testing
Both Backend and Frontend should be tested. 
* For Backend, we will use Python unit test, especially Django's TestCase class.
* For Frontend, we will use Jest and Enzyme to test React and Redux. 

### Functional Testing
In Functional Testing, we will test whether RESTFUL APIs work as expected, specifically whether action that each API does and response that it renders are appropriate.Same as Unit Testing, both Backend and Frontend should be tested for Functional Testing.
* For Backend, we will use Python unit test, especially Django's TestCase class.
* For Frontend, we will use Jest and Enzyme to test React and Redux. 

### Acceptance and Integration Test
We will use Jest and Enzyme for acceptance test to check whether expected outcome occurs as a result of event changes.
For Integration Test, Travis CI will be used. 

### Testing goal
Achieving test coverage over 90% is our testing goal. We will check both our test accuracy and test coverage. 