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
1. 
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

2. 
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

### Main Page (search) 
1.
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
1. 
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
And I should be able to see basic information about corresponding route, including title, author, location, duration, season recommendation, and theme info. 
And the page should contain the number of likes and comments regarding the route. 
And the page should contain daily routes, specific places that consist of each route, transportation information between each place on the left section of the page.
And the page should contain a map that marks route information and comments that other 	users wrote regarding the route on the right section of the page. 
~~~

2. 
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

<br>

## User Interface

<br>