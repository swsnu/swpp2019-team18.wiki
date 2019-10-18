# Design and Planning

# View


![](https://imgur.com/5j9cT3A.png)


### Sign up page ('/sign_up')

sign up a new user

Get 'nickname', 'email', 'password' as user inputs

### Login page('/login')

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

# Design Details

## Frontend Design

### Frontend Components

 

![](https://imgur.com/wSOX9Jk.png)

### Frontend Algorithms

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

- onClickThumbnail : call detail diary page pi
- onClickCancel : call garden diary delete api

**garden_main_page**

- onClickCategoryTab : change right side component to ‘diary_list_page_calendar’
- onClickCalendarTab : change right side component into ‘diary_list_page_category’
- onClickPersonTab : change right side component into ‘diary_list_page_person’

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

**write**

- onClickType1Button : Show Type1 Category diary form. (input : title, diary_content, person_tag)
- onClickType2Button : Show Type2 Category diary form. (input : title, score, diary_content, person_tag)
- onClickRelationshipButton : Show Relationship Category diary form. (input : title, subcategory, diary_content, person_tag)
- onClickSportButton : Show Sport Category diary form. (input : title, subcategory, diary_content, person_tag)

**edit**

- onClickConfirmButton : Make new diary database and return the diary_id. Redirect to diary li
- onClickCancelButton : Redirect to diary list page

### Frontend Relation

![](https://imgur.com/TnrLMfp.png)

## Backend Design

[API Table](https://www.notion.so/45d6d10c01744247a9be3a2844b760c5)

# implementation plan

[Product backlog](https://www.notion.so/cbeaa5de2ebe48f1a2d4e1a063c34905)

[Sprint3 Backlog](https://www.notion.so/ecb6a833ea4f45818bf29acc38525189)

# Test plan

## Unit Testing and Function Testing

All modules and every componenets will be tested. We would test modules by using following test framewords and python libraries. We expect the code coverage is over 90%.

- React : Enzyme, jest
- Django : python unit test

## Acceptance & Integration Testing

We will do acceptance test by using bdd test tool.