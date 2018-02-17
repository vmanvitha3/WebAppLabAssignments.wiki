                                                    # Report

## Source Code:       

### NEWS APP API: <a href="https://github.com/vmanvitha3/WebAppLabAssignments/tree/master/LabAssignment2/Source/BBCNewsApp" >Click here</a>

### TicTacToe Game:  <a href="https://github.com/vmanvitha3/WebAppLabAssignments/tree/master/LabAssignment2/Source/TicTacToe" >Click here</a>

**Q-1:**

**Objective:** 

Our goal is to make a new app which can make asynchronous calls to given API and display news

**Features:** 

Features include using News app API and display results as follows

* Create Signup page

* Create Login page

* Create Choice page which displays one of the below-chosen options (Extra Implementation)

1.	Based on topic

2.	Based on source (e.g., any news channel like BBC Sports, TechCrunch etc.,)

3.	Based on both topic and source


**Implementation with input/output screenshots:**

**Step 1:** Implementation of Signup Page

Once user fill in the details and click submit, signUp method will be called which will display alert message before submitting form. After form submission loginPage will be displayed.
 
<img src="https://github.com/vmanvitha3/WebAppLabAssignments/blob/master/LabAssignment2/Documentation/BBCNewsApp/signup.JPG">


**Output Screenshot:**

<img src="https://github.com/vmanvitha3/WebAppLabAssignments/blob/master/LabAssignment2/Documentation/BBCNewsApp/signup_Output2.JPG">
 

**Step 2:** Implementation of Login Page

Login page is also like signUp page, here user just need to fill his credentials to login into News Application else he can go back to signUp page. These actions can be chosen by clicking on either Login or SignUp buttons

 <img src="https://github.com/vmanvitha3/WebAppLabAssignments/blob/master/LabAssignment2/Documentation/BBCNewsApp/loginPage.JPG">

**Output Screenshot:**

 <img src="https://github.com/vmanvitha3/WebAppLabAssignments/blob/master/LabAssignment2/Documentation/BBCNewsApp/loginPage_Output.JPG">
 


**Step 3:** Implementation of choice Page

This page lets user choose query options to display news (title, sources, or both). Used radio buttons to select options and onclick to select action to be performed after selection of choices.

 <img src="https://github.com/vmanvitha3/WebAppLabAssignments/blob/master/LabAssignment2/Documentation/BBCNewsApp/choice.JPG">
 

**Output Screenshot:**


  <img src="https://github.com/vmanvitha3/WebAppLabAssignments/blob/master/LabAssignment2/Documentation/BBCNewsApp/choice_Output.JPG">


**Step 3(a):** Implementation of news based on topic Page

Created static variables to store API and its key. User enters topic name to display results. On key press, user input is sent to angular JS and it appends to API to form a proper link which will search for related articles and prints their title, description, published date, image of title and also link to news.
 
 <img src="https://github.com/vmanvitha3/WebAppLabAssignments/blob/master/LabAssignment2/Documentation/BBCNewsApp/byTopic.JPG">

Below is the code snippet which shows how to append api and its key with user chosen topic and return results using that url.
 
 <img src="https://github.com/vmanvitha3/WebAppLabAssignments/blob/master/LabAssignment2/Documentation/BBCNewsApp/byTopic_Snippet.JPG">

**Output Screenshot:**

  <img src="https://github.com/vmanvitha3/WebAppLabAssignments/blob/master/LabAssignment2/Documentation/BBCNewsApp/byTopic_Output.JPG">

  <img src="https://github.com/vmanvitha3/WebAppLabAssignments/blob/master/LabAssignment2/Documentation/BBCNewsApp/byTopic_Output3.JPG">
 
 

**Step 3(b):** Implementation of news based on source Page

Created static variables to store API and its key. User enters sources name to display results. On key press, user input is sent to angular JS and it appends to API to form a proper link which will search for related articles and prints their title, description, published date, image of title and also link to news.

  <img src="https://github.com/vmanvitha3/WebAppLabAssignments/blob/master/LabAssignment2/Documentation/BBCNewsApp/bySource.JPG">

Below is the code snippet which shows how to append api and its key with user chosen sources and return results using that url.

 <img src="https://github.com/vmanvitha3/WebAppLabAssignments/blob/master/LabAssignment2/Documentation/BBCNewsApp/bySource_Snippet.JPG"> 

**Output Screenshot:**

  <img src="https://github.com/vmanvitha3/WebAppLabAssignments/blob/master/LabAssignment2/Documentation/BBCNewsApp/bySource_Output.JPG">

 
  <img src="https://github.com/vmanvitha3/WebAppLabAssignments/blob/master/LabAssignment2/Documentation/BBCNewsApp/bySource_Output2.JPG">


**Step 3(c):** Implementation of news based on topic and source Page

Created static variables to store API and its key. User enters topic name and sources name to display results. On key press, user input is sent to angular JS and it appends to API to form a proper link which will search for related articles and prints their title, description, published date, image of title and also link to news.

  <img src="https://github.com/vmanvitha3/WebAppLabAssignments/blob/master/LabAssignment2/Documentation/BBCNewsApp/byBoth.JPG">

Below is the code snippet which shows how to append api and its key with user chosen title, sources and return results using that url.

 <img src="https://github.com/vmanvitha3/WebAppLabAssignments/blob/master/LabAssignment2/Documentation/BBCNewsApp/byBoth_Snippet1.JPG">

 <img src="https://github.com/vmanvitha3/WebAppLabAssignments/blob/master/LabAssignment2/Documentation/BBCNewsApp/byBoth_Snippet2.JPG">

**Output Screenshot:**

  <img src="https://github.com/vmanvitha3/WebAppLabAssignments/blob/master/LabAssignment2/Documentation/BBCNewsApp/byBoth_Output.JPG">

  <img src="https://github.com/vmanvitha3/WebAppLabAssignments/blob/master/LabAssignment2/Documentation/BBCNewsApp/byBoth_Output1.JPG">
 

**Configuration:**

* Sign-up and Login to News API website to download API and its key. 
* Then use it in JavaScript file 

**Limitations:**

* While displaying news using both source and topic as inputs, I made sources as static variable which is not implemented in this assignment

**References:**

* https://stackoverflow.com/questions/14765170/one-form-with-two-submit-buttons-and-different-actions-for-each-button

* https://digitalchemy.wordpress.com/2013/03/25/htmljs-using-radio-inputs-to-change-a-forms-action/


**Q-2:**

**Objective:** Using Angular JS, create/develop a Tic-tac-toe Game

**Features:** This game has features:

* Different board sizes options

* 2 – player game

* Displays an alert message when player wins game



**Implementation with input/output screenshots:**

**Step 1:** Implementation of Html Page


Below is the snippet to draw board for the game. 

<img src="https://github.com/vmanvitha3/WebAppLabAssignments/blob/master/LabAssignment2/Documentation/TicTacToe/DrawBoard.JPG">
 


Below snippet prints scoreboard for player 1 and player 2 


 <img src="https://github.com/vmanvitha3/WebAppLabAssignments/blob/master/LabAssignment2/Documentation/TicTacToe/ScoreBoard.JPG">


Below code is to reset game. It calls init() to create new instance

  
<img src="https://github.com/vmanvitha3/WebAppLabAssignments/blob/master/LabAssignment2/Documentation/TicTacToe/ResetHtml.JPG">
 


**Step 2:** Implementation of Angular JS code

 

This creates a dummy array with empty tiles

 <img src="https://github.com/vmanvitha3/WebAppLabAssignments/blob/master/LabAssignment2/Documentation/TicTacToe/dummyArray.JPG">


When user clicks a tile it marks tile based on odd number/ even number of moves


  <img src="https://github.com/vmanvitha3/WebAppLabAssignments/blob/master/LabAssignment2/Documentation/TicTacToe/MarkFunc.JPG">
 




This method checks for winner and prints alert message else it prints It’s a draw. 
 
<img src="https://github.com/vmanvitha3/WebAppLabAssignments/blob/master/LabAssignment2/Documentation/TicTacToe/WinLose.JPG">


**Output Screenshot:**


  <img src="https://github.com/vmanvitha3/WebAppLabAssignments/blob/master/LabAssignment2/Documentation/TicTacToe/startGame.JPG">

  
  <img src="https://github.com/vmanvitha3/WebAppLabAssignments/blob/master/LabAssignment2/Documentation/TicTacToe/WinGame.JPG">

 

**Configuration:**

* Environment where Angular JS program can be run

**Limitations:**

* Both players are user itself. It doesn’t automatically fill for the second user, user must play as 2 different players.

**References:**

* http://www.madcoder.me/posts/view/2/simple-tic-tac-toe-angular-v1

