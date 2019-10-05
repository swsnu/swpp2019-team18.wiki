# Project Requirements and Specification
**Team S.DA **
***
Document Revision History

Rev. 1.0. 2019-09-30 - initial version

## Project Abstract
Our service provides a workspace for users who want to write a diary and share their diary with anonymous users. Our service helps users to select their topic by offering divided categories and also links relative information like movies or restaurants. Users can evaluate their experience by rating. In addition to this, users can know the emotion of that day by score provided by our emotion analyzing system. Our service provides special space named ‘diary garden’. In ‘diary garden’, users can share their experience with other users.



## Customer
General Customer: All people who want to write their own diary.

Specific Customer: People who want to get inspiration and be consoled from other people’s diary. People who want to share their story with anonymous people.  

## Competitive Landscape
### Daylio 
 Daylio is the most popular diary application. Daylio is downloaded by about 5 million people. Daylio provides a simple diary writing system using icons and comments that users write themselves. Users can also record their emotions divided by 5 levels. 

differences: Our service provides a emotion analyzing program. So, users don't have to select their emotion when they write a diary. Our service can also get your diaries to share other users. Like daylio, our service uses categories that can help users to write a diary easily. However, our service can reorganize user's diaries by categories. 
### Moci 
 Moci is a social application which provides space that people can share their stories anonymously. Moci is downloaded by about a million people. Users upload cards with some sentences and they are shared with other users. These cards can be categorized by some keywords such as counseling, friendship, etc. Moci can detect users’ location, showing cards which are near them. 

Difference : Our service is more focus on diary, not a short sentence. We also provide an anonymous sharing system, but users can choose whether sharing or just keep it privately. 
### Instagram 
 Instagram is a popular SNS service that over 1,000,000,000 people use. Basically, Instagram users upload a post with at least one photo and some text. When people post about something, they add #Hashtag and it can be used as a ‘search keyword’. By using #hashtags, people can see other people’s posts that talk about specific keywords. Also, many people use instagram as a ‘diary’ and share their life with #hashtags. 

 Difference: Instagram is developed as a ‘Social Network Service’, fundamentally. User’s own ‘space’ is subscribed by other people, ‘followers’, and the user subscribes (follows) other people’s space. Although Instagram user can see unspecified individual’s posts by #hashtags, every post that can be seen in the service is not anonymous.  
### Trost 
Trost is a psychology consultation service that offers a professional text consultation service. They also provide an emotion scanner service that analyzes mental state via text analysis. Scanner classifies text into eight emotions like love, happiness, sadness, frustration, etc. Over 4,700,000 people downloaded this app. 

Difference: Our service can offer long-term analysis as the user writes diaries and give more specific emotion analysis based on keywords of diary. 

## User Stories
### #1
feature : Writing Diary,  Analyzing emotion.

* actor : An user who wants to write a diary about a movie named ‘exit’.

* prerequisite: the user must be logged in the service. Friend information must be added.

* scenario: 

1. Click ‘Write’ button then, user can see several keywords(ex- movie, dining, people, travelling, etc).
2. User select ‘Movie’ keyword. 
3. Pop-up box is shown in the writing space. User type ‘Exit’ which watched today, and select collect movie in the search pop-up list.
4. The movie poster appears on the screen, and user rates the movie 4 out of 5 stars. 
5. User types friend name, who watched movie together, and selects in the previously saved list.
6. User writes diaries about the movie (or just anything user wants to write down).
7. Click ‘Save button’ and completed diary is shown on the screen.
8. Message “Analyzing your emotion” is appeared on the screen, then emotion score(0-100) is shown.
9. New diary is added. 

* error condition & required behavior: 
1. If there is no such information(like movie data, location data, etc) in the database, we just use user input and connect with base image. 
2. If user’s input is not enough to analyze emotion, alert message “No enough information to analyze your emotion”. 
3. If leave the page during writing without temporary save, alert message “Your diary wasn’t saved” and do not reflect it in the database.

* acceptance test:
1. When user enters every input and press the save button, “Saved” massage will be alerted.
2. User’s evaluation, text, emotion score about text will be stored on the server, and the user can check the diary by selecting the date.  
3. The type of category(‘Movie’ in this story), friends name entered by user will be displayed in tag format, which can be checked on the diary. 

### #2
* feature : Dairy sharing service
* actor : An user who wants to share their diary anonymously 
* prerequisite : User should be logged-in and wrote today’s dairy.
* scenario:
1. User press the share button on the past diary.
2. The message “Do you want to post the diary at the diary garden?” pop up and the user chooses the “Post” button among the “Post”, “Edit and Post”, “Cancel” buttons. 
3. Press the “diaries in the garden” button. 
4. User’s dairy that sent to the garden so far appears in the latest order.
5. Remove the diary sent to the garden yesterday, by pressing the “unshare” button.


* error condition & required behavior: 
1. When the user pressed the “Edit and Post” button, edits the article and leaves the screen, a warning message “The changes will not be reflected” will be displayed. If the user chooses to exit, the changes will not be reflected.

* acceptance test: 
1. When user press the share button, user will see a notification that says "Shared."
2. From the user's point of view, if there is a diary in the garden that the user clicked to share, it can be considered that the diary was correctly shared.
3. After pressing Cancel sharing, if the diary is not found in the garden, the sharing is considered canceled.


### #3
* feature: Reading someone else’s diary by category
* actor: User who want to read other people’s diary about traveling
* prerequisite: user should be logged-in and other people’s diary should be shared in ‘diary garden’
* scenario: 
1. Click  ‘diary garden’ on the top of the screen.
 Diaries are shown in the latest order.
2. Click the ‘Browse by Category’ tab and select the ‘travel’ category. 
3. Appreciate other users’ diaries related to ‘travel’ 
4. Click ‘Flower’ on a favorite diary
5. Click ‘diaries that I Flower’ on the left side
6. Diary list that I ‘Flower’ is shown and click a diary that I want to see.
7. The diary is shown on the right side. 

* error condition & required behavior:
1. When a user clicks ‘Flower’ on the diary deleted by canceling share, “Diary doesn’t exist anymore” message appears and the user was got back to the ‘diary garden’

* acceptance test:
1. When users click ‘Flower’, they can see the number of ‘Flower’ increases. 
Users can see diaries that they ‘Flower’ on the diary list that I ‘Flower’



### #4
* feature : Looking back one’s previous diary 
* actor : An user who wants to look back upon their past. 
* prerequisite : User should be logged-in. Previous diary should be saved. 
* scenario: 
1. Click an arrow on the left side of the screen, then calendar is shown
2. Scroll the list of past diaries and select the day that user want to see.
3. Click ‘category’ button on the top of the calendar side to see past diaries about ‘dining’, then ‘calender’ side turns to the ‘categories’
4. Click ‘Dining’ of the category, then diaries about dining appear on the right side in newest order
5. Click ‘people’ button, then ‘category’ side  turns to the ‘list of people(that I saved)’.
6. Click the button of the specific person, then diaries that tagged with that person are shown on the right side in newest order.
* acceptance test
1. Diaries written in and related to specific day, categories and people, respectively, are shown on the right of the screen. 
### #5
* feature: Adding friend list
* actor : An user who want to add a friend information
* prerequisite : User should be logged-in
* scenario: 
1. Press ‘People’ button on the top of the calendar. 
2. ‘Calendar’ side turns to the ‘list of people that I saved’
3. Click ‘Add new person’ button that on the bottom of the people list.
4. A Pop-up to get the person information is shown. 
5. Enter the person’s name and specific information.
6. Click ‘save’, then the pop-up disappears.

* error condition & required behavior:
1. When user get out of the page without saving the entered person information, it would not be saved. 

* Acceptance test :
1. User can see the added person in the people list on the left side of the screen with lexicographical order after adding a new person.  
 
### #6
* feature: Searching specific date.
* actor: An user who want to see diaries that written in the October 2018
* prerequisite : User should be logged-in.
* scenario : 
1. Press the "Select Year, Month" button located under the calendar.
2. A pop-up to select the year and month will appear, and select '2018' and 'October'.
3. Press 'Move Date'.
4. Pop up disappears.
 
 
* Acceptance test:
1. When the popup disappears, the calendar on the left screen changes to the calendar for the selected year / month.


## Sprint

user story 1 : Login, Diary Write and Edit, See previous review,  emotion analysis, categorical data form,  table modeling, calendar, Tag person 

user story 2 : Share

user story 3 : Share, Sort by latest date, ‘flowers’, categories, my ‘flowers’

user story 4 : See previous diaries by calendar, people, categories

user story 5 : Add new person

user story 6 : Diary calendar 

### Sprint 1 : 9/23 - 10/6
### Sprint 2 : 10/7 - 10/20
* Table Modelling 
* SignUp, Login 
* Simple write and edit, delete page.
* Make diary calendar.
### * Sprint 3 : 10/21 - 11/3
* Add person, tag person, categorical modeling
* See previous diary by calendar, people, categories.
* Get main activity name by input and Recommend the most similar ones.
* First Deploy.
### * Sprint 4 : 11/4 - 11/17
* ML Model training on Naver movie comment dataset. 
* Add thumbnail Image by category. 
* Sharing diaries with others
* Sorting diaries by latest date, ‘flowers’, categories, my ‘flowers’ in ‘Diary Garden’
* Second Deploy
### Sprint 5 : 11/18 - 12/1
* Like 
* Emotion analysis using text data. 
* Diary filtering.  
* Final Deploy
### Sprint 6 : 12/2 - 12/15
* Final Report. 

## UI

![](https://github.com/swsnu/swpp2019-team18/blob/master/SDA%20UI.jpeg)
