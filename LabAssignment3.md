### Report

**Source Code:**
<br>
<a href="https://github.com/vmanvitha3/WebAppLabAssignments/tree/master/LabAssignment3/Source/YouTubeAPI">YouTube API</a>
<br>
<a href="https://github.com/vmanvitha3/WebAppLabAssignments/tree/master/LabAssignment3/Source/TwitterAPI">Twitter API</a>

***

### Q_1)

**Objective:**

To create an application which displays related videos based on the input given by the user

**Features:**

Once user queries for a video, it returns results based on
* View count of videos
* Displays only 10 per page

**Implementation with input/output screenshots:**

* Create a google account and create API key from google developer console website and connect to the server using this key.

<img src="https://github.com/vmanvitha3/WebAppLabAssignments/blob/master/LabAssignment3/Documentation/YouTubeAPI/APIKEY.JPG">


<img src="https://github.com/vmanvitha3/WebAppLabAssignments/blob/master/LabAssignment3/Documentation/YouTubeAPI/codeConnect.JPG">

 
* Create an HTML application where a user can query for the desired video

<img src="https://github.com/vmanvitha3/WebAppLabAssignments/blob/master/LabAssignment3/Documentation/YouTubeAPI/Codehtml.JPG">


* Once the user is connected to the server using key his request will be sent and videos will be displayed using an iframe.

<img src="https://github.com/vmanvitha3/WebAppLabAssignments/blob/master/LabAssignment3/Documentation/YouTubeAPI/CodeResponse.JPG">

 
**Output Screenshots:**
 
<img src = "https://github.com/vmanvitha3/WebAppLabAssignments/blob/master/LabAssignment3/Documentation/YouTubeAPI/output1.JPG">

<img src = "https://github.com/vmanvitha3/WebAppLabAssignments/blob/master/LabAssignment3/Documentation/YouTubeAPI/output2.JPG">

<img src = "https://github.com/vmanvitha3/WebAppLabAssignments/blob/master/LabAssignment3/Documentation/YouTubeAPI/output3.JPG">
 
 
**Configuration:**

* To use API and its key we need a google account and we also need to enable API’s to use them

**Limitation:**

* There’s a limit to the number of times you can access REST services using API per day

**References:**

* http://www.codexpedia.com/api/youtube-search-api-example-with-javascript-and-html/
* https://developers.google.com/youtube/v3/code_samples/javascript#search-by-keyword
* https://console.cloud.google.com/apis/library/youtube.googleapis.com/?id=125bab65-cfb6-4f25-9826-4dcc309bc508&project=single-bulwark-195804

### Q_2)

**Objective:**

To retrieve friends list using Twitter API and display relationship using D3.js 

**Features:**

* Used node.js to connect to twitter server
* Also installed and used twit package which is a API for client used for both REST and streaming API
* Using D3.js, we use twitter friends list to display relationship in a tree format

**Implementation with input/output screenshots:**

* Create Twitter profile and create access token keys to connect to twitter using node.js. Consumer keys are created during profile creation

<img src="https://github.com/vmanvitha3/WebAppLabAssignments/blob/master/LabAssignment3/Documentation/TwitterAPI/ConsumerKey.JPG">

<img src="https://github.com/vmanvitha3/WebAppLabAssignments/blob/master/LabAssignment3/Documentation/TwitterAPI/AccessToken.JPG">


* Authorize user using credentials in config file

<img src="https://github.com/vmanvitha3/WebAppLabAssignments/blob/master/LabAssignment3/Documentation/TwitterAPI/configCode.JPG">


* To make requests to twitter API’s we create a twit instance from the package that is installed

<img src="https://github.com/vmanvitha3/WebAppLabAssignments/blob/master/LabAssignment3/Documentation/TwitterAPI/twitInstance.JPG">


* Use .get along with id to get what user requested for
* The response returned is in the form of JSON file while is stored in a .json file locally


<img src="https://github.com/vmanvitha3/WebAppLabAssignments/blob/master/LabAssignment3/Documentation/TwitterAPI/samplecreate.JPG">


* We use the local json file that we had created during d3.js.  

<img src="https://github.com/vmanvitha3/WebAppLabAssignments/blob/master/LabAssignment3/Documentation/TwitterAPI/samplejsoncall.JPG">


**Output Screenshots:**
 
<img src = "https://github.com/vmanvitha3/WebAppLabAssignments/blob/master/LabAssignment3/Documentation/TwitterAPI/output1.JPG">

<img src = "https://github.com/vmanvitha3/WebAppLabAssignments/blob/master/LabAssignment3/Documentation/TwitterAPI/output5.JPG">

<img src = "https://github.com/vmanvitha3/WebAppLabAssignments/blob/master/LabAssignment3/Documentation/TwitterAPI/FinalOutputD3.JPG">


**Visualization using D3.js:**

* This creates user relationship with friends in tree structure
 
**Configuration:**

* Install twit package and node.js

**Limitation:**

* Tree structure is not scalable when number of users are very high.
* Twitter API rate limit exceeded exception is thrown when the application makes more than 100 API Calls.
* We have to make JSON compatible with the D3.js visualization. For this project, JSON format is changed manually to meet D3.js requirements.

**References:**

* https://developer.twitter.com/en/docs/accounts-and-users/follow-search-get-users/overview
* https://github.com/marmelab/ArchitectureTree/blob/master/data.json-dist
* https://github.com/ttezel/twit
