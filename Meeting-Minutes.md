# Meeting #1

**Topic:**
* Paperworks are done so we can officially begin

`Date:` April 30th, 2020 - Microsoft Teams & WebEx Video Calls

`Time:` **9:00 am - 10:30 am**

Participants: Charmaine, Cait, Elisabeth (and Leah during the first 10 minutes for the WebEx call)

Important Dates:
* Weekly check-ins (Thursdays)
* Share general schedule (rough draft of work plan) by Monday, May 4th 
* Preliminary final deliverable by May 22nd

Discussion from WebEx with Leah: 
* Create general schedule
* They want a tool to take to a community and is ready to use
* 1st Iteration - Necessary components for the app by May 22nd. We can add other components for later iterations.
* The app could potentially be used to help with coronavirus data - for coronavirus, sample survey questions could be, "where did you go the most?"

Discussion from Microsoft Teams Video Call (Charmaine, Cait, Elisabeth):
* Research first, then come back to talk as a team about what we need to do
* Set up database - ask Leah if they have one already
* Link - to download app or direct to website
* Do we/can we put our app on the AppStore for download?
* Create app for iPads & website for Other
* Concern - what is the easiest way to write code for an app then transfer into a website

Research:
* Figure out how Fitbit gets data offline then uploads data once there is wifi
* Map API
* Drawing feature
* Best framework for cross-platform work 

Tools:
* Adobe XD - Design Prototypes
* Github - Project Board & Code Repository

Frontend:
* Designs
* Surveys
* Google Maps API - Offline Option
* Drawing Tool

Potential Frontend Software:
* React.js and React Native
* Electron

Backend:
* Database
* Show data on Admin Page
* Creation of new survey questions
* Offline data feature (like Fibit)

General Roles (no set role; we will more likely help on both frontend and backend):
* Charmaine - Frontend
* Elisabeth - Backend
* Cait - Frontend
* Tara

# Meeting #2

**Topic:**
* Rough schedule for the next few weeks

`Date:` May 4th, 2020 - Microsoft Team Video Call

`Time:` **1:00 pm - 1:22 pm**

Participants: Charmaine, Cait, Elisabeth, and Tara

Important Dates:
* Weekly check-ins with Leah were changed to Fridays at 1pm
* Video call with the team on Thursday, May 7th at 1pm
* Preliminary final deliverable by May 22nd

Rough Schedule:
* May 4th-8th - Research and finalize tools to use for the software
* May 11th-15th - Implement tools and develop the software
* May 18th-22nd - Finish the software and finalize it for the preliminary deliverable on May 22nd

Research:
* Figure out how Fitbit gets data offline then uploads data once there is wifi
* Map API
* Drawing feature
* Best framework for cross-platform work 

# Meeting #3

**Topic:**
* Rough schedule for the next few weeks

`Date:` May 7th, 2020 - Microsoft Team Video Call

`Time:` **1:00 pm - 1:49 pm**

Participants: Charmaine, Cait, Elisabeth, and Tara

Important Dates:
* Meeting tomorrow (May 8th) with Leah at 1pm

Tools:
* Frontend - Web: HTML, CSS, Javascript
* Frontend - App: Swift
* Backend - Programming Language: Node.js
* Backend - Database: Possibly PouchDB or Realm
* Backend - Server: Figure out MSU's Server
* Testing: Jest - Javascript, Travis CI
* Map: Leaflet (Possible alternatives - OpenStreetMap, Google Maps, MapBox, Apple Maps)

Questions:
* Is there a complete list of specific questions you want on the survey?
* How do we connect to ITS Servers?

# Meeting #4

**Topic:**
* Project check-in

`Date:` May 8th, 2020 - WebEx

`Time:` **1:00 pm - 1:10 pm**

Participants: Leah, Charmaine, Cait, Elisabeth, and Tara

Discussion:
* We told Leah about the general tools we are planning to use for the software.
* Leah will give us access to their servers to store the data.
* Leah will send us questions for the survey.
* We can start filling out the paperwork now, but it is typically signed after the product is delivered.

# Meeting #5

**Topic:**
* Web/App Development Update

`Date:` May 14th, 2020 - Microsoft Teams Video Call

`Time:` **1:00 pm - 1:25 pm**

Participants: Charmaine, Cait, Elisabeth, and Tara

Discussion:
* Tara - database created with pgadmin (SQLite?)
* Charmaine - finish basic survey & map question on Swift
* Elisabeth - help on iOS backend/Swift stuff
* Cait - basic HTML survey website
* Research more on the map
* Admin - website only first, then on app later if needed

Questions for Leah:
* What kind of questions does she want: checkbox, radio buttons, text input, or other specific types of questions
* How does she want the results saved?
* Is there an update on the server?
* Does she want the app on the App Store or just upload it to the iPads?

What we've done so far:
* Database done
* Skeleton survey for website
* Started iOS

Work on:
* iOS - Elisabeth & Charmaine
* Admin Page (Website) - Cait
* Polish up Website - Cait
* Link Database with Website - Tara & Cait
* Map - Everyone

# Meeting #6

**Topic:**
* Weekly Check-in

`Date:` May 14th, 2020 - WebEx
`Time:` **1:00 pm - 1:20 pm**

Participants: Leah, Charmaine, Cait, Elisabeth, and Tara

Discussion:
* Inventor Disclosure Form - Leah will fill it out & send it to us to sign
* Bill gave us permission to the server & Leah will send us a link to it after the meeting
* Updated Leah on what we worked on so far and what is next to do
* Upload app to App Store vs. website link
   * iPads - work offline | Websites - work only with internet access
   * Our main focus will be to use the website link so that it can be remotely accessible to all users when there aren't enough iPads
* Leah - "It's interesting to see how communities are coping during the pandemic" 
   * Be able to add questions about the influence of the pandemic
   * Don't necessarily need a map feature, but could draw on it if the user needs to explain something
* Swap out the map for another image - add image question; add as another type of question during admin mode
* How to save the results: Immediate vs. Delayed & Big Table vs. One-by-One
   * Immediate vs. Delayed: More beneficial to see the results immediately - you don't have to go back to the office to see the data; you can see the results at the meeting
   * Big Table vs. One-by-One: Easier to see the results in a big table
* Security of the app - Cait will work on this

# Meeting #7

**Topic:**
* Weekly Check-in

`Date:` May 20th, 2020 - Microsoft Teams Video Call
`Time:` **1:00 pm - 1:21 pm**

Participants: Charmaine, Cait, Elisabeth, and Tara

Discussion:
* Continuous page or page-by-page
   * Continuous for now
* Database - add submitted question/answers with a dictionary as key/value
* Need Google account from Small Town Center to connect with Firebase
* Authentication
   * Log-in credentials for the admin part
* General admin account if they want to share that with their organization
* Elisabeth & Tara will work on integrating the iOS and Website with the database
* Charmaine & Cait will work on integrating the map functions with the survey and make the answers ready for the database

# Meeting #8

**Topic:**
* Weekly Check-in

`Date:` May 21st, 2020 - Microsoft Teams Video Call
`Time:` **1:00 pm - 1:42 pm**

Participants: Charmaine, Cait, and Elisabeth

Discussion:
* Cait's Google Sheets
* Styling 
   * Ask Leah / Copy from Google Survey
* Have to look into Maps (this is the hardest part)
* Elisabeth - Will finish admin page
* Cait - Will figure out how to let the admin add questions 
* Charmaine - Look into maps and how to enter data into database
* Demo to Leah

Goals for the Following Week:
* Finish Maps
   * Draw Line Feature
   * Search Locations
   * Add Marker to Location
   * Add Comment to Marker (could just be an additional comment box at the end of the question)
* Implement Admin Page
* Connect Database to iOS & Webpage
* Be Able to Add Questions from Admin Page & Update Surveys
* Clean Up Code
* Style Frontend

# Meeting #9

**Topic:**
* Preliminary Deliverable Demo

`Date:` May 22nd, 2020 - WebEx
`Time:` **1:00 pm - 1:27 pm**

Participants: Leah, Charmaine, Cait, and Elisabeth

Discussion:
* 3 members now
* Cait & Charmaine prototyped what we have on the frontends so far
* Specific way of the survey to look? 
   * 1 question at a time
   * Organization (make it clean and neat)
   * Space out the questions
   * Background-color?
   * Visual clarity of PPT presentation as a reference
* Leah will double-check if we can host on the website
   * Check with ITS or make our own domain without a lot of expense
* Start Page (make it visually appealing)
   * Disclaimer comment
   * Intro screen with logo and fun pictures
   * Introduce them to who we are, ease their mind
   * Leah will give us an image and text to put on the start page
* Make sure the user data is readable for the Carl Small Town Center to understand

Work on:
* Hosting the website
* Map Features
* Captcha & Mapbox - Cait will set up a Gmail account 
* Start Page - Styling
* Look of Frontend
* Admin Page
* Integrating the database
* User Manual & Documentation for Leah

# Meeting #10

**Topic:**
* Weekly Check-in

`Date:` May 29th, 2020 - WebEx
`Time:` **1:00 pm - 1:15 pm**

Participants: Leah, Charmaine, and Cait

Discussion:
* Still working on implementing the map features
* Need to create a new database from scratch
* Leah will connect us with Nicolas Harvel in CS for help with the database
* Leah will find out from ITS if we can host the survey on the website
* Start Page
   * Necessary for iOS (disclaimer & introduction)
   * Not necessary for website (personal preference)
   * Both the website & the app don't need to look the same
* Elisabeth has created the admin page, but we need a database to make sure everything works
* Cait & Charmaine will be starting internships next week, so they will not be able to put as much time into the project, but will still continue with the project

Work On:
* Styling Frontend
* Map Features
* Creating the database
* Integrating the database
* Hosting the website
* User Manual & Documentation for Leah

# Meeting #11

**Topic:**
* Updates

`Date:` June 4th, 2020 - Microsoft Teams Call
`Time:` **11:00 am - 11:25 am**

Participants: Charmaine, Cait, and Elisabeth

Discussion:
* Cait and Charmaine worked on the frontend formatting
* Charmaine demoed the current version of the iOS app
* iOS End Page: Return to survey homepage button
* Elisabeth demoed the current version of the Admin Page
* Charmaine and Cait haven't had a lot of time to work on the app after their internships
* Elisabeth will try to work on the database and look into Mapbox material
* Charmaine will put the user manual & other documentation on the drive

What we need: 
* Database
* Map Features

# Meeting #12

**Topic:**
* Weekly Check-in 

`Date:` June 4th, 2020 - WebEx
`Time:` **2:00 pm - 2:15 pm**

Participants: Leah, Charmaine, Cait, and Elisabeth

Discussion:
* Elisabeth demoed the Admin Page
* Leah will send us an email from ITS about hosting
* We need a database to connect everything and get it to work

# Meeting #13

**Topic:**
* Weekly Check-in 

`Date:` June 29th, 2020 - Microsoft Teams
`Time:` **1:00 pm - 1:28 pm**

Participants: Charmaine, Cait, and Elisabeth

Discussion:
* Ask Leah what kind of data does she want from the maps?
* Elisabeth will finish connecting the database.
* Charmaine demoed the map. Needs to finish polylines and refresh view bugs.
* Cait showed us forms.office.com as an option for the survey.


# Meeting #14

**Topic:**
* Project Update

`Date:` June 30th, 2020 - WebEx 
`Time:` **1:00 pm - 1:21 pm**

Participants: Leah, Charmaine, Cait, and Elisabeth

Discussion:
* Showed Leah the Microsoft Forms option & the iOS app map functions
* Need to sign form

Map Additions: 
* North Arrow/Compass
* Markers over key locations (university & other major places)

Map data for the database:
* Snapshot of the lines
* Load bike routes on top of each other
* Longitude & latitude

Next Steps:
* Fix iOS map quirks 
* Create Javacript version of the map
* Add map additions
* Integrate Map into Microsoft Forms/Link to separate website
* Connect map data to database
* Sign form
* Finish project documentation/technical report/user manual

# Meeting #15

**Topic:**
* Project Update

`Date:` August 13th, 2020 - Microsoft Teams
`Time:` **11:00 am - 11:15 am**

Participants: Charmaine, Cait, and Elisabeth

Discussion:
* Charmaine showed Cait & Elisabeth the web-based map with all of the needed map functionalities
* Charmaine's iMac isn't working so she isn't able to move forward with the iOS app
* Charmaine will finish project documentation/technical report/user manual
* Elisabeth will show the final website & Microsoft form 
* Elisabeth used her own domain. We need to ask Leah about their domain.

Next Steps:
* Sign form
* Show Leah the final product and see if she needs anything else

# Meeting #16

**Topic:**
* Project Update

`Date:` August 14th, 2020 - WebEx
`Time:` **9:00 am - 9:15 am**

Participants: Leah and Charmaine

Discussion:
* Make pins bigger
* Change the color of the pins/lines/polygons
* Sign form
* Elisabeth will make a demo of the website & Microsoft Forms and send to Leah
* Unsure about using Microsoft forms because of all the work we did on the other website
* Ensure that they can tailor the survey to different cities, questions, etc.
* Send product to Leah for her to test it out
* Finish project documentation/technical report/user manual
* Ready to wrap up the project
* Need a domain to host the website

`Date:` September 18th, 2020 - WebEx
`Time:` **2:00 pm - 2:15 pm**

Participants: Leah, Charmaine, and Elisabeth

Discussion:
* Sign form
* Elisabeth will fix database issues & send final product to Charmaine to Demo to Leah next week
* Elisabeth will make a demo of the website & Microsoft Forms and send to Leah
* Finish project documentation/technical report/user manual for staff - Information about each file/function
* Need a domain to host the website