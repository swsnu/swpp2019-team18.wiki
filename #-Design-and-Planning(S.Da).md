# Design and Planning(S.Da)

Rev. 1.0 2019-10-18 - initial version

# System Architecture

This is client-server interface. 

<img src="https://imgur.com/zqAhozt.png" width=700px>

# Controller

<img src="https://imgur.com/peNQR88.png" width=600px>

# View

![](https://imgur.com/LYsetsC.png)

## Sign up page ('/sign_up')

sign up a new user

Get 'nickname', 'email', 'password' as user inputs

## Login page('/login')

Get 'email' , 'password' as input

Service name and logo 

## Common Components

These components are always shown on the top side except for 'Sign up' page and 'Log in' page

- User can select *'Diary Garden'* button, '*My Garden*' button, '*Logout'* button

default page is 'Diary List' page

If User clicks 'Diary Garden' button, navigate to 'Diary Garden' Page

If User clicks 'My Garden' button, navigate to 'My garden' page 

If User click 'Logout' button, navigate to Login page

If User click 'S.DA' logo, navigate to 'Diary List' page

## Diary List page('/diary')

Default component

- left side : calendar
- right side : today's diary(***my_diary_component )***(if there is no diary, show 'Oh, there is no diary' message')

There are three tabs on the left side('Calendar, 'Category', 'People')

Left side component changes upon by what tabs user selected

- calendar tab : monthly calendar / 'Add' button on a daily box/ box that can change the date
- category tab : Category boxes(when users click this category, Users can see diaries by category on the right side)
- People tab : People boxes(when users click this person, Users can see diaries related with this person on the right site) / New person button(New person pop up!)
    - New person pop up : get 'name', 'detail' as input

### Diary Component(In Diary List page)

***my_diary_component*** 

Each diary(***my_diary_component )*** have menu button in the lower right corner.

If the user click '...' button, *share, edit, delete pop-up* is appeared. 

If the user click 'share' button, check pop-up is appeared. 

- click 'yes' button, alert 'Share Succeed' message and all pop-up is disappeared.
- click 'edit/share' button, edit pop-up is appeared. Get 'edit_content' as input. If user click 'Cancel' button, all pop-up is disappeared. If user click 'Confirm' button, alert 'Share Succeed' message and all pop-up is disappeared.
- click 'no' button, all pop-up is disappeared.

If the user click 'edit' button, navigate to the Edit page.

If the user click 'delete' button, check pop-up is appeared. 

- click 'Yes', delete diary
- click 'No', pop-up is disappeared.

## Write page('/diary/write)

Write a new diary

There are 17 buttons : movie, game, restaurant, book, travel, drama, performance, relationship, rest, exercise, shopping, study, food , work, sports, hobby, etc.

if the user clicks each keyword button, screen is changed into writing format. 

For movie, game, restaurant, book, travel, drama, performance keywords(Type 2),

- Get *'person_tag' , 'title', 'score', 'diary_content'*  as input

For relationship keyword(Type 1),

- Get '*subcategory'* among 'Love, Friend, Family, Etc' as input
- Get *'person_tag', 'diary_content'* as input

For sport keyword(Type 1),

- Get '*subcategory'* as input.
- Get *'person_tag', 'diary_content'* as input

For rest, exercising, shopping, study, food , work, hobby, etc keywords(Type 3),

- Get *'person_tag', 'diary_content'* as input

If the user clicks 'Confirm' button, Emotion Score is shown on the screen and navigate to the Diary List page. 

## Edit page('/diary/edit/:id')

Edit a diary

Edit page show up the diary that correspond to the id

writing format that is same to write page is shown

### Diary Component(In garden page)

***thumbnail_garden_diary_component*** has a '*thumbnail*' on the top side, and *'thumbnail'* is clickable.

- If User Clicks  'thumbnail', ***detailed_garden_diary_component*** showed up on the screen.

***thumbnail_garden_diary_component*** has a '*flower*' button, and '*number_of_flowers'*(Integer) on the buttom side.

- If User clicks *'flower'* button, color of *'flower'* button changes, and '*number_of_flowers'* increases.

***detailed_garden_diary_component*** has a '*content'* (string body) on the top side. It shows full content of diary. 

***detailed_garden_diary_component*** has a '*flower*' button, and '*number_of_flowers'*(Integer) on the bottom side.(same as ***thumbnail_garden_diary_component)***

- If User clicks *'flower'* button, color of *'flower'* button changes, and '*number_of_flowers'* increases. (same as ***thumbnail_garden_diary_component)***

## Diary garden page('/garden')

Default component : 

Left side : User can select either *'Category*' button or '*My Flower*' button

- If User selects *'Category' button,* choosable Category lists showed up under the '*Category'* button. If user clicks one of the category that wants to see, right side only shows diaries about selected category. User can select only one category at once.
- If User selects '*My flower'*, right side component shows diaries that user gave *'Flower' to.*

Right Side : Default : Recently shared diaries by other users are shown up in form of ***thumbnail*_*garden_diary_component*** (No classification under the category in default state). User can select either '*sort by newest*' or '*sort by flowers*'. 

- If user select '*sort by newest*', right side components shows recently shared diaries first.
- If user select '*sort by flower*', right side component shows most-flowered diaries first.

## My garden page('/garden/my')

Thumbnails of Diary(***thumbnail*_*garden_diary_component)*** that a user share with other people is on the screen. 

Each thumbnail has the number of flowers on the lower left side of thumbnail

- If User Clicks  'thumbnail', ***detailed_garden_diary_component*** showed up on the screen.

Each thumbnail has cancel button on the lower right side of thumbnail.

- If user clicks 'cancel' button, Alert is shown on the screen.
- Alert ask to users that "Do you really want?" and has 'YES' button and 'No' button.
- If user clicks 'Yes' button, that diary is deleted in garden diary database.

# Model

Here is relation schema of our model. 

<img src="https://imgur.com/4ti0r2f.png" width=700px>

Rectangle stands for relation schema. PK is abbreviation of Primary Key, and FK is abbreviation of Foreign key. Table with blue title is for representing relation with each models. Foreign key constraints is represented with lines. 

We separate category model into three types by needed informations of each category. type 1(exercise, work, hobby....etc)  need only 'title', and type 2(movie, book, game... etc) need 'title' and 'rating', and type 3(sports, relationship... etc) need no extra information.   

'title' attribute of type 2 category is dependent on external database. 

# Design Details

## Frontend Design

### Frontend Components

![](https://imgur.com/wSOX9Jk.png)
## Frontend Algorithms

### Component

**Login**

- onClickLogInButton(email : string, password : string) : call backend signin Api. If user’s input exists, direct to the diary_list_page. If not, alert to user.
- onClickSignUpButton() : Driect to Sing_up page

**Sign_up**

- onClickSignUpButton() : Make a new User. If the email exist already, alert to user and deny sign up.

**Topbar**

- onClickLogoButton(): when user click this button, direct to diary_list_page
- onClickDiaryGardenButton(): when user click this button, direct to garden_main_page
- onClickMyGardenButton(): when user click this button, direct to garden Mylist page
- onClickLogOutButton(): when user click this button,user is logged out and direct to Login page

**Garden main**

- onClickSpecifiedCategoryButton : If user clicks one of the category that wants to see, right side only shows diaries about selected category. User can select only one category at once.
- onClickCategoryButton : show choosable category list
- onClickMyFlower : call diary my flower api
- onClickThumbnail : call detail diary page api
- onClickSortByNewest : call diary list order by new date api
- onClickSortByFlowers : call diary list order by flower numbers api

**Garden myList**

- onClickThumbnail : call detail diary page api
- onClickCancel : call garden diary delete api

**garden_main_page**

- onClickCategoryTab : change right side component to ‘diary_list_page_calendar’
- onClickCalendarTab : change right side component into ‘diary_list_page_category’
- onClickPersonTab : change right side component into ‘diary_list_page_person’

**write**

- onClickType1Button : Show Type1 Category diary form. (input : title, diary_content, person_tag)
- onClickType2Button : Show Type2 Category diary form. (input : title, score, diary_content, person_tag)
- onClickRelationshipButton : Show Relationship Category diary form. (input : title, subcategory, diary_content, person_tag)
- onClickSportButton : Show Sport Category diary form. (input : title, subcategory, diary_content, person_tag)

**edit**

- onClickConfirmButton : Edit diary database and return the diary_id. Redirect to diary list
- onClickCancelButton : Redirect to diary list page.

### Sub Component

**my_diary_components**

- onClickMenuButton : show three buttons(share, edit, delete)
- onClickMenuShareButton : share diary immediately
- onClickMenuShareEditButton : show menu_share_edit_content input
- onClickMenuShareEditConfirmButton : share editted diary
- onClickMenuEditButton : edit diary
- onClickMenuDeleteButton : delete diary

**diary_list_page_calendar**

- onClickSelectedDate : show my_diary_components of selected day on the left side
- onClickMoveDate : change subcomponents [MONTH-DD] buttons of designated year-month

**diary_list_page_person**

- onClickSelectedPerson : show my_diary_components about selected person on the left side
- onClickAddPerson : show add_person_component to get new person information

**diary_list_page_category**

- onClickSelectedCategory : show my_diary_components about selected category on the left side

### Services

**User Service**

- signUp(email : string, password: string, nickname : string) : Call Backend signup API, and return the result.
- signIn(email : string, password: string) : Call backend signin API, and return the result.
- signOut() : Call backend signout API.

**My Diary Service**

- uploadNewDiary (user_id : integer, content : string, category_id : integer, date : date, emotion_score : integer) : Call backend diary upload API, and return the result
- editDiary(user_id : integer, content : string, category_id : integer, date : date, emotion_score : integer, diary_id) : Call backend diary edit API, and return the result
- deleteDiary(user_id : integer, diary_id : integer) Call backend diary delete API, and return the result
- getDiaryByDate(user_id : integer, date, date) Call backend get_diary_by_date API, and return the diary
- getDiaryByCategory(user_id : integer, catergory_id : integer) Call backend get_diary_by_category API, and return the diary
- getDiaryByPerson (user_id : integer, person_id: integer)   Call backend get_diary_by_person API, and return the diary.
- getMyPerson(user_id : integer) : call backend get person API, and return persons
- shareMyDiary (garden_id: integer, user_id: integer, diary_id: integer, category_id: integer, content: string, shared_time: integer) : Call backend share diary API, and return result.

**Garden Diary Service**

- getAllGardenDiary(garden_id: integer, shared_time: integer) → : Call backend get_all_garden_dairy API to get all garden diaries.
- getMyGardenDiary() : Call backend get_my_garden_diary API to get all my shared diaries.
- deleteGardenDiary(garden_id : integer) : Call backend delete_garden_diary API to delete specific diary.
- getMyFlowerDiary() : Call backend get_my_flower_diary API to get diaries that user gave flower.
- giveFlower(garden_id : integer) : Call backend give_flower API to add flower number.
- getGardenDiaryByCategory(category_id : integer) : Call backend get_garden_diary_by_category API to get diaries by category.

### Frontend Relation

![](https://imgur.com/TnrLMfp.png)

## Backend Design

![](https://imgur.com/z8IrePI.png)

# implementation plan

![](https://imgur.com/oj4FyFg.png)

# Testing plan

## Unit Testing

All modules and every component will be tested. We would test modules by using the following test frameworks and python libraries. We expect the code coverage is over 90%.

- React : Enzyme, jest
- Django : python unit test

## **Function Testing**

Every API should be tested. we will use the following frameworks and mock data to test API. In sprint 3 we will cover test RESTful API about authentication, Post writing, editing, deleting, Calendar. In sprint4 we will cover tests about sharing, emotion analysis. In sprint5 we will cover test Naver movie API. 

## Acceptance & Integration Testing

We will do an acceptance test using BDD tools. Cucumber is useful when mapping user stories into tests for the user and provides testing without a human in the loop to perform the actions. In sprint3 we will test writing and looking back story which corresponds to user story1. Also In sprint4 we will test sharing a diary user story which corresponds to user story2.  We will cover testing on remaining user story3, 4, 5, 6  in sprint5. For continuous integration testing, we will use Travis CI. 

- Acceptance Testing : Cucumber
- Integration Testing : Travis CI