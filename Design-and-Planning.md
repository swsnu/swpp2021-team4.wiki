### Revised Version
Rev. 1.0&nbsp;&nbsp;&nbsp;2021-10-30&nbsp;&nbsp;&nbsp;Initial Version <Br>
Rev. 1.1&nbsp;&nbsp;&nbsp;2021-11-13&nbsp;&nbsp;&nbsp;Revised Version  <Br>
Rev. 1.2&nbsp;&nbsp;&nbsp;2021-11-27&nbsp;&nbsp;&nbsp;Revised Version <Br>

### Notice
Revised parts for sprint4 are marked as **<u>underline + bold</u>** style.

# System Architecture
![System Architecture drawio](https://user-images.githubusercontent.com/68706684/139525721-844f2c94-a672-4177-a74c-57d31f1bdab9.png)

# Design Details 
### **<u>Model</u>**
![model drawio](https://user-images.githubusercontent.com/68706684/143674214-cd44f750-bada-4829-bbcd-ea978df6ad7d.png)

### Views
![image](https://user-images.githubusercontent.com/68706684/139522390-52e80796-8b39-48c5-a1ce-b7c7e83fb09b.png)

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
1. ~~**FolderSelectModal**~~ => **<u>SelectFolderModal<u>**
   - onClickAddFolder() - call `POST 'user/:id/folder/'` api. Create a new folder with 'folderName' argument
   - onClickCloseModal() - close the Modal
   - onClickFolderSelectButton()
   -  when 'fromPlace' is true, call `POST 'place/:id/cart/'`. add the place into users' cart
   - when 'fromPlace' is false, call `POST 'post/:id/cart/'`. add the post into user's cart and execute onClickMoveCreatePage()
   - onClickMoveCreatePage() - redirects to CreateEditRoutePage
1. ~~**CommentContainer**~~ => **<u>Changed into Inline components in PostDetail.tsx</u>**
   - onClickCommentCreateButton() - call `POST 'post/:id/comment/'`. Create new comment into the post
   - onClickCommentDeleteButton() - when the author is currently logged in user, call `DELETE 'post/:id/comment/:cid/'`. Delete the user's comment into the post
   - onClickCommentEditButton() - when the author is currently logged in user, call `PUT 'post/:id/comment/:cid/'`. Edit the user's comment into the post with 'newComment' data
1. **UserInfo**
2. **EditProfile**
    - onClickUploadImageButton() - call `PUT 'user/:id/'` api. edit user's profile with 'profileImage' data
    - onClickEditSubmitButton() - call `PUT 'user/:id/'` api. edit user's profile with 'userInputs' data
    - onChangeInputs() - change userEmail and userName with the given input
    - onChangeFile() - change userProfile Image with the given input
3. **CreateEditPost**
    - onClickCompleteButton() - call `POST 'post/'`api to create new Post or call `PUT 'post/:id/'` to edit the original Post depending on from where user comes to this page. After calling api, user is redirected to the previous page
    - onChangePostInfoData() - change one of the fields in header section
    - onClickToggleTabButton() - change type of left-most tab between 'search' and 'place'
1. **<u>MyPage</u>**
    - **<u>onEditProfile() - change 'isSubmitted' state into true</u>**
    - **<u>onChangeEditFolder() - change folder name according to the user inputs</u>**
    - **<u>onEditFolder() - call editFolderAction dispatch function & edit folder name</u>**
    - **<u>onDeleteFolder() - call deleteFolderAction dispatch function & delete selected folder</u>**
    - **<u>onClickFolder() - render all the posts and places that user added on the selected folder</u>**
    - **<u>onClickLike() - render all the posts that user liked</u>**
    - **<u>onClickShare() - render all the posts that user shared</u>**

### Components

1. **NavBar**
    - onClickLogo() - redirect to MainPage
    - onClickSignUpTab() - redirect to SignUpPage
    - onClickSignInTab() - redirect to SignInPage
    - onClickSignOutButton() - call `POST 'user/logout/'` api. Logout the user.
    - onClickSearchTab() - redirect to MainPage
    - onClickCreateRouteTab() - redirect to CreateEditPostPage
    - onClickMyPageTab() - redirect to UserInfoPage
    - onCheckLoggedIn() - check whether the user is logged in or not
2. **PostItem**
    - navLink to the PostDetailPage
3. **ServiceInfo**
4. **Footer**
5. **~~Route~~** ⇒ **<u>changed to inline components</u>**
6. **Place**
    - onClickDescription(): expand description section of specific place and also show place informations like address and contact.
    - onChangeDescription(): change the value of description as user input
7. **~~DistanceTime~~** **<u>⇒ changed name to Path</u>**
8. **~~Comment~~** **<u>⇒ changed to inline components</u>**
9. **Map**
    - onClickDropdownButton() - show the list of days. the list contains 'total' option
    - onClickDay() - change selectedDay state as select day. The map only shows markers of place belonging to that day

        ***Create/Edit page only**

- onClickPlace() - if selectedDay state is 'total' and certain place is clicked, the markers belonging to same day with selected one are highlighted. And the 'currentTabDay' state of 'MyRoute' component is also changed
10. **~~Profile~~** **<u>⇒ changed to inline components</u>**
    - onClickEditProfileButton() - redirect to EditProfileInfoPage
11. **~~MyProfileTabs~~** **<u>⇒ turn component into EditProfile container</u>**
    - onClickFolderTitle() - call `GET 'user/:id/folder/'` api. Render all posts that the user made.
    - onClickFolder() -  call `GET 'user/:id/folder/'` api. Render all the folders that the user made.
    - onClickLikedPosts() - call `GET 'user/:id/like/'` api. Render all the posts that the user liked.
    - onClickSharedPosts() -  call `GET 'user/:id/share/'` api. Render all the posts that the user shared.
    - onClickPostTitle() -  redirect to PostDetailPage
    - onClickEditFolder() -  call `PUT user/:id/folder/:fid/'` api. Edit folder name with 'folderName' argument
    - onClickDeleteFolder() - call `DELETE 'user/:id/folder/:fid'` api. Delete the folder
    - onClickRemovePlaceCart() - call `DELETE 'place/:id/cart/'` api. Remove places in cart
    - onClickRemovePostCart() - call. `DELETE 'post/:id/cart/'` api. Remove posts in cart
12. **~~OtherProfileTabs~~** **<u>⇒ turn component into EditProfile container</u>**
    - onClickPostTitle(): redirect to PostDetailPage
13. **~~SearchTab~~** **<u>⇒ turn component into Search container</u>**
    - onChangeSearchQuery() - save changed search query text to 'searchQuery' state
    - onClickSearchButton() - call `GET 'place/search/'` api to get search results based on search query
    - onClickAddtoCartButton() - call `POST 'place/:id/cart/'` api to add specific place into current folder and to use it in 'place' tab
14. **~~MyPlaceList~~** **<u>⇒ combined with Place component</u>**
    - onDragPlace() - drag clicked place inside create/edit page. If user drops the place inside route section, the order of the route rearranged depending on where user drops. If user drops the place inside places tab section, the place removed from route and add to place tab(cart)
15. **~~MyRoutes~~** **<u>⇒ divided into MyRoutesSection component and CreateEditPost container</u>**
    - onClickDayButton() - change current route tab as clicked day's route
    - onClickAddDayButton() - add one more day
    - onDragPlace() - drag clicked place inside create/edit page. If user drops the place inside route section, the order of the route rearranged depending on where user drops. If user drops the place inside places tab section, the place removed from route and add to place tab(cart).
    - onClickPathTransportation() - change path's transportation type. The kinds of Types are as follows: car, foot, bike and bus.
    - onClickDeleteDayButton() - remove clicked day and move the places belonging that day to places tab
16. **<u>CreateEditHeader</u>**
    
    **<u>= header component which is used for CreateEditPost page</u>**
    
17. **<u>CreatePlaceCard</u>**
    
    **<u>= place card extracted from CreateEditPost page which supports drag and drop action</u>**
    
18. **<u>FolderList</u>**
    
    **<u>= lists of folders for request.user</u>**
    
19. **<u>PlaceItem</u>**
    
    **<u>= card item rendered from UserInfo page</u>**
    
20. **<u>PlaceSearchSection</u>**
    
    **<u>= search results for each place from KAKAO map api</u>**
    
21. **<u>PostHeader</u>**
    
    **<u>= header component which is used for PostDetail page</u>**

### 3. Redux Reducers

<img width="780" alt="스크린샷 2021-10-30 오후 5 51 49" src="https://user-images.githubusercontent.com/53823950/139526673-f40dd754-6428-4d3b-b49c-8b9a5dcb5080.png">

### 4. Redux Action Creators

### (1) User Action


**[state]**

- loggedUser: user Object(~~`{ id: int, email: string, username: string, pass, profile_image: string`~~ => <u>**`{ id: int, email: string, username: string, pass, profile_image: string, folders: [] }`**</u>)

**[action]**

- **signupAction**(email: string, username: string, password: string)
  - `POST` ~~('/signup/')~~ <u>**(`/user/signup/`)**</u>
  - create new user with email, username and password

- **signinAction**(email: string, password: string)
  - `POST` ~~('/signin/')~~ <u>**(`/user/signin/`)**</u>
  - signin

- **signoutAction**(authorization: (sessionId), email: string, password: string)
  - `POST` ~~('/signout/')~~ <u>**(`/user/signout/`)**</u>
  - signout

- **editProfileAction**(authorization: (sessionId), user_id: number, profileImage: string, userName: string, password: string)
  - `PUT` ~~('/user/:user_id/')~~ <u>**(`/user/${user_id}/edit/`)**</u>
  - edit user infomation

- <u>**addFolderAction(authorization: (sessionId), user_id: number, folder_name: string)**</u>
  - <u>**`POST` (`/user/${user_id}/folder/new/`)**</u>
  - <u>**add new folder of certain user**</u>

- <u>**editFolderAction(authorization: (sessionId), user_id: number, fid: string, formData: { folder_name: string })**</u>
    - <u>**`PUT` (`/user/${user_id}/folder/${fid}/edit/`)**</u>
    - <u>**edit folder name with given inputs**</u>

- <u>**deleteFolderAction(authorization: (sessionId), user_id: number, fid: number)**</u>
    - <u>**`DELETE` (`/user/${user_id}/folder/${fid}/delete/`)**</u>
    - <u>**delete specific folder**</u>

### (2) Post Action

**[state]**

- ~~currentPost: Post Object(`{title: string, author_id: number, header_img: string, days: number, folder_id: number, is_shared, theme, comment: [], season: string, location: object, availableWithOutCar: string}`)~~
  
- ~~folderList: folder Object(`{id: number, title: string, routes: [], places: []}[]`)~~

- <u>**posts: {id: number,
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
  liked: boolean}[]**</u>

- <u>**detailedPost: {id: number,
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
  liked: boolean}**</u>

- <u>**selectedFolder: {id: number, name: string}**</u>
  
- <u>**datedSorted: {id: number,
  thumbnail_image: string,
  title: string,
  author_name: string,
  author_id: number,
  like_count: number,
  comment_count: number,
  is_shared: boolean}[]**</u>

- <u>**search: {id: number,
  thumbnail_image: string,
  title: string,
  author_name: string,
  author_id: number,
  like_count: number,
  comment_count: number,
  is_shared: boolean}[]**</u>

- <u>**likeSorted: {id: number,
  thumbnail_image: string,
  title: string,
  author_name: string,
  author_id: number,
  like_count: number,
  comment_count: number,
  is_shared: boolean}[]**</u>

**[action]**

- getPostAction(post_id)
  - `GET('/post/:post_id/')`
  - get specific post data and save it to redux state 'currentPost'
  
<br>

- <u>**getPostsAction()**</u>
  - <u>**`GET('/post/')`**</u>
  - <u>**get all posts objects**</u>

<br>

- <u>**cartPostAction(postId: number, folderId: number)**</u>
  - <u>**`GET` (`/post/${posdId}/cart/${folderId}/`)**</u>
  - <u>**put given post to the cart**</u>

<br>

- <u>**createPostAction(formData: FormDataType)**</u>
  - <u>**`POST('/post/create/')`**</u>
  - <u>**create new post with given data**</u>
  - <u>**FormDataType: {title: string, is_shared: boolean, header_image: string, days: string, theme: string, season: string, location: string, availableWithoutCar: boolean, folder_id: string, places: PlaceType}**</u>

<br>

- <u>**searchAction(searchForm: { keyword: string, season: string, location: string. days: string, theme: string, transportation: string })**</u>
  - <u>**`POST ('/post/search/')`**</u>
  - <u>**search other's posts with given filters**</u>

<br>

- <u>**getCommentsAction(postId: number)**</u>
  - <u>**`GET` `(/post/${postId}/comment/)`**</u>
  - <u>**get comment list of specific post**</u>

<br>

- ~~editPost(authorization: (sessionId), post_id, post)~~
  - ~~`PUT('post/:post_id/')`~~
  - ~~edit specific post with post and save it to redux state 'currentPost'~~
  
<br>

- ~~deletePost(authorization: (sessionId), post_id)~~
  - ~~`DELELTE('post/:post_id/')`~~
  - ~~delete specific post~~

<br>

- ~~createPost(authorization: (sessionId), post)~~
  - ~~`POST('post/)`~~
  - ~~create new post with postData~~

<br>

- ~~getFolderList(authorization: (sessionId), user_id: number)~~
  - ~~`GET('/user/:user_id/folder/')`~~
  - ~~get folder List. Each contain places or routes~~
  
<br>

- ~~getSpecificFolder(authorization: (sessionId), user_id: number, folder_id)~~
  - ~~`GET('user/:folder_id/folder/:folder_id')`~~
  - ~~get specific folder data~~

- ~~createFolder(authorization: (sessionId), user_id: number, folder_name: string, folder_id: string)~~
  - ~~`POST('user/:folder_id/folder/')`~~
  - ~~create new folder with `folder_name` input~~
  
<br>

- ~~deleteFolder(authorization: (sessionId), user_id, folder_id)~~
  - ~~`DELETE('user/:user_id/folder/:folder_id/')`~~
  - ~~delete specific folder~~
  
<br>

- ~~editFolder(authorization: (sessionId), user_id: number, folder_id: number, title: string)~~
  - ~~`PUT('user/:user_id/folder/:folder_id/')`~~
  - ~~edit specific folder's title with title input~~
  
<br>

- ~~addPlaceToFolder(authorization: (sessionId), place_id: number, folder_id: number)~~
  - ~~`POST('place/:place_id/cart/')`~~
  - ~~add place to specific folder (folder_id is delivered into `POST` body)~~
  
<br>

- ~~deletePlaceFromFolder(authorization: (sessionId), place_id: number, folder_id: number)~~
  - ~~`DELETE('place/:place_id/cart/')`~~
  - ~~delete place from specific folder (folder_id is delivered into `DELETE`, body)~~
  
<br>

- ~~addPostToFolder(authorization: (sessionId), post_id: number, folder_id: number)~~
  - ~~`POST('place/:post_id/cart/')`~~
  - ~~add post to specific folder (folder_id is delivered into `POST` body)~~
  
<br>

- ~~deletePostFromFolder(authorization: (sessionId), post_id: number, folder_id: number)~~
  - ~~`DELETE('place/:post_id/cart/')`~~
  - ~~delete post from specific folder (folder_id is delivered into `DELETE`, body)~~


### Backend Design
The frontend and the backend exchange parsed json data using Restful API described below. Objects on json data inlcude all the fields if there is not any other statement.
### **<u>User</u>**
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
| <u>**user/:id/posts/**</u>   | <u>**Get posts written by user**</u> | <u>**X**</u>       | <u>**X**</u>       | <u>**X**</u>                            |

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
request : { <u>**authorization**</u> }
response : { shared_posts }
```
Each post in shared_posts only includes *id, thumbnail_image, title, author, like_count, comment_count,* and *is_shared* fields.
- <u>**GET user/:id/posts/**</u>
```
request : {  }
response : { posts }
```
<u>**Each post in shared_posts only includes *id, thumbnail_image, title, author_name, author_id, <u>**is_shared,**</u> like_counts, comment_counts, location, days, season, theme, availableWithoutCar* and *created_at* fields.**</u>


### **Post**
| API                           | GET                    | POST                   | PUT            | DELETE              |
| ----------------------------- | ---------------------- | ---------------------- | -------------- | ------------------- |
| post/                         | Get all posts          | X                      | X              | X                   |
| post/search/                  | Get post search result | X                      | X              | X                   |
| post/create/                  | X                      | Create post            | X              | X                   |
| post/:post_id/                | Get post information   | X                      | X              | X                   |
| post/:post_id/share/          | <u>**Share post**</u>  | <u>**X**</u>           | X              | X                   |
| post/:post_id/edit/           | X                      | X                      | Edit post info | Delete post         |
| post/:post_id/cart/:fid/      | X                      | Add post in cart       | X              | Remove post in Cart |
| post/:post_id/like/           | Like post              | X                      | X              | <u>**X**</u>        |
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
request : { keyword, days, location, theme, season, <u>**transportation**</u> }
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

- <u>**GET**</u> post/:post_id/share/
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

| URL                         | page                 | Feature                                                    | Days | Sprints | Person            | Challenge                                       |
| --------------------------- | -------------------- | ---------------------------------------------------------- | ---- | ------- | ----------------- | ----------------------------------------------- |
|                             | NavBar               | redirection                                                | 1    | 3       | jeongwoo          |                                                 |
|                             | raw data             | raw data makeup                                            | 3    | 3       | nayoung, jeongwoo |                                                 |
| /sign_up                    | SignUpPage           | user sign up                                               | 1    | 3       | nayoung, jeongwoo |                                                 |
| /sign_in                    | SignInPage           | user sign in                                               | 1    | 3       | nayoung, jeongwoo |                                                 |
| /main                       | MainPage             | search filters, sort                                       | 3    | 4       | nayoung           |                                                 |
|                             |                      | show search results                                        | 2    | 4       | mina              |                                                 |
|                             |                      | show serviceInfo, footer                                   | 1    | 5       | jeongwoo          |                                                 |
| /post/:id                   | PostDetailPage       | header                                                     | 1    | 3       | yebin             |                                                 |
|                             |                      | route render, place description&info toggle                | 1    | 3       | mina, yebin       | retrieving place information from kakao map api |
|                             |                      | add place, post to cart                                    | 2    | 3       | mina, yebin       |                                                 |
|                             |                      | select folder modal                                        | 2    | 3       | yebin             |                                                 |
|                             |                      | markups in map                                             | 1    | 4       | jeongwoo          |                                                 |
|                             |                      | paths in map                                               | 2    | 4       | jeongwoo          | show path using kakaonavi api                   |
|                             |                      | (if author is current logged in user) edit ,delete post    | 1    | 4       | nayoung           |                                                 |
|                             |                      | likes, comments                                            | 2    | 4       | yebin             |                                                 |
|                             |                      | share post                                                 | 1    | 4       | yebin             |                                                 |
| /post/create /post/:id/edit | CreateEditDetailPage | header                                                     | 3    | 3       | yebin             |                                                 |
|                             |                      | add, delete days                                           | 1    | 3       | jeongwoo          |                                                 |
|                             |                      | markups in map                                             | 1    | 4       | jeongwoo          |                                                 |
|                             |                      | paths in map                                               | 2    | 4       | jeongwoo          |                                                 |
|                             |                      | paths calculation                                          | 1    | 4       | jeongwoo          |                                                 |
|                             |                      | write and show place description&info                      | 3    | 4       | jeongwoo          |                                                 |
|                             |                      | drag and drop between My Routes&Places                     | 5    | 4       | jeongwoo, yebin   | drag and drop feature implementation            |
|                             |                      | drag and drop between places in My Routes                  | 5    | 4       | jeongwoo, yebin   |                                                 |
|                             |                      | upload images on S3                                        | 3    | 5       | nayoung           | S3 settings on Django                           |
| /user_info/:id              | UserInfo Page        | sidebar                                                    | 1    | 3       | mina              |                                                 |
|                             |                      | shared route, liked route                                  | 1    | 3       | mina, nayoung     |                                                 |
|                             |                      | edit folder                                                | 1    | 3       | nayoung           |                                                 |
|                             |                      | show and delete Saved Routes, Place in cart, Route in cart | 1    | 4       | mina, nayoung     |                                                 |
|                             |                      | delete folder                                              | 1    | 4       | nayoung           |                                                 |
| /edit_profile               | Edit Profile Page    | edit profile image/username/password                       | 1    | 3       | nayoung, yebin    |                                                 |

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