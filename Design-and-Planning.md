### Revised Version
Rev. 1.0&nbsp;&nbsp;&nbsp;2021-10-30&nbsp;&nbsp;&nbsp;Initial Version <Br>
Rev. 1.1&nbsp;&nbsp;&nbsp;2021-11-13&nbsp;&nbsp;&nbsp;Revised Version  <Br>
Rev. 1.2&nbsp;&nbsp;&nbsp;2021-11-27&nbsp;&nbsp;&nbsp;Revised Version <Br>
Rev. 1.3&nbsp;&nbsp;&nbsp;2021-12-11&nbsp;&nbsp;&nbsp;Revised Version <Br>

### Notice
Revised parts for sprint4 are marked as **<u>underline + bold</u>** style.

# **<u>System Architecture</u>**
![System Architecture 001](https://user-images.githubusercontent.com/68706684/145669645-f86f9d3f-f018-41f9-bab2-03063e2498c9.png)

# Design Details 
### **<u>Model</u>**
![model drawio](https://user-images.githubusercontent.com/68706684/145668525-c2b59233-7f2a-4471-a7fa-c44a29f7e4ae.png)

### **<u>Views</u>**
![image](https://user-images.githubusercontent.com/68706684/145668315-c22dbb2d-74cc-4f79-8a05-b79fea61e408.png)

1. `Sign Up Page` (**/signup**)
-	Signing up a new user
-	Duplicate check for ‘email’ and 'username'
-	If a user clicks ‘Sign up’ button -> moves to `Main Page`

2. `Sign In Page` (**/signin**)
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
- If a user clicks “Sign in” button -> **moves to `Sign in` page**

4. `Main Page` (/main)
*  If a user enters location, duration, season, travel theme and transportation and clicks ‘Search’ button, routes that match search input are shown. 
* * If a user clicks one of those routes -> moves to `Other’s Detail Page`
* Contains information about Tripick: how users can utilize service

5. `Other's Detail Page` (/post/:id)
* Contains basic information about the route (author, location, days, season recommendation, theme) 
* If a user clicks ‘author’ name** -> moves to `User Info` Page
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

7. `My Route Edit Page` (post/:id/edit)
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

8. `My Route Page` (/post/:id)
* If a user clicks “share” button -> moves to `Post Detail page`
* If a user clicks “Edit” button -> moves to `My Route Edit page`
* If a user clicks “Delete” button -> a pop-up asking, “Are you sure?” appears
  1) If the user clicks “yes” -> moves to previous page
  2) When the user clicks “no” -> stay at the same page with no changes made

9. `Post Detail Page` (/post/:id)
* Contains number of likes and comments regarding the route
* If a user clicks “Edit” button -> moves to `My Route Edit page`
* If a user clicks “Delete” button -> a pop-up asking, “Are you sure?” appears
  1) If the user clicks “yes” -> moves to previous page
  2) If the user clicks “no” -> stay at the same page with no changes made

10. `User Info Page` (/user_info/:id)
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

11. `Edit Profile Page` (/edit_profile)
-	A user can change ID/nickname/password
-	If a user clicks ‘Confirm Change’ button -> moves to `UserInfo Page` with changes saved

### Frontend Design

### 1. Component Organizations
**Containers**
<br/><br/>
<img width="756" alt="container1" src="https://user-images.githubusercontent.com/81066071/139526962-87938dbc-afae-4d48-9c1a-85e82f449878.png">
<img width="630" alt="container2" src="https://user-images.githubusercontent.com/81066071/139526968-a9240f3b-5763-4946-b89e-78fe338fb46c.png">
<br/><br/>
**Components**
<img width="791" alt="component3" src="https://user-images.githubusercontent.com/81066071/139527010-8a3a3d13-137d-442a-81bd-453dd6e9df6c.png">
<img width="789" alt="component4" src="https://user-images.githubusercontent.com/81066071/139527023-af38370a-eca8-49bf-81ec-5367f532c23e.png">

### 2. Component functionalities

### Containers

1. **Search**
   - onClickSearchButton() - call `GET 'place/search/'` api. Finds results that match search filters.
   - onChangeSearchForm(): change search filter(day, season, theme, transportation, location and keywords) inputs using useState hook
1. **SearchResultList**
2. **Signin**
   - onClickSignInButton() - call **`POST 'user/signin/'`**. Login user with 'userInputs' argument
   - onChangeInputs()- change userInputs(with 'userEmail', 'userPassword' key) by using useState hook
1. **Signup**
   - onClickSignUpButton() - call `POST 'user/signup/'` api. Signup user 'userInputs' argument then redirect to MainPage
   - onChangeInputs(): change userInputs(with 'userName', 'userPassword', checkUserPassword', 'userEmail' key) by using useState hook
1. **PostDetail**
   - onClickPostLikeButton() 
   - when the POST was not been liked, call `POST 'post/:id/like/'` api. Add the user's like to the post.
   - when the POST already been liked, call `DELETE 'post/:id/like'` api. Erase the user's like to the post.
   - onClickAddRouteCartButton() 
   - when 'isFolderRemebered' bool is false, open FolderSelectModal with the post.id, author.id, fromPlace
   - when 'isFolderRemembered' bool is true, call `POST 'post/:id/cart/'` api. Add the post into users' likes
   - onClickAddPlaceCartButton() 
   - when 'isFolderRemebered' bool is false, open FolderSelectModal with the place.id, author.id, fromPlace
   - when 'isFolderRemembered' bool is true, call `POST 'place/:id/cart/'` api. Add the place into users' likes
   - implement the author name as a navlink into UserInfoPage
   - onClickMapDayOption() - filters 'places' data inside the places that matches the user's selected day option
   - onClickEditPostButton() - if the author is currently logged user, it redirects to EditMyRoutePage
   - onClickDeletePostButton() - if the author is logged user, call `DELETE 'post/:id/'` api
   - onClickCommentCreateButton() - call `POST 'post/:id/comment/'`. Create new comment into the post
   - onClickCommentDeleteButton() - when the author is currently logged in user, call `DELETE 'post/:id/comment/:cid/'`. Delete the user's comment into the post
   - onClickCommentEditButton() - when the author is currently logged in user, call `PUT 'post/:id/comment/:cid/'`. Edit the user's comment into the post with 'newComment' data
2. SelectFolderModal
   - onClickAddFolder() - call `POST 'user/:id/folder/'` api. Create a new folder with 'folderName' argument
   - onClickCloseModal() - close the Modal
   - onClickFolderSelectButton()
   -  when 'fromPlace' is true, call `POST 'place/:id/cart/'`. add the place into users' cart
   - when 'fromPlace' is false, call `POST 'post/:id/cart/'`. add the post into user's cart and execute onClickMoveCreatePage()
   - onClickMoveCreatePage() - redirects to CreateEditRoutePage
3. **UserInfo**
4. **EditProfile**
    - onClickUploadImageButton() - call `PUT 'user/:id/'` api. edit user's profile with 'profileImage' data
    - onClickEditSubmitButton() - call `PUT 'user/:id/'` api. edit user's profile with 'userInputs' data
    - onChangeInputs() - change userEmail and userName with the given input
    - onChangeFile() - change userProfile Image with the given input
5. **CreateEditPost**
    - onClickCompleteButton() - call `POST 'post/'`api to create new Post or call `PUT 'post/:id/'` to edit the original Post depending on from where user comes to this page. After calling api, user is redirected to the previous page
    - onChangePostInfoData() - change one of the fields in header section
    - onClickToggleTabButton() - change type of left-most tab between 'search' and 'place'
    - onClickDayButton() - change current route tab as clicked day's route
    - onClickAddDayButton() - add one more day
    - onClickPathTransportation() - change path's transportation type. The kinds of Types are as follows: car, foot, bike and bus.
    - onClickDeleteDayButton() - remove clicked day and move the places belonging that day to places tab
6. **MyPage**
    - onEditProfile() - change 'isSubmitted' state into true
    - onChangeEditFolder() - change folder name according to the user inputs
    - onEditFolder() - call editFolderAction dispatch function & edit folder name
    - onDeleteFolder() - call deleteFolderAction dispatch function & delete selected folder
    - onClickFolder() - call `GET 'user/:id/folder/:fid/'` api. render all the posts and places that user added on the selected folder
    - onClickLike() - call `GET 'user/:id/like/'` api. Render all the posts that user liked
    - onClickShare() - call `GET 'user/:id/share/'` api. Render all the posts that user shared
    - **<u>onClickUncartPlaceCart() - call `DELETE 'place/:id/cart/'` api. Remove places in cart</u>**
    - **<u>onClickUncartPostCart() - call. `DELETE 'post/:id/cart/'` api. Remove posts in cart</u>**

### Components

1. **BasicUserInfo**
1. **NavBar**
    - onClickLogo() - redirect to MainPage
    - onClickSignUpTab() - redirect to SignUpPage
    - onClickSignInTab() - redirect to SignInPage
    - onClickSignOutButton() - call `POST 'user/logout/'` api. Logout the user.
    - onClickSearchTab() - redirect to MainPage
    - onClickCreateRouteTab() - redirect to CreateEditPostPage
    - onClickMyPageTab() - redirect to UserInfoPage
    - onCheckLoggedIn() - check whether the user is logged in or not

5.  **FolderList**
6. **Footer**
7. **Place**
    - onClickDescription(): expand description section of specific place and also show place informations like address and contact.
    - onChangeDescription(): change the value of description as user input
    - onDragPlace() - drag clicked place inside create/edit page. If user drops the place inside route section, the order of the route rearranged depending on where user drops. If user drops the place inside places tab section, the place removed from route and add to place tab(cart)
8. **Path**
9. **Map**
    - onClickDropdownButton() - show the list of days. the list contains 'total' option
    - onClickDay() - change selectedDay state as select day. The map only shows markers of place belonging to that day

        ***Create/Edit page only**

   - onClickPlace() - if selectedDay state is 'total' and certain place is clicked, the markers belonging to same day with selected one are highlighted. And the 'currentTabDay' state of 'MyRoute' component is also changed
10. **Search**
    - onChangeSearchQuery() - save changed search query text to 'searchQuery' state
    - onClickSearchButton() - call `GET 'place/search/'` api to get search results based on search query
    - onClickAddtoCartButton() - call `POST 'place/:id/cart/'` api to add specific place into current folder and to use it in 'place' tab
11. **MyRoutesSection**
    - movePlace() - drag clicked place inside create/edit page. If user drops the place inside route section, the order of the route rearranged depending on where user drops. If user drops the place inside places tab section, the place removed from route and add to place tab(cart).
12. **CreateEditHeader**
13. **CreatePlaceCard**
14. **PlaceItem**
15. **PlaceSearchSection**
16. **PostHeader**
17. **PostItem**
    - navLink to the PostDetailPage
18. **ServiceInfo**

### 3. Redux Reducers

<img width="780" alt="스크린샷 2021-10-30 오후 5 51 49" src="https://user-images.githubusercontent.com/53823950/139526673-f40dd754-6428-4d3b-b49c-8b9a5dcb5080.png">

### 4. Redux Action Creators

### (1) User Action


**[state]**

- loggedUser: user Object(`{ id: int, email: string, username: string, pass, profile_image: string, folders: [] }`)

**[action]**

- **signupAction**(email: string, username: string, password: string)
  - `POST` (`/user/signup/`)
  - create new user with email, username and password

- **signinAction**(email: string, password: string)
  - `POST` (`/user/signin/`)
  - signin

- **signoutAction**(authorization: (sessionId), email: string, password: string)
  - `POST` (`/user/signout/`)
  - signout

- **editProfileAction**(authorization: (sessionId), user_id: number, profileImage: string, userName: string, password: string)
  - `PUT` (`/user/${user_id}/edit/`)
  - edit user infomation

- addFolderAction(authorization: (sessionId), user_id: number, folder_name: string)
  - `POST` (`/user/${user_id}/folder/new/`)
  - add new folder of certain user

- editFolderAction(authorization: (sessionId), user_id: number, fid: string, formData: { folder_name: string })
    - `PUT` (`/user/${user_id}/folder/${fid}/edit/`)
    - edit folder name with given inputs

- deleteFolderAction(authorization: (sessionId), user_id: number, fid: number)
    - `DELETE` (`/user/${user_id}/folder/${fid}/delete/`)
    - delete specific folder

### (2) Post Action

**[state]**

- posts: {id: number,
  title: string,
  author_name: string,
  author_id: number,
  folder_id: number,
  folder_name: string,
  days: number,
  location: string,
  header_image: string,
  thumbnail_image: string,
  theme: string,
  season: string,
  is_shared: boolean,
  availableWithoutCar: boolean,
  comments: CommentType[],
  places: PlaceType[],
  like_counts: number,
  liked: boolean}[]

- detailedPost: {id: number,
  title: string,
  author_name: string,
  author_id: number,
  folder_id: number,
  folder_name: string,
  days: number,
  location: string,
  header_image: string,
  thumbnail_image: string,
  theme: string,
  season: string,
  is_shared: boolean,
  availableWithoutCar: boolean,
  comments: CommentType[],
  places: PlaceType[],
  like_counts: number,
  liked: boolean}

- selectedFolder: {id: number, name: string}
  
- datedSorted: {id: number,
  thumbnail_image: string,
  title: string,
  author_name: string,
  author_id: number,
  like_count: number,
  comment_count: number,
  is_shared: boolean}[]

- search: {id: number,
  thumbnail_image: string,
  title: string,
  author_name: string,
  author_id: number,
  like_count: number,
  comment_count: number,
  is_shared: boolean}[]

- likeSorted: {id: number,
  thumbnail_image: string,
  title: string,
  author_name: string,
  author_id: number,
  like_count: number,
  comment_count: number,
  is_shared: boolean}[]

**[action]**

- getPostAction(post_id)
  - `GET('/post/:post_id/')`
  - get specific post data and save it to redux state 'currentPost'
  
<br>

- getPostsAction()
  - `GET('/post/')`
  - get all posts objects

<br>

- cartPostAction(postId: number, folderId: number)
  - `GET` (`/post/${posdId}/cart/${folderId}/`)
  - put given post to the cart

<br>

- createPostAction(formData: FormDataType)
  - `POST('/post/create/')`
  - create new post with given data
  - FormDataType: {title: string, is_shared: boolean, header_image: string, days: string, theme: string, season: string, location: string, availableWithoutCar: boolean, folder_id: string, places: PlaceType}

<br>

- searchAction(searchForm: { keyword: string, season: string, location: string. days: string, theme: string, transportation: string })
  - `POST ('/post/search/')`
  - search other's posts with given filters

<br>

- getCommentsAction(postId: number)
  - `GET` `(/post/${postId}/comment/)`
  - get comment list of specific post

<br>


### Backend Design
The frontend and the backend exchange parsed json data using Restful API described below. Objects on json data inlcude all the fields if there is not any other statement.
### **User**
| API                          | GET                       | POST            | PUT              | DELETE                       |
| ---------------------------- | ------------------------- | --------------- | ---------------- | ---------------------------- |
| user/signup/                 | X                         | Create new user | X                | X                            |
| user/signin/                 | X                         | Sign in         | X                | X                            |
| user/signout/                | X                         | Sign out        | X                | X                            |
| user/:id/                    | Get user info             | X               | Edit user info   | X                            |
| user/:id/folder/             | Get all folders           | X               | X                | X                            |
| user/:id/folder/new/         | X                         | Create folder   | X                | X                            |
| user/:id/folder/:fid/        | Get a folder              | X               | X                | X                            |
| user/:id/folder/:fid/edit/   | X                         | X               | Edit folder name | X                            |
| user/:id/folder/:fid/delete/ | X                         | X               | X                | Delete folder and components |
| user/:id/like/               | Get liked posts           | X               | X                | X                            |
| user/:id/share/              | Get shared posts          | X               | X                | X                            |
| user/:id/posts/              | Get posts written by user | X               | X                | X                            |

- POST user/signup/
```
request : { email, password, username }
response : {  }
```
- POST user/signin/
```
request : { email, password }
response : { authorization, logged_user: { id, email, username, profile_image, folders : { id, name } } }
```
- POST user/signout/
```
request : { authorization }
response : { }
```
- GET user/:id/
```
request : { }
response : { id, email, username, profile_image, folders : { id, name } }
```
- PUT user/:id/
```
request : { authorization, profile_image, username, password }
response : { id, email, username, profile_image, folders : { id, name } }
```
- GET user/:id/folder/
```
request : { authentication }
response : { id, name, posts }
```
Each post only includes *id, thumbnail_image, title, author, like_count, comment_count,* and *is_shared* fields.
- POST user/:id/folder/new/
```
request : { authorization, folder_name }
response : { folder: { id, name } }
```
- GET user/:id/folder/:fid/
```
request : { authorization }
response : { my_posts, posts, places }
```
Each post in my_posts, posts only includes *id, thumbnail_image, title, author, like_count, comment_count,* and *is_shared* fields. Each place includes *id, name,* and *description*.
- PUT user/:id/folder/:fid/edit/
```
request : { authorization, folder_name }
response : { folder: { id, name } }
```
- DELETE user/:id/folder/:fid/delete/
```
request : { authorization }
response : {  }
```
- GET user/:id/like/
```
request : { authorization }
response : { liked_posts }
```
Each post in liked_posts only includes *id, thumbnail_image, title, author, like_count, comment_count,* and *is_shared* fields.
- GET user/:id/share/ 
```
request : { authorization }
response : { shared_posts }
```
Each post in shared_posts only includes *id, thumbnail_image, title, author, like_count, comment_count,* and *is_shared* fields.
- GET user/:id/posts/
```
request : {  }
response : { posts }
```
Each post in shared_posts only includes *id, thumbnail_image, title, author_name, author_id, is_shared, like_counts, comment_counts, location, days, season, theme, availableWithoutCar* and *created_at* fields.


### **Post**
| API                           | GET                    | POST                   | PUT            | DELETE              |
| ----------------------------- | ---------------------- | ---------------------- | -------------- | ------------------- |
| post/                         | Get all posts          | X                      | X              | X                   |
| post/search/                  | Get post search result | X                      | X              | X                   |
| post/create/                  | X                      | Create post            | X              | X                   |
| post/:post_id/                | Get post information   | X                      | X              | X                   |
| **<u>post/:post_id/routes/**</u>|**<u>Get post place info</u>**|**<u>X</u>**    | **<u>X</u>**   | **<u>X</u>**        |
| post/:post_id/share/          | Share post             | X                      | X              | X                   |
| post/:post_id/edit/           | X                      | X                      | Edit post info | Delete post         |
| post/:post_id/cart/:fid/      | X                      | Add post in cart       | X              | Remove post in Cart |
| post/:post_id/like/           | Like post              | X                      | X              | X                   |
| post/:post_id/comment/        | Get comments on post   | X                      | X              | X                   |
| post/:post_id/comment/create/ | X                      | Create comment on post | X              | X                   |
| post/:post_id/comment/:cid/   | X                      | X                      | Edit comment   | Delete comment      |
- GET post/  
```
request : {  }
response : { posts }
```
Each post includes *id, title, author_name, author_id, header_image, thumbnail_image, days, folder_id, is_shared, theme, comment, season, location* and *availableWithoutCar*. Each comment includes *content* and *comment*.
- POST post/create/
```
request : { authorization, title, header_image, thumbnail_image, days, folder_id, is_shared, theme, season, location, availableWithoutCar, places, path_list }
response : { id, title, author_name, author_id, header_image, thumbnail_image, days, folder_id, is_shared, theme, season, location, availableWithoutCar, places, pathList}
```
Each place in *places* should include all necessary fields. <br>
<u>**`path_list` and `pathList` fields are respectively added to request and response body**</u>

- POST post/search/ 
```
request : { keyword, days, location, theme, season, transportation }
response : { posts }
```
Each post in liked_posts only includes *id, thumbnail_image, title, author_name, author_id, like_count, comment_count,* and *is_shared* fields.
- GET post/:post_id/
```
request : {  }
response : { id, title, author_name, author_id, days, is_shared, theme, comments, season, location, availableWithoutCar, folder_id, folder_name, places, like_counts, liked, created_at, pathList }
```
Each comment in *comments* should include *id, content, author_id, username, profile_image* and *created_at*.
Each place in *places* should include all necessary fields. <br>
<u>**`pathList` field is added to response body**</u>

**<u> - GET post/:post_id/routes/ </u>**
```
request: {  }
response:{places}
```

- GET post/:post_id/share/
```
request : { authorization }
response : {  }
```
- PUT post/:post_id/edit/
```
request : { authorization, title, header_image, thumbnail_image, days, folder_id, is_share, theme, season, location, availableWithoutCar, places, path_list }
response : { id, title, author_name, author_id, header_image, thumbnail_image, days, folder_name, folder_id, is_share, theme, season, location, availableWithoutCar, places, pathList }
```
Each place in *places* should include all necessary fields. <br>
<u>**`path_list` and `pathList` fields are respectively added to request and response body**</u>

- DELETE post/:post_id/edit/
```
request : { authorization }
response : {  }
```
- POST post/:post_id/cart/:fid/
```
request : { authorization }
response : { folder: { id, name } }
```
- DELETE post/:post_id/cart/:fid/
```
request : { authorization }
response : {  }
```
- GET post/:post_id/like/ 
```
request : { authorization }
response : { like_counts }
``` 
- GET post/:post_id/comment/
```
request : {  }
response : { comments }
```
Each comment includes *id, content, author_id, username, created_at* and *profile_image*.
- POST post/:post_id/comment/create/
```
request : { authorization, content }
response : { id, content, username, created_at }
```
- PUT post/:post_id/comment/:cid/ 
```
request : { authorization, content }
response : { id, post_id, content, username }
```
- DELETE post/:post_id/comment/:cid/
```
request : { authorization }
response : {  }
``` 

### **Place**
| API                       | GET            | POST              | PUT             | DELETE               |
| ------------------------- | -------------- | ----------------- | --------------- | -------------------- |
| place/                    | X              | Create place      | X               | X                    |
| place/:place_id/          | Get place info | X                 | X               | X                    |
| place/:place_id/edit/     | X              | X                 | Edit place info | Delete place         |
| place/:place_id/cart/:fid | X              | Add place in cart | X               | Remove place in Cart |
- POST place/
```
request : { authorization, name, post_id, description, day, folder_id, latitude, longitude, homepage, phone_number, address, category }
response : { id, name, post_id, description, day, folder_id, latitude, longitude, homepage, phone_number, address, category  }
``` 
- GET place/:place_id/
```
request : {  }
response : { id, name, post_id, description, day, folder_id, latitude, longitude, homepage, phone_number, address, category }
``` 
- PUT place/:place_id/edit/
```
request : { authorization, description, day }
response : { id, name, post_id, description, day, folder_id, latitude, longitude, homepage, phone_number, address, category }
``` 
- DELETE place/:place_id/edit/
```
request : { authorization }
response : {  }
``` 
- POST place/:place_id/cart/:cid/
```
request : { authorization }
response : { folder : { id, name } }
``` 
- DELETE place/:place_id/cart/:cid/
```
request : { authorization }
response : {  }
``` 

# Implementation Plan  
There are a number of tasks for future sprints. However, some tasks need dependencies that have to be addressed before starting the tasks. For example, every model should be made first according to model design before writing Frontend components since there are several pages that should fetch model data. Additionally, our team will make raw data to test whether post detail page works as expected.   

| URL                         | page                          | Feature                                                    | Days         | Sprints         | Person                       | Challenge                                       |
| --------------------------- | ----------------------------- | ---------------------------------------------------------- | ------------ | --------------- | ---------------------------- | ----------------------------------------------- |
|                             | NavBar                        | redirection                                                | 1            | 3               | jeongwoo                     |                                                 |
|                             | raw data                      | raw data makeup                                            | 3            | 3               | nayoung, jeongwoo            |                                                 |
| /sign_up                    | SignUpPage                    | user sign up                                               | 1            | 3               | nayoung, jeongwoo            |                                                 |
| /sign_in                    | SignInPage                    | user sign in                                               | 1            | 3               | nayoung, jeongwoo            |                                                 |
| /main                       | MainPage                      | search filters, sort                                       | 3            | 4               |  **<u> mina</u>**                   |                                                 |
|                             |                               | show search results                                        | 2            | 4               | mina                         |                                                 |
|                             |                               | show serviceInfo, footer                                   | 1            | 5               |  **<u> mina</u>**                     |                                                 |
| /post/:id                   | PostDetailPage                | header                                                     | 1            | 3               | yebin                        |                                                 |
|                             |                               | route render, place description&info toggle                | 1            | 3               | ~~**mina,**~~ yebin          | retrieving place information from kakao map api |
|                             |                               | add place, post to cart                                    | 2            | 3               | ~~**mina,**~~ yebin          |                                                 |
|                             |                               | select folder modal                                        | 2            | 3               | yebin                        |                                                 |
|                             |                               | markups in map                                             | 1            | 4               | jeongwoo                     |                                                 |
|                             |                               | ~~**paths in map**~~                                       | ~~**2**~~    | ~~**4**~~       | ~~**jeongwoo**~~             | ~~**show path using kakaonavi api**~~           |
|                             |                               | (if author is current logged in user) edit ,delete post    | 1            | 4               | nayoung                      |                                                 |
|                             |                               | likes, comments                                            | 2            | 4               | yebin                        |                                                 |
|                             |                               | share post                                                 | 1            | **<u>5</u>**    | **<u>nayoung</u>**           |                                                 |
| /post/create /post/:id/edit | **<u>CreateEditPostPage</u>** | header                                                     | 3            | **<u>4, 5</u>** | **<u>jeongwoo, nayoung</u>** |                                                 |
|                             |                               | add, delete days                                           | 1            | **<u>5</u>**    | jeongwoo                     |                                                 |
|                             |                               | markups in map                                             | 1            | 4               | jeongwoo                     |                                                 |
|                             |                               | ~~**paths in map**~~                                       | ~~**2**~~    | ~~**4**~~       | ~~**jeongwoo**~~             |                                                 |
|                             |                               | paths calculation                                          | 1            | **<u>5</u>**    | jeongwoo                     |                                                 |
|                             |                               | show place info                                            | **<u>2</u>** | 4               | jeongwoo                     |                                                 |
|                             |                               | **<u>write and show place description</u>**                | **<u>1</u>** | **<u>5</u>**    | **<u>nayoung</u>**           |                                                 |
|                             |                               | drag and drop between My Routes&Places                     | 5            | **<u>5</u>**    | ~~**jeongwoo,**~~ yebin      | drag and drop feature implementation            |
|                             |                               | drag and drop between places in My Routes                  | 5            | **<u>5</u>**    | ~~**jeongwoo,**~~ yebin      |                                                 |
|                             |                               | ~~**upload images on S3**~~                                | ~~**3**~~    | ~~**5**~~       | ~~**nayoung**~~              | ~~**S3 settings on Django**~~                   |
| /user_info/:id              | UserInfo Page                 | sidebar                                                    | 1            | 3               | mina                         |                                                 |
|                             |                               | shared route, liked route                                  | 1            | 3               | mina, nayoung                |                                                 |
|                             |                               | edit folder                                                | 1            | 3               | nayoung                      |                                                 |
|                             |                               | show and delete Saved Routes, Place in cart, Route in cart | 1            | 4               | mina, nayoung                |                                                 |
|                             |                               | delete folder                                              | 1            | 4               | nayoung                      |                                                 |
| /edit_profile               | Edit Profile Page             | edit profile image/username/password                       | 1            | 3               | nayoung, yebin               |                                                 |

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
Achieving test coverage over **<u> 80%</u>** is our testing goal. We will check both our test accuracy and test coverage. 