### Revised Version
Rev. 1.0&nbsp;&nbsp;&nbsp;2021-10-30&nbsp;&nbsp;&nbsp;Initial Version <Br>
Rev. 1.1&nbsp;&nbsp;&nbsp;2021-11-13&nbsp;&nbsp;&nbsp;Revised Version  <Br>
Rev. 1.2&nbsp;&nbsp;&nbsp;2021-11-27&nbsp;&nbsp;&nbsp;Revised Version <Br>
Rev. 1.3&nbsp;&nbsp;&nbsp;2021-12-11&nbsp;&nbsp;&nbsp;Revised Version <Br>
Rev. 1.4&nbsp;&nbsp;&nbsp;2021-12-17&nbsp;&nbsp;&nbsp;Revised Version <Br>


# System Architecture
![System Architecture](https://user-images.githubusercontent.com/68706684/145794975-64188676-5d33-480c-93fc-768110012fd5.png)

# Design Details 
### Model
![model drawio](https://user-images.githubusercontent.com/68706684/145668525-c2b59233-7f2a-4471-a7fa-c44a29f7e4ae.png)

### Views
![image](https://user-images.githubusercontent.com/68706684/145668315-c22dbb2d-74cc-4f79-8a05-b79fea61e408.png)


0. `NavBar`
-	Header block will always be on the top of the page
-	If a user is logged in, three buttons (“Create Route”, “My Page”, “Sign out”) will show up 
	- If a user clicks “Create Route” button -> moves to `My route create page`
- If a user clicks “My Page” button -> moves to `UserInfo Page`
- If a user clicks “Sign out” button -> user is logged out.
-  If a user is not logged in, two buttons (“Sign Up”, “Sign in”) will show up
- If a user clicks “Sign Up” button -> moves to `Sign Up` page
- If a user clicks “Sign in” button -> moves to `Sign in` page
  
1. `Sign Up Page` (/signup)
-	Signing up a new user
-	Duplicate check for ‘email’ and 'username'
-	If a user clicks ‘Sign up’ button -> gets signed in automatically and moves to `Main Page`

2. `Sign In Page` (/signin)
-	Logging in with existing user account
-	If a user clicks ‘Sign up’ button -> moves to `Sign up page`
-	If a user fills inputs with valid values and clicks ‘Sign in’ button -> moves to `Main Page`

3. `Main Page` (/main)
*  If a user enters location, duration, season, travel theme and transportation and clicks ‘Search’ button, routes that match search input are shown. 
* * If a user clicks one of those routes -> moves to `Other’s Detail Page`
* Contains service information about Tripick: how users can utilize service

4. `Post Detail Page` (/post/show/:id)
* Contains basic information about the route (author, location, days, season recommendation, theme) 
* If a user clicks ‘author’ name -> moves to `User Info` Page
* Contains number of likes and comments regarding the route, if this post is shared.
* Contains daily routes, specific places that consist of each route, transportation information between each place on the left section of the page.
* Contains a map that marks route information
* If a user clicks ‘Add this to cart’ or ‘cart’ icon besides each place, the user can choose among several folders he or she created or can make a new folder to save the place or route. 
* If user clicks one of the folders I created, and press “select” -> another popup appears and says “Successfully added to cart!”.
* Contains number of likes and comments regarding the route

* When logged user is author
  * If a user clicks “Edit” button -> moves to `Create/Edit Post Page`
  * If a user clicks “Delete” button -> a pop-up asking, “Are you sure?” appears
  1) If the user clicks “yes” -> moves to previous page
  2) If the user clicks “no” -> stay at the same page with no changes made
  * Before the post is shared, user can see 'share' button next to edit and delete buttons. The button disappears after the post is shared.

* When logged user is not author
  * Instead of edit, delete and shared (if not shared), logged user can see 'Add this route to cart' button. If a user clicks ‘Add this route to cart’ button, the user get a pop-up that says "Successfuly added to cart!".

5. `Create/Edit Post Page` (/post/create)
* `Create` : All the users can see two modals when they enter `Create Page`. The first one shows a list of folders the user has created. Not only showing the list, user can edit the name of each folder and add a new one. After clicking one of the folders, user should click 'select' button. Then, the second modal appear, which is for the base route. It has a list of routes saved on the folder which was selcted on the previous modal, and 'empty route' button. If the user click a route on the list and click 'select' button, the modal disappears and the places and transportation of the route appear on `My Route` section. Instead, if the user click 'empty route' and 'select' button, `My Route` section is set empty.
* `Edit` : Users don't see any of modals. Instead, all the inputs on this page are filled with the original information.

* Header
  * User can write down additional information about the route such as title, location, days, season recommendation, theme and availablility without car.
  * If a user is creating, the user can see “create” button. -> moves to `My Post Detail Page` after clicking the button.
  * If a user is editing, the user can see “edit” button -> moves to `My Post Detail Page` after clicking the button.
* `Places/Search` section   
  * As default, all the places on the selected folder is on the "Places" section.
  * If a user clicks "Search" button, search tab appears instead of "Places" tab. If a user searchs places with keywords, places that matches search input appear. 
  * If a user clicks one of 'cart' icons on the search result list, the place is added directly to the list of "Places" section. If a user clicks toggle button besides each place-> information about the place such as category, address, contact info, and homepage link appears.
  * If a user clicks "Places" button -> the user can see "Places" tab, instead of "Search" tab. Each place on the list has 'add' button and 'delete' button. If a user clicks 'add' button, the place is added on "My Routes" section. If a user clicks ‘delete’ button, the place is deleted from the “Places” section. Instead of clicking 'add' button, users can click one of the places in the “Places” section and drag and drop to the “My Routes” section. The place the user selected is added to My Routes, as well.
* `My Route` section
  * User can add and delete days of the trip by clicking 'add' button and 'delete' button placed on the top of this section.
  * Each place on this section also has a toogle button which has same function with the one on `Places` section. If a user clicks one the of the places in the “My Routes” section and drag and drop to the “Places” section-> the place the user selected is removed from “My Routes” and added to the “Places” section. 
  * User can also set each transportation between two places. If the user clicks the select input and selects one of transportations, calculated time appears on the right of select input.
* `Map` section
  * When the user select location on the header, the center of map is set automatically.

6. `User Info Page` (/user_info/:id)
* Contains profile image, email and username.
* If the logged in user is same as the user in user page: 
    * If a user clicks “Edit” button -> moves to `Edit Profile page`
    * In the sidebar, user can either select the ‘folders’ toggle, ‘shared routes’ button, or ‘like routes’ button   
	*  If a user clicks ‘folders’ toggle -> folders the user created appear.   
           If a user clicks one of those folders -> three tabs (Saved Routes, Place in cart, Route in cart) appear.   
              i) If a user clicks ‘Saved Routes’ tab-> routes the user saved inside the folder appear.   
              ii) If a user clicks ‘Place in cart’ tab -> places the user added to the cart appear. Each place has 'delete' button that makes the place removed from the folder.  
              iii) If a user clicks ‘Route in cart’ -> routes the user added to the cart appear. Each route has 'delete' button that makes the route removed from the folder.    
    * If a user clicks ‘shared routes’ button -> routes the user shared appear
    * If a user clicks ‘like routes’ button -> routes the user pressed ‘like’ button should appear
* If the logged user is different from the user in user page:    
    The route list the user shared with others should appear along with profile information. 

7. `Edit Profile Page` (/edit_profile)
-	Users can change profile image, nickname, and password.
- If a user change profile image by 'change image' input, preview of the image appear.
-	If a user clicks ‘Confirm Change’ button -> moves to `My Page` with changes saved.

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
  - onChangeInputs() - set user inputs when inputs are changed
  - onClickSearch() - call searchAction
  - onPressEnterSearch() - call onClickSearch() when enter key is pressed
  - onChangeRegion() - change regions and show city select input according to selected region
  - onChangeCity() - change cities according to selected city
2. **SearchResultList**
3. **Signin**
   - onChangeInputs(): change userInputs(with 'userEmail', 'userPassword' key)
   - onClickSignInButton() - call `POST 'user/signin/'`. Login user with 'userInputs' argument
   - onPressEnterKey() - call onClickSignInButton when user pressed enter key
4. **Signup**
  - onChangeInputs(): change userInputs(with 'userName', 'userPassword', checkUserPassword', 'userEmail' key)
  - validateForm() - check if all inputs are filled and validate email and password
  - onClickSignUpButton() - call `POST 'user/signup/'` api. Signup user 'userInputs' argument then redirect to MainPage
5. **PostDetail**
   - onClickAddPostCartButton() - show select folder modal when user clicks 'Add this route to cart' button
   - onClickAddPlaceCartButton() - show select folder modal when user clicks place's cart icon
   - onClickModalBackground() - close modal or stop adding post/place to cart 
   - onClickCloseModal() - close modal
   - onClickFolderSelect() - call cartPostAction when adding post to cart and call `POST '/place/:id/cart/:fid/` when adding place to cart
  - placeMapping() - render all the places and paths
   - onClickPostShareButton() - call `GET '/post/:id/share/'` when all the fields are filled
  - onClickPostLikeButton() - call `GET 'post/:id/like/`. Like the post
   - onChangeCommentInput() - set state according to comment input
   - onClickCommentCreateButton() - call `POST 'post/:id/comment/'`. Create new comment into the post
   - onClickCommentDeleteButton() - when the author is currently logged in user, call `DELETE 'post/:id/comment/:cid/'`. Delete the user's comment into the post
   - onClickPostDeleteButton() - call deletPostAction when button is clicked
6. **SelectFolderModal**
  - onClickFolder() - finish editing/creating if user was editing folder or creating a new folder
  - onClickEditFolder() - set state to edit folder
  - onClickMakeFolder() - set state to make a new folder
  - onChangeEditFolder() - change state when user writes a edited folder name
  - onChangeMakeFolder() - change state when user writes a new folder name
  - onCompleteEditFolder() - call `PUT 'user/:id/folder/:fd/edit/'` api. Edit folder name
  - onPressEnterEditFolder() - call the same api with onCompleteEditFolder() when enter key is pressed
  - onCompleteMakeFolder() - call `PUT 'user/:id/folder/:fd/new/'` api. Make a folder
  - onPressEnterMakeFolder() - call the same api with onCompleteMakeFolder() when enter key is pressed
7. **UserInfo**
8. **EditProfile**
    - onChangeInputs() - change state with the given input
    - onChangeFile() - change userProfile Image with the given input
    - onClickEditProfileButton() - call `PUT 'user/:id/'` api. edit user's profile with 'userInputs' data
9.  **CreateEditPost**
    - changeLocationQuery() - set state according to location input
    - onChangePlaceDescription() - set editing place state when user clicked 'edit description' button
    - onAddPlace() - set state when user added place to MyRoutes section
    - onEditPlace() - set state when user edited place description
    - onChangePath() - change path's transportation type. The kinds of Types are as follows: car, foot, bike and bus
    - onDeletePlace() - remove place from state
    - isPlaceInRoute() - check whether the place is on MyRoutes section
    - onClickRouteSubmitButton() - call `GET /post/:id/` and get base route when user selected a route on SelectRouteModal
    - onClickCreateEditButton() - call createPostAction to create new Post or call editPostAction to edit the original Post depending on from where user comes to this page. After calling api, user is redirected to the previous page
    - onChangePostInfoData() - save post data on postInfoState
    - onClickAvailableWithoutCar() - set state when user clicked 'availableWithoutCar' check input
    - onClickDay() - change current route tab as clicked day's route
    - onClickDeleteDay() - remove clicked day and move the places belonging that day to places tab
    - onClickAddIcon() - add one more day
    - onClickTabButton() - change type of left-most tab between 'search' and 'place'
    - onClickRoute() - set state when route is selected on SelectRouteModal
    - onClickCloseModal() - close SelectRouteModal and set empty route as base route
10. **MyPage**
    - onEditProfile() - change 'isSubmitted' state into true
    - onChangeEditFolder() - change folder name according to the user inputs
    - onClickEditFolder() - set folder inputs according to the inputs
    - onEditFolder() - call editFolderAction dispatch function & edit folder name
    - onPressEnterEditFolder() - call onEditFolder() when enter key is pressed
    - onDeleteFolder() - call deleteFolderAction dispatch function & delete selected folder
    - onClickFolder() - call `GET 'user/:id/folder/:fid/'` api. render all the posts and places that user added on the selected folder
    - onClickLike() - call `GET 'user/:id/like/'` api. Render all the posts that user liked
    - onClickShare() - call `GET 'user/:id/share/'` api. Render all the posts that user shared
    - onClickUncartPlaceCart() - call `DELETE 'place/:id/cart/'` api. Remove places in cart
    - onClickUncartPostCart() - call. `DELETE 'post/:id/cart/'` api. Remove posts in cart

### Components

1. **BasicUserInfo**
2. **CreateEditHeader**
  - onChangeRegion() - change regions and show city select input according to selected region
  - onChangeCity() - change cities according to selected city
3. **CreatePlaceCard**
4. **FolderList**
5. **Footer**
6. **Map**
    <!-- - onClickDropdownButton() - show the list of days. the list contains 'total' option
    - onClickDay() - change selectedDay state as select day. The map only shows markers of place belonging to that day

        ***Create/Edit page only**

   - onClickPlace() - if selectedDay state is 'total' and certain place is clicked, the markers belonging to same day with selected one are highlighted. And the 'currentTabDay' state of 'MyRoute' component is also changed -->
7. **MyRoutesSection**
    - movePlace() - drag clicked place inside create/edit page. If user drops the place inside route section, the order of the route rearranged depending on where user drops. If user drops the place inside places tab section, the place removed from route and add to place tab(cart).
    - renderDayButtons() - render day buttons
8. **NavBar**
    - navLink to MainPage
    - navLink to SignUpPage when not logged in
    - navLink to SignInPage when not logged in
    - navLink to CreateEditPostPage
    - navLink to UserInfoPage
    - onClickSignOutButton() - call `POST 'user/logout/'` api. Logout the user.
9. **Path**
  - onChangeSelectOption() - change path when select option is changed
10. **Place**
    <!-- - onClickDescription() - expand description section of specific place and also show place informations like address and contact.
    - onChangeDescription() - change the value of description as user input
    - onDragPlace() - drag clicked place inside create/edit page. If user drops the place inside route section, the order of the route rearranged depending on where user drops. If user drops the place inside places tab section, the place removed from route and add to place tab(cart) -->
    - appendToggle() - show place info
    - removeToggle() - hide place info
11. **PlaceItem**
12. **PlaceSearchSection**
  - isPlaceInCart() - check whether the place is on cart
  - onClickCartButton() - add place to cart
  - onDeleteCartButton() - remove place from cart
  - onPressEnterSearch() - show search result when enter key is pressed
  - onChangeSearchTabQuery() - set state when user put a keyword on search input
  - renderPlaceTab() - render place tab when user clicks place tab button
  - renderSearchTab() - render search tab when user clicks search tab button
13. **PostHeader**
  - postSeason() - set season state according to selected value of input
  - postTheme() - set theme state according to selected value of input
  - onClickEdit() - redirect to 'Edit Post Page'
14. **PostItem**
    - navLink to the PostDetailPage
    - navLink to the UserInfoPage
15. **SelectRouteModal**
16. **ServiceInfo**

### 3. Redux Reducers

<img width="780" alt="스크린샷 2021-10-30 오후 5 51 49" src="https://user-images.githubusercontent.com/53823950/139526673-f40dd754-6428-4d3b-b49c-8b9a5dcb5080.png">

### 4. Redux Action Creators

### (1) User Action


**[state]**

- loggedUser: user Object(`{ id: int, email: string, username: string, profile_image: string, folders: [] }`)

**[action]**

- **signupAction**(email: string, username: string, password: string)
  - `POST` (`/user/signup/`)
  - create new user with email, username and password

- **signinAction**(email: string, password: string)
  - `POST` (`/user/signin/`)
  - signin

- **signoutAction**(authorization: (sessionId))
  - `POST` (`/user/signout/`)
  - signout

- **editProfileAction**(authorization: (sessionId), user_id: number, profileImage: string, userName: string, password: string)
  - `POST` (`/user/${user_id}/edit/`)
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

- posts: `{ id: number,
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
  liked: boolean,
  pathList: PathType[] }`

- detailedPost: `{ id: number,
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
  liked: boolean,
  pathList: PathType[] }`

- selectedFolder: `{ id: number, name: string }`
  
- datedSorted: `{ id: number,
  thumbnail_image: string,
  title: string,
  author_name: string,
  author_id: number,
  like_count: number,
  comment_count: number,
  is_shared: boolean }`

- search: `{ id: number,
  thumbnail_image: string,
  title: string,
  author_name: string,
  author_id: number,
  like_count: number,
  comment_count: number,
  is_shared: boolean }`

- likeSorted: `{ id: number,
  thumbnail_image: string,
  title: string,
  author_name: string,
  author_id: number,
  like_count: number,
  comment_count: number,
  is_shared: boolean }`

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
  - FormDataType: { title: string, is_shared: boolean, header_image: string, days: string, theme: string, season: string, location: string, availableWithoutCar: boolean, folder_id: string, places: PlaceType }

<br>

- editPostAction(formData: FormDataType)
  - `POST('/post/${postId}/edit/')`
  - edit post with given data
  - FormDataType: { title: string, is_shared: boolean, header_image: string, days: string, theme: string, season: string, location: string, availableWithoutCar: boolean, folder_id: string, places: PlaceType }

<br>

- deletePostAction(postId: number)
  - `DELETE('/post/${postId}/edit/')`
  - delete post
  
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
| post/:post_id/routes/         | Get post place info    | X                      | X              | X                   |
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
`path_list` and `pathList` fields are respectively added to request and response body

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
`pathList` field is added to response body

- GET post/:post_id/routes/ 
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
`path_list` and `pathList` fields are respectively added to request and response body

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

| URL                         | page               | Feature                                                    | Days | Sprints | Person            | Challenge                                       |
| --------------------------- | ------------------ | ---------------------------------------------------------- | ---- | ------- | ----------------- | ----------------------------------------------- |
|                             | NavBar             | redirection                                                | 1    | 3       | jeongwoo          |                                                 |
|                             | raw data           | raw data makeup                                            | 3    | 3       | nayoung, jeongwoo |                                                 |
| /sign_up                    | SignUpPage         | user sign up                                               | 1    | 3       | nayoung, jeongwoo |                                                 |
| /sign_in                    | SignInPage         | user sign in                                               | 1    | 3       | nayoung, jeongwoo |                                                 |
| /main                       | MainPage           | search filters, sort                                       | 3    | 4       | mina              |                                                 |
|                             |                    | show search results                                        | 2    | 4       | mina              |                                                 |
|                             |                    | show serviceInfo, footer                                   | 1    | 5       | mina              |                                                 |
| /post/:id                   | PostDetailPage     | header                                                     | 1    | 3       | yebin             |                                                 |
|                             |                    | route render, place description&info toggle                | 1    | 3       | yebin             | retrieving place information from kakao map api |
|                             |                    | add place, post to cart                                    | 2    | 3       | yebin             |                                                 |
|                             |                    | select folder modal                                        | 2    | 3       | yebin             |                                                 |
|                             |                    | markups in map                                             | 1    | 4       | jeongwoo          |                                                 |
|                             |                    | (if author is current logged in user) edit ,delete post    | 1    | 4       | nayoung           |                                                 |
|                             |                    | likes, comments                                            | 2    | 4       | yebin             |                                                 |
|                             |                    | share post                                                 | 1    | 5       | nayoung           |                                                 |
| /post/create /post/:id/edit | CreateEditPostPage | header                                                     | 3    | 4, 5    | jeongwoo, nayoung |                                                 |
|                             |                    | add, delete days                                           | 1    | 5       | jeongwoo          |                                                 |
|                             |                    | markups in map                                             | 1    | 4       | jeongwoo          |                                                 |
|                             |                    | paths calculation                                          | 1    | 5       | jeongwoo          |                                                 |
|                             |                    | show place info                                            | 2    | 4       | jeongwoo          |                                                 |
|                             |                    | write and show place description                           | 1    | 5       | nayoung           |                                                 |
|                             |                    | drag and drop between My Routes&Places                     | 5    | 5       | yebin             | drag and drop feature implementation            |
|                             |                    | drag and drop between places in My Routes                  | 5    | 5       | yebin             |                                                 |
|                             |                    | upload images on S3                                        | 3    | 5       | nayoung           | S3 settings on Django                           |
| /user_info/:id              | UserInfo Page      | sidebar                                                    | 1    | 3       | mina              |                                                 |
|                             |                    | shared route, liked route                                  | 1    | 3       | mina, nayoung     |                                                 |
|                             |                    | edit folder                                                | 1    | 3       | nayoung           |                                                 |
|                             |                    | show and delete Saved Routes, Place in cart, Route in cart | 1    | 4       | mina, nayoung     |                                                 |
|                             |                    | delete folder                                              | 1    | 4       | nayoung           |                                                 |
| /edit_profile               | Edit Profile Page  | edit profile image/username/password                       | 1    | 3       | nayoung, yebin    |                                                 |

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
Achieving test coverage over  80% is our testing goal. We will check both our test accuracy and test coverage. 