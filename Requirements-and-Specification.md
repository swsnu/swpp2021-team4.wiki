### Revision History
Rev. 2.0&nbsp;&nbsp;&nbsp;2021-10-30&nbsp;&nbsp;&nbsp;Revised Version  
Rev. 1.0&nbsp;&nbsp;&nbsp;2021-10-16&nbsp;&nbsp;&nbsp;Initial Version  
<br>

## Project Abstract

It is always a big pleasure to decide to go on a domestic trip outside of your daily life. Except for
planning your trip route. For most people, it is burdensome to plan precisely where and when to visit each
landmark. There are tons of information around the internet and gathering meaningful tips inside of them is
really time consuming. However, planning a schedule is inevitable for a nice trip. Here, *Tripick* suggests an
amazing tool for those of who suffer from the same problem. *Tripick* is a domestic trip planning website that
helps creating simple yet efficient trip routes. With *Tripick*, you can search not only for landmark itself, but also
the entire trip routes made by others. Just like e-commerce website, you can add routes and places that are worth
trying on your cart. After choosing favorite route from the cart, you can freely customize it by changing places,
time schedules or transportation. Other landmarks added on the cart will be displayed on the same page so that
you can always refer to the other choices. After coming back from the nice trip, you can also share the route
with others, which can expectedly improve the convenience of using *Tripick*.  
<br>

## Customer
General customers of *Tripick* would be defined as people
1) who are in their age of 20s and 30s
2) who like traveling and sharing memories in social media
3) who feel lazy to plan trip routes.  

Our specific customers would be female university students who plan to go on a quick domestic trip with friends
during the semester. While handling exams and assignments, they can save time searching information by using
*Tripick*.  
<br>

## Competitive Landscape
We found '*Trip Advisor*', '*Visit Korea*' and '*Myro*' as potential competitors in the market.
'*Trip Advisor*' handles tour information all around the world. It suggests a large range of secondary service, such
as making reservations of airline tickets and hotels by using its big data. On the other hand, '*Visit Korea*'
narrows its information scope down to a domestic trip just like *Tripick*. The website mainly introduces
landmarks in South Korea, but it also serves users to make their own trip course. Lastly, '*Myro*' has its strength
on simple layout of trip route creation. However, users have to get detailed description about places by
searching outside the website.  

*Tripick* has three competitive advantages compared to those competitors.

1. **Convenient route creation**  
*Tripick* provides the most convenient user experience for the creation of tip routes. It efficiently shares
sections of the page so that users can simultaneously check places they bookmarked and their locations on the
map. Also, they can simply create their own course by customizing others' routes. Moreover drag&drop mouse
interaction between 'Places' and 'My Routes' section is going to improve the affordance of removing and adding
items for users.
2. **Simple, yet essential service**  
People often get frustrated about organizing huge amounts of data when searching for a particular purpose.
Sometimes narrowing down the information scope is helpful to concentrate on the current goal. *Tripick* is the
most suitable tool for the first step of planning a trip, which is choosing where and when to go. It cuts off extra
services and focuses on introducing recommended trip routes. Thus users can draw a concrete picture of their
plan without being confused about secondary information.
3. **Experience-based information**  
*Tripick* provides experience-based information to users by its own community. People normally take others'
real experience importantly rather than just relying on advertising articles. Thus, we focused on making a
healthy community where everyone can share their own trip routes and honest reviews about famous domestic
landmarks. This kind of active sharing atmosphere certainly ensures trustworthy travel information for users.
Moreover, *Tripick*’s detailed search filters suggest exact results that a user wants among the alternatives.  
<br>

## User Story

### Main Page 
1. `Sprint 3`
~~~
As a user who is not familiar with planning a trip, 
I want to sign up for Tripick 
so that I can look at other people’s travel routes and create my own routes.
~~~
* Feature: Create an account of Tripick    
* Scenario: Sign up for Tripick 
~~~
Given I am on ‘Main Page’ 
And I have not signed up for this service
When I press ‘Sign up’ button
Then I should be redirected to ‘Sign Up’ page
When I fill in ID, password, email input areas with “myid”, “hihello”, “email@snu.ac.kr” 
And press ‘Sign Up’ button -(1), (2)
Then I should be redirected to “Main Page” with logged in status.
Exception (1): Have an account with the email entered already
Exception (2): Contains blank input, such as ‘ID’, ‘Password’ and ‘email’
~~~

2. `Sprint 3`
~~~ 
As a user who already signed up for Tripick,    
I want to sign in for Tripick    
so that I can continue planning for a trip and wants to edit routes I was working on.   
~~~
* Feature: Log in    
* Scenario: Sign in for Tripick 
~~~
Given I am on ‘Main Page’ 
And I have already signed up for this service
When I press ‘Sign in’ button
When I fill in ID, password, email input areas with “myid”, “hihello”, “email@snu.ac.kr”
And press ‘Sign in’ button -(1), 
Then I should be redirected to the Main Page 
And I should see menu taps having ‘Create Route’ , ‘My Page’, ‘Sign out’ –(2)
Exception (1): Contains blank input, such as ‘ID’, ‘Password’ 
Exception (2): ID and password do not match with any user information
~~~

3. `Sprint 5`
~~~ 
As a user who is new to Tripick
I want to read instruction for Tripick service
so that I can utilize Tripick service
~~~
* Feature: show service info
* Scenario: look at service information at main page
~~~
Given I am on ‘Main Page’ 
Then I should be able to see service information of Tripick  
~~~

### Main Page (search) 
1. `Sprint 4`
~~~ 
As a user who has no idea how to plan his or her trip, 
I want to search others’ travel routes 
so that I can grab a basic concept of planning trip routes.
~~~
* Feature: Search other people’s travel routes   
* Scenario: Search others’ routes that match my preferences  
~~~
Given I am on ‘Main Page’ 
And I have typed in the location I want to travel, duration and season I plan to travel, travel theme and transportation I prefer.
When I press ‘Search’ button
Then I should see routes others have uploaded that match my search input. 
And I should see main image of each route and basic information of travel routes. 
~~~



### Other's Detail Page 
1. `Sprint 3 & Sprint 4`
~~~ 
As a user who searched routes other users have shared and got the results, 
I want to go to route detail page 
so that I can see the routes more in detail.   
~~~
* Feature: See other routes more in detail  
* Scenario: Click other people’s routes from the search results   
~~~
Given I am on ‘Main’ page
When I press title or image of each route
Then I should be redirected to the route detail page. 
And I should be able to see basic information about corresponding route, including title, author, location, duration, season recommendation, and theme info. [Sprint 3]
And the page should contain the number of likes and comments regarding the route. [Sprint 3]
And the page should contain daily routes, specific places that consist of each route, transportation information between each place on the left section of the page.[Sprint 3]
And the page should contain a map that marks route information [Sprint 4] and comments that other users wrote regarding the route on the right section of the page. [Sprint 3]
~~~

2. `Sprint 3`
~~~ 
As a user who searched others’ routes and was fascinated by the route, 
I want to add the route to my cart 
so that I can utilize the route as reference when creating his or her own route.  
~~~
* Feature: Add specific route to my cart  
* Scenario: Click “Add this route to cart” button on the route detail page  
~~~
Given I am on other's detail page  
When I press “Add this route to cart” button
Then there should be a popup that I can select the folder in which the route will be included. 
1) When I click “I’ll remember the folder on this page”, next time I click another button, folder selection popup will not appear again. Rather, specific place or entire route will be 	directly added to the same folder.
2) When I do not click “I’ll remember the folder on this page”, each time I click a button, folder selection popup will appear.

When I click one of the folders I created, and press “select” 
Then another popup appears and says “Successfully added to cart! Do you want to go to Create page?”
1) When I click “Yes, I want to move!”
Then the page will be redirected to my route create page.
2) When I click “No, I want to stay!”
Then I will stay at the current detail page. 

Then “Add this route to cart” button changes into “Delete this route to cart”
When I click “Delete this route to cart” 
Then popup appears that says “Are you sure?”
1) When I click “yes”
  Then the route is deleted from the cart. 
2) When I click “no”
Then the route remains at my cart. 
~~~


3. `Sprint 3`
~~~ 
As a user not satisfied with the entire route but liked specific places that was a part of the route, 
I want to add the specific place to my cart 
so that I can add those places to my route later on.  
~~~
* Feature: Add specific place to cart   
* Scenario: Click “Add this place to cart” button on the route detail page
~~~
Given I am on other's detail page  
When I press “Add this place to cart”
Then there should be a popup that I can select the folder in which the route will be included. 
1) When I click “I’ll remember the folder on this page”, next time I click another button,
  Then folder selection popup will not appear again. 
  And specific place or entire route will be directly added to the same folder.
2) When I do not click “I’ll remember the folder on this page”, each time I click a button, 
   Then folder selection popup will appear.
~~~

4. `Sprint 3`
~~~  
As a traveler not knowing a lot about tourist attractions,  
I want to know more about the place on the route detail page  
so that I can decide whether to add more places to my cart.
~~~
* Feature: Find out more information about specific place   
* Scenario: Click toggle button besides each place
~~~
Given I am on other’s detail page  
When I press toggle button besides each place
Then description and basic information about the place should appear.
~~~

### My Route Create Page
1. `Sprint 3`
~~~ 
As a user wanting to create a new route, 
I want to create my route directly 
so that I don’t have to spend a lot of time searching routes other people have shared. 
~~~

* Feature: Create their own travel routes 
* Scenario: Click “create route” button on the main page after login   

~~~
Given I am on ‘Main Page’ 
And I have already signed in
When I press ‘create route’ button
Then folder selection popup appears. 
1) When I click one folder among several existing folders	
Then I should be redirected to “my route create page” corresponding to the folder I clicked. 
2) When I click “make a new one”
Then the input that indicates new folder title appears.
And I should fill out the input by writing down location information.
And “search” button that enables me to search famous tourist attractions should appear in Places section.
And the map should show the travel routes (routes in “My Routes” section) as map and marks places in “Places” section

When there are places that I added to cart previously by looking at other people’s routes
Then those places should show up in "Places" section. 
When there is a route that I added to cart previously
Then the route should show up as a default route in “my routes section”
When there is no route that I added to cart
Then I should be able drag and drop the place from “Places” section and reconfigure the trip.

~~~

2.  `Sprint 4`
~~~ 
As a user who is curious about famous tourist attractions, 
I want to search famous tourist attraction 
so that I can add more places to my route. 
~~~

* Feature: Add places to the cart and delete places from the cart while creating the route.  
* Scenario: Add more places to the cart and delete specific place from the cart.  
~~~
Given I am on “My Route Create page” 
And I have already selected the folder
When I press ‘search’ button
Then a list of tourist attractions within the specific region pops up. 
1) When I click one of the places that popped up
Then it should be added directly to the list of “Places” section
2) When I click ‘cancel button’ 
Then no changes should be made. 
And I should be able to search specific place.
When I search specific place
Then matching place should appear. 
When I click “delete” button 
Then pop-up asking, “are you sure?” should appear
1) When I click “yes”
Then corresponding place should be deleted from the “Places” section
2) When I click “no”
Then no changes should be made
~~~


3.  `Sprint 4`
~~~ 
As a user planning a trip, 
I want to add more places to my route or remove some places from my route 
so that I can freely change my route.  
~~~

* Feature: Add or remove places they want to visit when creating a route.  
* Scenario: Drag and drop places between “Places” and “My Routes” section  
~~~
Given I am on “My route create page” 
And I have already added several places to “Places” section
When I click one of the places in the “Places” section and drag and drop to the “My Routes” section
Then the place I selected should be added to my route.
When I click one the of the places in the “My Routes” section and drag and drop to the “Places” section
Then the place I selected should be removed from my route and added to the “Places” section. 
When I click “delete button” from the “Places” section
Then popup appears that says “Are you sure?”
1) When I click “yes”
Then the place should disappear from the route
2) When I click “no”
Then the place should remain at the route
~~~



### My Route Page
1. `Sprint 3`
~~~ 
As a user who already created a route, 
I want to share my route with other people 
so that others can find it useful for later travel. 
~~~

* Feature: Share routes they created if they want. 
* Scenario: Click “Share” button on “My Route page”

~~~
Given I am on ‘My Route Page” 
When I click “share” button
Then I should be redirected to “Post Detail Page”. 
~~~

2. `Sprint 3`
~~~ 
As a user who already created a route, 
I want to edit my route 
so that I can change route information I saved. 
~~~

* Feature: Edit routes I created. 
* Scenario: Click “Edit” button on “My Route page”

~~~
Given I am on ‘My Route Page” 
When I click “Edit” button
Then I should be redirected to “My Route Edit Page”. 
~~~


3. `Sprint 3`
~~~ 
As a user who already created a route, 
I want to delete my route 
so that the route I created disappears.
~~~

* Feature: Delete the route I created.  
* Scenario: Click “Delete” button on “My Route page”   

~~~
Given I am on ‘My Route Page” 
When I click “Delete” button
Then a pop-up asking, “Are you sure?” should appear
1) When I click “yes”
Then I should be redirected to previous page
2) When I click “no”
Then I should stay at the same page with no changes made

~~~


### Post Detail Page
1. `Sprint 3`
~~~ 
As a user who already shared the route with others, 
I want to edit some information about my route 
so that other people find my route more useful.
~~~

* Feature: Edit the routes  
* Scenario: Edit the route already shared 

~~~
Given I am on “Post Detail Page” 
Then “edit” button should appear
When I click “edit” button 
Then I should be redirected to “My Route Edit Page”
~~~

2. `Sprint 3`
~~~ 
As a user who already shared the route with others, 
I want to delete the route 
so that other people can’t see it. 
~~~

* Feature: Delete the routes 
* Scenario: Delete one or more places from the routes. 

~~~
Given I am on “Post Detail Page” 
Then “delete” button should appear.
When I click “delete” button 
Then pop-up asking “are you sure?” should appear
1) When I click “yes”
Then the route I shared should be deleted and I should be redirected to previous page
2) When I click “no”
Then no changes should be made 
~~~



### User Info Page
1. `Sprint 3`
~~~ 
As a user of Tripick, 
I want to access “User Info Page” 
so that I can see my information
~~~

* Feature: Access “User Info Page”   
* Scenario: Click “My Page” button on “Main Page” and should be able to access “User Info Page” page.  

~~~
Given I am on ‘Main Page” 
And I have signed in to Tripick, 
When I click “My Page” button, 
Then I can access “User Info Page”
And in the sidebar, user can either select the ‘folders’ toggle, ‘shared routes’ button, or ‘like routes’ button
When I click ‘folders’ toggle
Then folders the user created should appear. 
  When I click one of those folders 
  Then three tabs (Saved Routes, Place in cart, Route in cart) should appear.
     When I click ‘Saved Routes’ tab
       Then routes I saved inside the folder should appear
     When I click ‘Place in cart’ tab 
       Then places I added to the cart should appear
     When I click ‘Route in cart’ 
       Then routes I added to the cart should appear
  When I click ‘shared routes’ button
  Then routes I shared should appear
  When I click ‘like routes’ button 
  Then routes I pressed ‘like’ button should appear
~~~

2. `Sprint 3`
~~~ 
As a user of Tripick, 
I want to access “Edit Profile Page” 
so that I can change my user information
~~~

* Feature: Access “Edit Profile Page” 
* Scenario: Click “Edit My Profile” button on “User Info Page” page.  

~~~
Given I am on ‘Edit Profile Page”
And I clicked 'Edit My Profile' button
Then I should be redirected to 'Edit Profile Page'
~~~



### Edit Profile Page 
1. `Sprint 3`
~~~ 
As a user of Tripick, 
I want to access “Edit My Profile” page 
so that I can edit my profile information. 
~~~

* Feature: Edit profile image, username, nickname, password information.  
* Scenario: Change user information.

~~~
Given I am on “Edit My Profile” page
When I click profile image
Then I should be able to select another image file. 
When I select another image file
Then profile image should be updated. 
And when I fill in different username, nickname and password into username, nickname and password input
And when I fill in same password with “check password” input
Then “Confirm Change” button should be enables. –(1) )(2)
When I click “Edit confirm” button, my profile information should be edited.
Exception (1): If there is nothing that changed, “Confirm Change” button should be disabled. 
Exception (2): If ‘password’ and ‘check password’ input are different, “Confirm Change” button should be disabled.
~~~
<br>



## User Interface
![image](https://user-images.githubusercontent.com/68706684/139522390-52e80796-8b39-48c5-a1ce-b7c7e83fb09b.png)

<br>